# AgentK 架构
感谢您对AgentK框架的热情！下面我将从[功能点](#功能点)、[程序结构](#程序结构)和[原理](#原理)等方面讲解AgentK的架构

## 功能点
AgentK包含以下功能:

  - 一个进程守护器，可以控制应用程序启停，防止程序意外崩溃，并支持cluster
  - 一个模块编译加载器，可以将`ES6`风格书写的模块编译并执行
  - 一个`coroutine`外壳，可以支持异步事务的协程化书写
  - 一个模块server，可以将模块发布到server上
  - 若干以协程风格封装的模块，封装了以下功能
    - HTTP服务、[静态文件请求处理](module_static_file)
    - 请求路由器
    - 模板引擎控制
    - 文档编译
    - 子进程控制
    - 文件操作
  - 一个命令行脚手架，支持TAB补全，包含以下命令:
    - 启动/停止应用程序，查看应用程序状态/日志
    - 启动/停止/安装/卸载守护进程
    - 初始化示例项目
    - 生成项目文档
    - 发布模块到server
    - 运行单元测试

## 程序结构
AgentK代码包含以下目录结构

  - bin 包含命令行脚手架文件，及若干shell脚本（TAB补全、守护进程等功能）
  - demo 示例项目的源代码
  - doc 编译的文档
  - server 模块server代码
  - src 项目主要源码
    - src/module 项目内含模块列表
    - src/service 守护进程源码
  - test 测试代码，涵盖了一些边界条件测试
  - 根目录其它文件，包含启动入口、README等相关文件

## 原理
我们将以Q/A的方式解释AgentK的原理，读者有不明白的问题也可以在[issues](../issues)里面提出来，我将会整理到wiki中。我们将从[命令行](#%E5%91%BD%E4%BB%A4%E8%A1%8C) [守护进程](#%E5%AE%88%E6%8A%A4%E8%BF%9B%E7%A8%8B) [模块加载](#%E6%A8%A1%E5%9D%97%E5%8A%A0%E8%BD%BD) [coroutine](#coroutine) 等方面进行讲解

### 命令行
#### Q: 为什么以全局方式安装AgentK / 为什么可以使用`ak`命令运行 / `ak`命令是如何运行的

AgentK 在`package.json`里面包含了`"bin"`条目，其内容为:
```json
"bin": {
  "ak": "bin/agentk.js"
},
```

当npm安装时，将创建一个符号链接，指向源码中的`"bin/agentk.js"`, 并将该文件加上可执行标识。

在`"bin/agentk.js"`开头处有一个[`shebang`](https://en.wikipedia.org/wiki/Shebang_(Unix)), 及若干行启动相关代码:
```sh
#!/bin/sh
":" // ; exec /usr/bin/env node --harmony "$0" "$@"
```
系统收到`ak`命令后，将找到`"bin/agentk.js"`并尝试执行它。在读取到`shebang`后，认为它是一个shell脚本并调用`/bin/sh`命令去执行。代码第二行是一个trick，它用`;`将该行分隔成两部分，`":" //`和`exec /usr/bin/env node --harmony "$0" "$@"`。在shell里，分号是分隔两个命令的作用，所以这一行被分隔成了两个命令，`:`和`exec`。

`:` 是一个内置命令，一般是用来占位的，它什么都不做；`exec`也是一个内置命令，它使用接下来的命令行替换现有的shell。所以这行代码的效果是: 执行`/usr/bin/env node --harmony "$0" "$@"`。即将`node`, `--harmony`, `"bin/agentk.js"`以及剩余的参数都传递给`/usr/bin/env`。

`env node`的效果是从`PATH`中找到`node`命令的路径，用它来替换当前的`env`进程，并将剩余的参数传递给他。使用`env node`而不直接写node路径的原因是：不同环境下node的安装路径可能不同，那么只要node安装路径或者node可执行文件的一个符号链接在`PATH`中，我们都可以找到它。

接下来node将重新以js方式执行这个文件。由于node的模块加载机制，第一行的shebang将被忽略。而第二行的代码是一个合法的js语句：一个字符串字面量表达式语句和一段行注释，在这里将没有任何副作用。接下来的就是真正的js代码。

#### Q: `ak`命令是如何识别参数的 / `ak`的TAB补全是怎么实现的

`"bin/agentk.js"`代码从`process.argv`读取所有的参数，并将第一个参数作为命令，剩余的参数作为命令的参数。代码中有一个集合了所有命令的对象: 
```js
let commands = {
    "cmd": {...},
    ...
}
```
代码将尝试以第一个参数在对象中查找命令，如果找不到，则运行help命令，打印可执行的命令列表。

每个命令对象有若干字段：

  - help 在`ak help`命令中输出的帮助信息
  - args 在`ak help <command>`命令中输出的命令参数信息
  - desc 在`ak help <command>`命令中输出的命令帮助信息
  - maxArgs 在自动补全时判断命令最多接受的参数个数
  - func 命令被执行时的入口函数，多余的命令行参数将作为函数参数传递进来
  - completion 执行自动补全时的入口函数，当前的参数将作为函数参数传递进来

有的命令支持根据不同的参数类型和个数做不同的行为，可以在`func`中进行逻辑判断。比如`ak completion`命令，如果在终端中执行，将打印TAB补全的的使用帮助(等效于`ak help completion`)，如果在TAB补全时，将输出当前的补全信息。

补全支持由`bash`/`zsh`提供，通过将补全脚本安装到bash下，在bash启动时将加载并注册`ak`命令的补全规则，当输入`ak`命令及其参数时，如果按TAB键，将会调用`ak completion`并将当前命令行传递进来。`ak completion`将根据当前参数确定要执行的补全逻辑：

  - 如果当前只有一个参数(命令)，执行help命令的completion，对命令进行补全
  - 否则，找到当前命令行对应的命令，判断当前参数个数是否超过`maxArgs`，以及当前命令是否支持补全，并调用`completion`接口

目前支持的补全有:

  - 对命令进行补全: 在只有一个参数，或者运行`ak help`时
  - 在`stop`/`restart`/`reload`/`logs`命令中，对当前运行的程序进行补全
  - 在`publish`命令中，对当前目录下的模块列表进行补全
  - 在`service`命令中，对子命令进行补全
  - 在`service install`命令中，对当前系统的用户名列表进行补全
  - 在`service uninst`命令中，对当前已安装的守护进程的用户名进行补全
  - 在`test`命令中，补全测试模块名称

#### Q: 如何在windows下运行`ak`
`ak`安装成功后，将创建一个`ak.cmd`文件，在`C:\Users\<用户名>\AppData\Roaming\npm`中，由于`/bin/sh`这一命令在windows下不存在，我们需要将它的内容改为：
```bat
@set HOME=%USERPROFILE%
@"C:\Program Files\nodejs\node.exe" --harmony "%~dp0\node_modules\agentk\bin\agentk.js" %*
```
其中的node路径需要改成您的实际安装路径。

### 守护进程
#### Q: 守护进程的原理是什么 / `ak start`命令做了什么

守护进程是一段Node.js代码，包含以下逻辑：

  - 启动一个本地http监听服务，接收命令行的控制命令<br>
    由于windows下采用IP+端口的方式监听，所以不支持多用户和权限控制
  - 根据控制命令，启动/停止/重启某个应用程序
  - 读取应用程序配置文件，根据配置文件将应用程序启动到指定的工作目录，并将标准输出重定向到log文件
  - 重写`cluster`模块部分逻辑，适应多个不同应用程序同时以`cluster`方式启动
  - 在应用程序意外退出时恢复进程
  - 在服务器意外宕机并恢复时恢复所有的应用程序

Linux用户可以将守护进程安装到系统中，这样即使守护进程被意外杀死，或者系统重启，操作系统也会自动重启守护进程，确保服务不中断。
守护进程的自动重启采用了Linux的`inittab`机制，执行`sudo ak service install username`命令将在`/etc/inittab`中添加类似下面的代码：
```
k0:2345:respawn:/bin/sh "/usr/local/node_modules/agentk/bin/daemon.sh" "username" "/usr/bin/node"
```
系统将自动执行`daemon.sh`并将用户名和node的安装路径作为参数，并在`daemon.sh`意外退出时重新运行它。详细的守护进程启动参数请阅读[`daemon.sh`](../../blob/master/bin/daemon.sh)

执行`ak start xxx`命令将进行以下步骤的操作

  1. 进入xxx目录（防止目录不存在或没有执行权限）
  2. 将当前目录以HTTP请求发送给守护进程
    - 如果失败，尝试启动守护进程
    - 等待守护进程启动完成，重试步骤2
  3. 守护进程将目录地址加入到正在运行的应用列表中，并启动该目录
    - 如果目录已经在应用列表中，抛出异常
  4. 从应用目录读取`manifest.json`，获得启动模块路径、work目录、并发进程数等
    - 如果读取失败，使用默认设置
  5. 启动应用

### 模块加载
#### Q: 模块是怎么运行的 / 模块是怎么加载进来的
当前的Node.JS版本并不支持ES6的模块加载机制，但其支持将是未来的趋势，所以我采用了一个临时解决方案：将模块代码转换成普通脚本。具体的代码在[`es6-module-loader.js`](../blob/master/src/es6-module-loader.js) 中。模块的转换包含以下工作：

  - 查找所有的import，将其替换成include函数调用
  - 查找所有的export，将其替换成module的getter/setter
  - 如果有必要，遍历语法树对变量引用进行替换
  - 重新组合替换后的脚本，并加上头尾，封装为一个模块构造函数
  - 运行脚本，得到模块构造函数
  - 调用模块构造函数，传入include等变量

模块构造函数包含以下参数：

  - module: object, 输出的变量绑定对象
  - co: object, coroutine模块，参考下文：[coroutine](#coroutine)
  - include: function, 对模块引入的封装
  - require: function, Node.JS模块加载器，对加载路径等进行修改以适应ES6模块
  - __filename: string, 当前文件的绝对路径
  - __dirname: string, 当前文件的相对路径
  - moduleDefault: symbol, 用来读写`export default`语句声明的值
  - initModule: function, 用来在模块初始化完成前绑定getter/setter

模块的加载分为三个阶段:

  1. loading状态: 正在读取模块代码，此时的模块可以被import，但import语句会阻塞到模块代码加载完成
  2. pending状态: 从模块代码加载完成并编译成功，模块对象被创建出来开始，到模块构造函数执行完成结束。此时的模块可以无阻塞地被import，但一旦访问其export的属性，则会挂起到模块完全初始化后
  3. completed状态: 模块构造函数执行完成，此时模块已完全可用

引入loading和pending状态的目的是提供异步加载支持并解决循环依赖的问题。设想下面的场景: 

  - `a.js`中引用了`b.js`, 并调用其某个方法
  - `b.js`中引用了`c.js`, 并调用其某个方法
  - `c.js`中引用了`a.js`，而且`c.js`需要从网络下载

此时加载`a.js`将依次发生下述情况

  1. `a.js`的加载被唤起，进入`loading`状态
  2. `a.js`加载完成并完成编译，进入`pending`状态, 开始初始化
  3. `a.js`请求`b.js`, `b.js`的加载被唤起，进入`loading`状态
  4. `b.js`加载完成并完成编译，进入`pending`状态, 开始初始化 
  5. `b.js`请求`c.js`, `c.js`的加载被唤起，进入`loading`状态
  6. `c.js`开始网络加载，初始化被挂起在等待网络完成, `b.js`的初始化被唤醒
  7. `b.js`调用`c.js`的某个方法，被挂起在等待`c.js`初始化完成, `a.js`的初始化被唤醒
  8. `a.js`调用`b.js`的某个方法，被挂起在等待`b.js`初始化完成
  9. `c.js`加载完成后，初始化被唤醒，并完成编译，进入`pending`状态, 开始初始化
  10. `c.js`请求`a.js`, 发现`a.js`已经是`pending`状态，继续执行
  11. `c.js`完成初始化, 进入`completed`状态, 并唤醒`b.js`的初始化
  12. `b.js`的初始化被唤醒, 完成初始化, 进入`completed`状态, 并唤醒`a.js`的初始化
  13. `a.js`的初始化被唤醒, 完成初始化, 进入`completed`状态

注意：虽然`c.js`引用了`a.js`的某个方法，但因为实际用到该方法是在模块初始化完成之后的某个时间，所以实际上并不会导致死锁。
如果`c.js`在完成初始化之前就引用了`a.js`的某个方法，那么`c.js`的初始化会被挂起并永远不会被唤醒，将形成死锁。我们要避免这种情况的发生

#### Q: 模块的状态迁移是怎么实现的 / 如何解决模块依赖
模块的加载过程使用`Promise`来实现状态迁移。

`es6-module-loader.js`输出了全局对象函数`System.import`, 用来实现模块的可编程加载。按照规范，`System.import`返回一个`Promise`对象，其成功返回值是模块对象。`System.import`的逻辑是:

  1. 根据模块路径，检查模块是否已加载<br>
     在`es6-module-loader.js`中定义了一个全局的模块缓存，以模块路径作为缓存key，缓存的对象是一个`Promise`。当模块源码的加载和编译结束，该`Promise`状态将转换为`resolved`，并且输出模块对象。
     - 如果已加载，返回该模块对应的`Promise`对象
  2. 检查模块源码是否存在
     - 如果存在，读取源码并编译，返回一个状态为`resolved`的`Promise`对象(即 `Promise.resolve(module)`)
  3. 调用网络加载器<br>
     网络加载器将发起一个HTTP请求 ，并返回一个`Promise`对象。
  4. 缓存并返回一个异步等待源码编译的`Promise`对象<br>
     通过`Promise`的级联机制，设置源码编译回调函数

在编译后的代码中通过`include`函数发起模块加载。`include`接受两个参数: 模块当前路径和模块相对路径，并计算模块的绝对路径，调用`System.import`，得到模块的`Promise`包裹，等待其状态变为`resolved`后，返回模块对象。

在模块对象上绑定了一个名为`loadProgress`的符号的`Promise`对象，该对象将在模块初始化完成后变为`resolved`:
```js
const loadProgress = Symbol("loadProgress");
...
module[loadProgress] = new Promise(...);
```
模块的构造函数将在`loadProgress`的回调中以`coroutine`方式执行。

模块对象的初始化过程中，会为输出的模块绑定初始的getter/setter。初始getter/setter的逻辑为:
```js
module.xxx = {
  get () {
    coroutine.yield(this[loadProgress]);
    return this.xxx
  },
  set (val) {
    coroutine.yield(this[loadProgress]);
    this.xxx = val
  }
}
```

在模块初始化完成后，初始getter/setter会被替换为局部变量访问
函数。如果模块的初始化过程发生了阻塞，比如发起了IO请求，或者调用了某个未初始化完成的模块的代码(如`b.js`调用`c.js`的方法)，此时初始化将会挂起；如果此时另一个模块访问了该模块的输出(如`a.js`访问`b.js`的方法)，将会触发初始getter/setter，当前`coroutine`将被挂起到等待模块初始化完成。此时的getter/setter将被替换为真实的getter/setter，然后初始getter/setter将重新触发取值或者赋值操作。

### coroutine
#### Q: 协程是怎么运行的
我引入了[`node-fibers`](/laverdet/node-fibers) 项目来提供协程支持。根据项目原作者的话：
> Using the Fiber class without an abstraction in between your code and the raw API is not recommended. Fiber is meant to implement the smallest amount of functionality in order make possible many different programming patterns.

我参考nginx的lua模块实现，以及之前基于`generator`的异步框架的实现方案，封装了一个新的异步模型，结合了协程和`Promise`两个特性。其特点为：

  - 去回调化，异步流程可以封装为`Promise`，并在代码中通过`yield`操作挂起到`Promise`执行结束后，根据`Promise`执行结果，返回其值或抛出其异常
  - 完美异常处理，将异步流程的异常与业务逻辑代码异常结合在一起，防止异常事件丢失
  - 易于使用，可以很容易地在正常代码调用中插入协程代码，并将协程的执行结果和异常封装为一个`Promise`

协程的运行方式为:
```js
var promise = co.run(function() {
  // coroutine start
  ...
  // coroutine end
});
```

`co.run`将接受一个函数和一个可选的参数，创建并返回一个`Promise`对象。`Promise`对象的回调函数将创建一个协程`fiber`，以`co.promise`的第一个参数作为其入口函数，并执行以下逻辑:

  1. 将第二个参数传入`fiber`入口函数，唤醒`fiber`，进入步骤2
  2. 执行`fiber`入口函数，直到:
    - 入口函数执行遇到`yield`操作，进入步骤3
    - 入口函数执行完成，进入步骤4
    - 入口函数执行遇到未捕获异常，中止执行，将`Promise`状态置为`rejected`
  3. 判断`yield`操作的参数是否为`Promise`对象
    - 如果是，进入步骤5
    - 如果不是，将该结果作为`yield`的返回值，继续执行
  4. 将入口函数返回值作为`Promise`对象的异步返回值
  5. 挂起当前协程的执行，等待`yield`传入的`Promise`执行完成
    - 如果`Promise`执行结果为`resolved`，将`Promise`的结果作为`yield`操作的返回值并唤醒`fiber`，进入步骤2
    - 如果`Promise`执行结果为`rejected`，将`Promise`的异常作为`yield`操作的抛出值并唤醒`fiber`，进入步骤2
