# HTTP 模块

`HTTP`是AgentK的核心模块，许多其它模块依赖于它。作为Node.JS的经典应用场景：HTTP服务器，AgentK在HTTP相关服务的模块化封装时进行了细心的设计，以尽量方便使用，杜绝错误。

各个API的详细文档可以参考[这里](doc/http.html)

### 快速上手

#### 创建一个http server

`http`模块的`listen`([文档](doc/http.html#fun-listen))方法提供了创建服务器的支持，它接受若干个参数: 端口号、handler、backlog等，并在成功时返回一个`server`对象。如果创建失败（如端口绑定失败等），抛出一个异常。handler接受一个`Request`，并返回一个`Response`

```js
import * as http from 'module/http';

let server = http.listen(8080, function(req) {
	return new http.Response("Hello world!")
});
console.log("server started at", server.address());
```

#### 发送一个http请求

`http`模块的`fetch`([文档](doc/http.html#fun-fetch))方法提供了发送请求的支持，它接受一个`Request`对象，或者一个`url`和`options`，并返回一个Promise。如果请求成功，Promise将异步返回一个`Response`. 

```js
import * as http from 'module/http';

let resp = co.yield(http.fetch('http://www.example.com'));
console.log(resp.status)
```

### HTTP API

HTTP API包含HTTP请求和响应过程中涉及到的数据交互相关的类: `Headers` `Body` `Request` `Response`

#### class Headers

`Headers`([文档](doc/http.html#class-Headers))是对HTTP请求头的抽象。可以在发起请求及响应客户端请求时使用该类

```js
let headers = new http.Headers();
headers.append("Content-Type", "application/x-www-form-urlencoded");

http.fetch('http://www.example.com/api', {
	method: 'POST',
	headers: headers,
	body: http.buildQuery({"foo": "bar"})
})
```

在`Request`和`Response`类中 ，可以通过`headers`成员得到其请求头或响应头。在`Request`和`Response`类的构造函数中均可以通过key-value对直接设置头，无需手动创建。如：
```js
http.fetch('http://www.example.com/api', {
	method: 'POST',
	headers: {"Content-Type": "application/x-www-form-urlencoded"},
	body: http.buildQuery({"foo": "bar"})
})
```

#### class Body

`Body`([文档](doc/http.html#class-Body))是对HTTP请求体/响应体的抽象。实际使用中`Body`并不被单独使用，而是通过`Request`和`Response`类继承该类。`Body`包含若干用来进行数据读取的函数，可以用来读取请求体/响应体的内容。

`Body`的构造函数接受`string` `Buffer` `ArrayBuffer` `stream`类型的参数，会自动根据参数类型选择最高效的读取方式。

#### class Request extends Body

`Request`([文档](doc/http.html#class-Request))是对HTTP请求体的抽象，并封装了若干函数，为便利地创建HTTP请求以及读取来自客户端的请求参数提供帮助。

一个`Request`对象有以下属性:

  - method: 请求方法，如: `"GET"` `"POST"`
  - url: 完整的请求url，如: `"http://www.example.com/foo"`
  - scheme: 请求协议，如: `"http:"`
  - host: 请求的Host头，包含主机名/IP和端口号。如: `"www.example.com:8080"`
  - hostname: 请求的主机名或IP，如: `"www.example.com"`
  - port: 请求的远程端口号，如: `"8080"`
  - originalUrl: 请求的原始路径，包含路径名和查询串仅在`listen`函数的`handler`中有效，如: `"/foo/bar?abc=123"`
  - pathname: 请求的路径名，如: `"/foo/bar"`
  - search: 请求的查询串，如: `"?abc=123"`
  - query: 请求的查询参数列表，如: `{"abc":"123"}`
  - cookies: 请求的cookie列表，如: `{"abc":"123"}`

`Request`的构造函数原型为:

```js
function Request(url, options)
```


#### class Response extends Body

`Response`([文档](doc/http.html#class-Response))是对HTTP响应体的抽象，并封装了若干函数，为便利地创建HTTP响应以及读取来自服务端的响应内容提供帮助。

一个`Response`对象有以下属性:

  - status: 响应状态码，如: `200` `404`
  - statusText: 响应状态说明文字，如: `OK` `Not Found`
  - ok: 响应状态是否是完整的成功响应，即`status`在200~299之间
  
`Response`的构造函数原型为:

```js
function Response(body, options)
```

`Request`和`Response`的构造函数均接受一个可选的options参数，可以指定请求/响应相关参数。支持的参数有

  - options.method: 请求方法，默认为`'GET'`(仅`Request`)
  - options.status: 响应状态，默认为`200`(仅`Response`)
  - options.statusText: 响应状态文本，默认根据`status`自动补全(仅`Response`)
  - options.headers: 请求/响应头，`Headers`类的实例或key-value对
  - options.body: 请求体，默认为空(仅`Response`)

此外，`Response`还提供了若干静态方法，用来快速生成响应：

  - function Response.error(status, body) 响应错误信息
  - function Response.json(data) 响应JSON对象
  - function Response.redirect(url) 响应url重定向
  - function Response.file(path) 响应本地文件

