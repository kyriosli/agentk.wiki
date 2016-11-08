# 协程的使用

AgentK使用[协程](https://en.wikipedia.org/wiki/Coroutine)处理异步流程。协程是一种广泛应用在`Erlang` `lua`等编程语言中的编程技术。一般来说协程需要语言引擎以及操作系统的支持，而JavaScript目前并不支持该特性(有一个国内有名的开源项目[fibjs](http://baoz.cn/fibjs), 提供了基于协程的类似Node.JS的web应用开发框架)。

但利用Node.JS的native addon机制，可以为JavaScript提供协程的支持。

## 什么是协程
协程(coroutine), 又名纤程(fiber)(注)，是一种用户态线程(green thread)模型。相对于线程，协程有以下特点:

  - 资源占用更小，无需额外的内核空间资源、页表等
  - 创建、销毁、切换更快，无需内核陷入
  - 可自定义调度策略

协程的创建一般需要一个函数作为其入口函数。当协程被唤醒并运行时，入口函数将运行在特定的上下文中，当协程被挂起时，函数当前的局部变量、调用栈以及执行位置等信息将被保存下来，并在下次被唤醒时恢复。

协程的调度涉及两个原语：[resume](#resume)和[yield](#yield)，以及可选的[throw](#throw)

> 注: 有人认为协程和纤程是不同的概念，区别在于是否能够在应用层自行调度

### resume
唤醒一个协程。唤醒的协程将从其挂起的执行点继续执行，或者从头开始执行，如果其从来未被执行过。

在绝大多数实现里，`resume`是协程的一个成员函数。为了方便编程操作，`resume`函数会接受一个参数，并返回一个结果。`resume`接受的参数可能会当作入口函数的参数(在第一次运行时)或`yield`操作的返回值(在被`yield`操作挂起后)。

被唤醒的协程将持续占用当前的CPU时间，直到

  1. 操作系统调度器暂停了当前线程的执行，如协程遇到了一个阻塞的系统调用，或者当前线程的时间片耗尽
  2. 协程的入口函数执行完成
  3. 协程执行代码遇到未捕获的异常
  4. 协程自愿放弃调度，执行`yield`原语，将自己挂起

场景1中，当操作系统再次切换到当前线程，将继续执行该协程，这对协程本身是透明的；我们着重讨论场景2、3和4。

当协程的入口函数执行完成并成功返回，`resume`函数将成功返回，通常入口函数的返回值将作为`resume`函数的返回值。

如果遇到未捕获的异常，协程将进入不可执行状态，同时`resume`函数将抛出该异常

### yield
将当前协程挂起。对协程的自由调度包含两种含义：

  1. 协程可以自行调用其它协程的`resume`函数，切换到该协程
  2. 当前协程可以自愿放弃执行，使得调用它的协程或外部调度器有机会执行其它逻辑运算，或调度其它协程

而第二种含义是第一种含义的必要条件。所以`yield`是协程的调度的实现中最重要的环节。一般`yield`会是一个全局函数，或者一个操作符，它接受一个(或者多个，如`lua`)参数，并返回一个结果或抛出一个异常。

`yield`的参数将成为唤醒当前协程的`resume`函数调用的返回值，而当前入口函数的执行上下文，包括调用栈，将被保存下来，等待下次唤醒。

协程的`yield`操作类似于`python`和最新的JavaScript规范([ECMAScript 2015](http://www.ecma-international.org/ecma-262/6.0/))中的`generator`机制的`yield`操作，它们都可以挂起当前函数的执行。区别在于：协程中的`yield`可以在内部函数中触发，并一次性挂起并保存所有的调用栈的上下文，而`generator`中的`yield`操作符只能在当前函数中存在，并挂起当前函数的执行。

### throw
为了实现某些特性，协程经常提供另一个特性即`throw`。`throw`类似于`resume`，二者均接受一个(`resume`可能接受多个)参数，并返回一个结果或抛出一个异常。二者的区别在于:

  - `throw`不能在协程从未被唤醒时调用，只能在当前线程被`yield`挂起后调用
  - `throw`的参数将作为`yield`操作的抛出异常，而不是返回值

通过在协程的入口函数中用`try {...} catch`包围`yield`操作，入口函数可以捕获`throw`传递进来的异常并进行处理。如果异常未被捕获，结果将重新被抛出，作为`throw`调用的抛出异常。

## AgentK中的协程
AgentK项目使用 [`node-fibers`](/laverdet/node-fibers) 项目来提供协程支持，并将其与`Promise`结合，用来处理异步编程的流程控制。详细的原理可以参考 [这里](structure#coroutine)。

那么我们将拥有两种协程的使用方式：手工调度和在异步流程处理中使用。在每一个模块加载时，AgentK为它绑定了局部变量`co`, 通过这个变量的属性即可使用协程相关的方法。

### 手工调度
AgentK项目将依赖的`node-fibers`项目加载并导出到`co`对象中，我们可以通过`co.Fiber`来使用它。详细使用方法请参考其[说明](/laverdet/node-fibers#examples)。

以下是一个简单的示例
```js
// Fibnacci generator
let fiber = new co.Fiber(function () {
    let a = 1, b = 1;
    for (; ;) {
        co.Fiber.yield(a);
        a += b;
        co.Fiber.yield(b);
        b += a;
    }
});

for (let i = 0; i < 100; i++) {
    console.log(fiber.run());
}
```

### 使用异步处理流程
> 要理解此章节，您需要先掌握`Promise`的使用。

我们先来区分一下AgentK中的代码有几种场景和上下文：

  1. 在一个模块脚本中的顶层代码，将在模块初始化时运行一次
  2. 提供给某个异步事件或回调式接口的回调函数代码，或者外部依赖`Node.JS`模块的代码，未来将会在协程外被调用的
  3. 在一个模块导出的函数，或者其内部函数中的代码，未来将会在协程中被调用的

**书写模块顶层代码**

由于模块的初始化函数是在协程中进行的，所以其调用的任何函数都会在协程中运行，所以它可以放心调用场景3中的代码；如果要调用场景2中的代码，需要按照标准`Node.JS`代码书写方式进行。如:
```js
let fs = require('fs');
// fs.writeFile 可以在协程外调用
fs.writeFile('out2.txt', 'hello world!', function (err) {
    console.log('file out2.txt written');
});

import * as file from 'module/file.js';
// file.write 码必须在协程内调用
file.write('out.txt', 'hello world!');
console.log('file out.txt written');
```
所以模块顶层代码本身也是工作在协程内的。注意：

  - 在协程内可以调用协程内和协程外的任何代码
  - 在协程外不能调用协程内代码

**书写协程内代码**

上面我们已经看到了在协程内调用协程内和协程外代码的实例，除此之外，`co`模块还提供了若干与协程调度有关的代码：

  - `co.yield(promise)`<br>
    接受一个`Promise`对象作为其参数，等待其异步执行完毕后，返回其结果或抛出其异常
  - `co.promise(cb)`<br>
    `co.yield`的增强版，可以将一个`Promise`回调函数作为其参数，等待其异步执行完毕后，返回其结果或抛出其异常
  - `co.sync(func, ...args)`<br>
    将一个回调风格的函数封装为`Promise`并等待其完成，返回其结果或抛出其异常
  - `promise.yield()`<br>
    `co.yield(promise)`的简写

此外，`co.yield`还接受一个Promise数组，将在所有Promise成功后返回一个新的数组。

我们先来看前两者的一个示例代码：
```js
let fs = require('fs');

// readConfig是一个Promise回调
function readConfig(resolve, reject) {
    fs.readFile('config.json', 'utf8', function (err, text) {
        if (err) return reject(err); // file read error
        let result;
        try {
            result = JSON.parse(text);
        } catch (e) {
            return reject(e); // JSON parse error
        }
        resolve(result); // success
    })
}

// 1. 使用co.promise运行Promise回调
try {
    let result = co.promise(readConfig);
    console.log(result);
} catch (e) {
    console.error('config read error: ' + e.message);
}

// 2. 使用co.yield等待Promise返回
try {
    let result = co.yield(new Promise(readConfig));
    // let result = new Promise(readConfig).yield();
    console.log(result);
} catch (e) {
    console.error('config read error: ' + e.message);
}
```
我们可以总结为：

  - 如果需要执行一个含有异步过程的函数，并等待其返回，可以使用`co.promise`。在`co.promise`中的代码必须在未来某一刻调用`resolve`或`reject`结束其运行，否则协程将会被永久挂起
  - 如果要使用一个返回一个`Promise`对象的封装好的模块，等待其返回，可以使用`co.yield`，比如下面的例子（这只是一个假想，可能不能直接执行）

```js
// mysql是一个外部模块
let mysql = require('mysql');

// mysql.connect返回一个Promise
let conn = co.yield(mysql.connect('mysql://user:password@localhost:3306/dbname'));

// conn.query 返回一个Promise
let users = co.yield(conn.query('select * from users where id=1'));

if (users.length === 0) {
    console.log('user does not exist')
}
```

我们再来看`co.sync`的使用。`co.sync`调用第一个函数参数，将剩余的参数传递进去，并且在参数后面插入一个回调函数。回调函数接受两个参数:`err`和`result`。如果`err`为真，则`co.sync`抛出异常，否则返回`result`。

下面是几个使用`co.sync`封装Node.JS常用函数的例子:
```js
let json = JSON.parse(
    co.sync(fs.readFile, 'config.json', 'utf8')
);
// 等效于 let json = JSON.parse(fs.readFileSync('config.json', 'utf8'));

// 这个例子中的mysql.query于上个例子不同，它接受一个callback
let result = co.sync(mysql.query, 'select * from users where id=?', 1);

// 上面的代码等效于下面的例子:
// 协程内
let result = co.promise(function (resolve, reject) {
    // 协程外
    mysql.query('select * from users where id=?', 1, function (err, result) {
        if (err) {
            reject(err)
        } else {
            resolve(result)
        }
    })
});
```

所以当我们需要编写一个模块输出函数，且该函数将在协程内执行时，我们可以使用刚才讲到的三个函数来封装一些异步流程。如`file.write`可以封装为
```js
// file.js
const fs = require('fs');
export function write(file, content) {
    return co.sync(fs.writeFile, file, content);
}
```
**书写协程外代码**

我们刚才讲了很多书写协程内运行的代码的示例，但怎样才能让代码在协程内运行呢？除了模块顶级代码外，我们还可以手动创建一个协程，`co.run`提供了这个功能。其原型为:
```js
function run(entry, arg)
```
其中`entry`是一个协程的入口函数，其代码将运行在协程内，`arg`是一个可选的参数，将被作为第一个参数传入`entry`。

`co.run()`可以广泛用在事件异步回调中。由于事件的回调往往由`Node.JS`底层触发，并不运行在协程内部。通过`co.run()`可以启动一个新的协程并执行入口函数，如: 
```js
net.createServer().on('connection', function (socket) { // 协程外部
    co.run(function () { // 协程内部
        ...
    })
});
```
`co.run()`返回一个`Promise`对象。当协程入口函数执行完毕后，其返回值将作为`Promise`对象的结果；如果入口函数执行过程中遇到未捕获的异常，抛出的值将作为`Promise`对象的异常。

我们可以利用额外的参数，实现一些特定的需求。例如下面的代码实现了一个HTTP服务，它在每次请求来临时调用`callback`得到响应结果：
```js
// 模块 http.js
export function listen(port, cb) {
    http.createServer(function (req) {
        // 协程外
        co.run(cb, req).then(function (result) {
            // 协程执行完成
            req.end(result);
        })
    }).listen(port)
}

// 另一个模块
import {listen} from 'http.js';
listen(8080, function (req) {
    // 协程内
    return file.read(rootPath + req.url);
});
```

### 异常处理
使用协程可以很好地将异步流程结合在一起，并方便地获取一个异步流程的返回值。与此同时，AgentK对异步流程的异常做了很小心的处理，使得系统不会因为未捕获的异常而崩溃，而又确保不会使任何一个应当被处理的异常被丢弃。我们来罗列一下异常处理需要了解的知识：

AgentK做了哪些工作：

  - `co.yield(promise)` 语句将会抛出一个异常，如果`promise`的状态为`rejected`
  - `co.run(entry)` 返回的`Promise`对象状态将变为`rejected`, 如果`entry`抛出了一个未捕获的异常
  - `co.sync(func, ...args)` 语句将会抛出一个异常，如果`func`的`callback`接收到一个`err`

需要您做哪些工作：

  - 调用`co.run()` 后，需要对其异步返回的异常进行处理
  - 调用`co.promise(cb)`时，在协程外代码中确保每一个异常都被处理掉（捕获并消化，或者传递给`reject`）
  - 不要在协程外调用协程内代码

