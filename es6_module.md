# AgentK中模块的书写
在最新的ES6(即ECMAScript 2015)中对模块化的程序开发和模块加载进行了规定，AgentK使用该规范进行模块化开发和加载，并将模块机制和协程结合起来。关于模块的简单介绍可以参考[这里](/lukehoban/es6features#modules)

这里我们必须先建立两个概念基础:

  - 模块代码不是源码，不能独立运行，不能被`eval`，只能通过相互引用或在非模块代码中通过AgentK提供的`include` `includeAsync`引用并调用
  - 模块的加载是异步的
  - 模块中输出的是变量引用，而不是值
  - 模块的导入发生在编译期，所以模块名称必须是字符串常量，不能是变量

在AgentK中，我们对模块加载的过程进行了封装，所以你只需要编写一个入口模块，并引入并调用其它模块导出的值即可。

模块的书写使用两个关键字：`import`和`export`来完成导入导出。`import`有六种写法:
```js
import 'a.js'; // 只加载，不导入任何变量
import * as a from 'a.js'; // 导入为命名空间
import {xxx, yyy as yyy2} from 'a.js'; // 导入符号
import A from 'a.js'; // 导入默认导出值
import {xxx, yyy}, * as a from 'a.js'; 同时导入符号和命名空间
import A, * as a from 'a.js'; // 同时导入默认导出值和命名空间
```
从上面我们看到：模块的导出值由三种基础的导入方式

  1. 符号导入: 将指定模块中导出的变量，导入为当前模块的变量，对当前模块中变量的访问都被当作对目标模块的变量的访问
  2. 命名空间导入: 将指定模块的所有变量导入为命名空间，对命名空间中的属性访问都被当作对目标模块的变量的访问
  3. 默认值导入: 将指定模块中的默认导出值导入为当前模块的常量

并且命名空间导入可以和另两者写在一起。

`export`有六种基本写法:
```js
export let x = 0; // export variable declaration
export function x() {} // export function declaration
export {x, foo as bar} // export specifiers
export default x.y // export default expression
export default function x() {} // export default function declaration
export default function () {} // export default function declaration(without name)
```
另外还有`export all <namespace>`写法，AgentK暂时不支持。

注意第四种和第六种是不同的，第六种写法并不是一个函数表达式，而是一个函数声明语句，只是该函数没有名称（ES6新增规范）

我们来通过下面简单的例子来看一下模块导入和导出的作用

**命名空间和符号导入**
```js
// a.js
export let x = 0;
export function getX() {return x}
export function setX(_x) {x = _x}

export let y = 4;
export function setY(_y) {y = _y}

// b.js
import {x, setY}, * as a from 'a.js';
console.log(x); // 0
a.setX(1);
console.log(x); // 1

console.log(a.y); // 2
setY(3);
console.log(a.y) // 3

x = 4;
console.log(a.getX()); // 4
```
可以看到，符号导入和命名空间导入都是导入的变量引用，并且引用是读写双向绑定的

**默认值导入**
```js
// a.js
export default function A(x) {this.x = x}

// b.js
import A from 'a.js';

let a = new A(123);
console.log(a.x); // 123
```

**关于`include` `includeAsync`**

在AgentK编译模块时注入了两个局部变量`include`和`includeAsyc`，两者分别返回一个已加载的模块和一个`Promise`。它们使用在不同场景：

```js
// 使用include加载模块，必须允许在coroutine中
include('module/tracer').setup('logs/trace.log');

// 使用includeAsync加载模块，并监控其初始化
includeAsync('module/tracer')
.then(function (module) {
    console.log('module tracer loaded');
    return module[loadProgress] // it's a promise
}).then(function (module) {
    console.log('module tracer initialized')
    module.setup('logs/trace.log')
})
```
我们不建议直接使用includeAsync，因为访问`module`上的属性和方法可能需要运行在coroutine中。除非特殊情况下需要并行加载多个模块等。

此外在非AgentK环境中（如普通Node.JS模块）可以通过全局变量`include`加载AgentK模块。这适用于以非全局安装AgentK的模式：
```js
require('agentk');
include('path/to/main.js')

// 或者更直接地：
require('agentk').load('path/to/main.js')

// 也可以尝试调用一个模块的方法
include('path/to/module').then(function (module) {
    module.foo('bar');
})
```