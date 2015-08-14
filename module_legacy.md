# AgentK 兼容性助手
此模块提供了兼容主流Node.JS开发的若干函数，可以用它来对接现有的模块。

### middleware

```js
function middleware(cb)
```
将一个`connect`/`express`风格的插件封装为`Router`风格的处理函数，方便和路由器模块进行结合。

**Demo**
```js
import Router from 'router.js';
import {middleware} from 'legacy.js';
let cookieParser = require('cookie-parser')();
  // express风格的模块

let route = new Router();
route.all(middleware(cookieParser))
route.prefix('/user/', middleware(function (req, res, next) {
  // express风格的代码
}));
```