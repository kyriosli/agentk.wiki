# AgentK 路由器的使用

路由器(`router`)是一种常见的功能点，用来解耦web服务的各个不同请求对应的代码，并实现某些中间件和流程控制功能。AgentK自带了一个路由器实现，能够与其`http`模块的`listen`功能配合使用。

以下是一个使用`router`的示例代码:
```js
import Router from 'module/router.js'; // 1. import
import * as http from 'module/http.js';
import * as response from 'module/http_response.js';

const route = new Router(); // 2. create instance
route.exact('/', function (req) { // 3. add routes
    return response.data('Hello world')
});

http.listen(8080, route);
```

### 路由器如何工作

Router通过在构造函数和各个匹配函数中传入`handler`来实现路由查找和级联。`handler`可以是处理函数，也可以是另一个路由器。

当Router中任一`handler`返回了一个非`undefined`的结果时，整个router将终止执行，返回该结果。

### 匹配函数

  - [new Router(handler)](#new-router-handler)
  - [exact(url, handler)](#router-prototype-exact-url-handler) 绝对匹配
  - [all(handler)](#router-prototype-all-handler) 总是匹配
  - [prefix(prefix, handler)](#router-prototype-prefix-prefix-handler) 前缀匹配
  - [match(pattern, handler)](#router-prototype-match-pattern-handler) 正则匹配
  - [catcher(handler)](#router-prototype-catcher-handler) 异常捕获匹配
  - [complete(cb)](#router-prototype-complete-cb) 执行完成回调

#### new Router(handler)
创建一个router, 可选地传入一个函数或Router实例，作为其默认执行的中间件。

#### Router.prototype.exact(url, handler)
传入一个字符串和一个`handler`，当请求的`pathname`完全匹配`url`时，执行`handler`。

**Demo**
```js
route.exact('/api/foo', function(req) {...});
```
将匹配以下请求:

  - `/api/foo`
  - `/api/foo?`
  - `/api/foo?aaa=bbb`

#### Router.prototype.all(handler)
当执行到此处时，执行`handler`, 可以用来实现中间件(当`handler`返回`undefined`)或终结请求(当`handler`返回一个`HttpResponse`，如404)

#### Router.prototype.prefix(prefix, handler)
传入一个字符串和一个`handler`，对路径进行前缀匹配，并执行`handler`。

**Demo**
```js
route.prefix('/api/foo', function(req) {...});
```
将匹配以下请求:

  - `/api/foo/`
  - `/api/foo/bar`
  - `/api/foo/?xxx`
  - `/api/foo/bar/.../baz?xxx`

等。注意:

  1. 匹配的路径末尾必须有一个`/`，即使`prefix`不包含`/`
  2. `prefix`返回一个新的`router`，可以实现级联的匹配
  3. `handler`可以为空
  4. `handler`及级联的子路由收到的请求路径中，前缀部分将被隐藏掉

如:
```js
let subroute = route.prefix('/api/foo'); // handler is empty
subroute.exact('/bar', function(req) {...}); // matches "/api/foo/bar"
```

#### Router.prototype.match(pattern, handler)
传入一个正则表达式和一个`handler`，对请求路径进行正则匹配，并执行`handler`

**Demo**
```js
route.match(/^\/user\/(\d+)/, function(req, id) {...})
```
将匹配以下请求:

  - `/user/10012345`

等。捕获组将作为额外的参数传递给`handler`。

和`prefix`一样，`match`接受空`handler`并返回新的Router对象，可以实现级联。如:
```js
let subroute = route.match(/^\/user\/(\d+)/, function(req, id) {
    req.user_id = id;
});
// 检查超级用户是否通过局域网IP登录
subroute.prefix('/user/0', function(req) { // id 0 is super user
    if(!check_ip(req)) { // super user must signin from local ip
        return response.error(403); // Forbidden!
    }
});
// 下面的代码有相同的效果
subroute.all(function(req, id) {
    if(id === '0' && !check_ip(req)) {
        return response.error(403);
    }
});

subroute.match(/^\/user/\d+\/action\/(\w+)/, function(req, action) {
   do_action(req.user_id, action);
});
```

#### Router.prototype.catcher(handler)
传入一个`handler`, 并返回一个子路由。当子路由执行时遇到未捕获的异常时，执行`handler`

**Demo**
```js
let subroute = route.catcher(function(req, err) {
    return response.error(500, err.message);
});

subroute.exact('/foo/bar', function(req) {
    let conn = mysql.connect(xxxx); // will throw error if connect failed
    ...
});
```

#### Router.prototype.complete(cb)
传入一个回调函数，当Router执行完成时，将结果传入回调函数，并将函数返回结果作为新的结果

**Demo**
```js
route.exact('/foo/bar', function(req) {
  return view.render('bar')
});

route.complete(function(req, resp) {
  if(resp.status !== 404) {
    resp.setHeader('X-Frame-Options', 'deny')
    logger.write(req, resp); // save access log
  }
  return resp;
});
```