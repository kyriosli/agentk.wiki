# 单元测试和集成测试
测试是编程过程中不可或缺的一部分，AgentK提供了简单的测试框架，用于运行单元测试和集成测试。在编写代码时，可以对模块代码进行单元测试，也可以为[路由器](module_router)配置进行集成测试。


测试代码应该位于项目目录的`test`目录下，通过`ak test`命令加载并运行测试代码。

## 编写单元测试
单元测试针对于常见的测试场景，用于测试模块的函数代码是否按照设计的逻辑处理输入并返回结果。比如我们有`math`模块提供了计算绝对值的函数`abs`:
```js
// src/module/math.js:
export function abs(x) {
	return x >= 0 ? x : -x
}
```
我们可以在`test`目录下创建一个`math.js`:
```js
// test/math.js:
import * as math from '../src/module/math.js';
const assert = require('assert'), assertEqual = assert.strictEqual;

let test = new Test("math");
test.test("abs", function () {
    assertEqual(math.abs(1), 1);
    assertEqual(math.abs(0), 0);
    assertEqual(math.abs(-1), 1);
    assert(Object.is(math.abs(NaN), NaN));
});
```
然后在命令行中输入`ak test`运行代码。

这里用到的函数有:

**Test**
```js
function Test(name)
```
单元测试类构造函数，用来创建一个新的测试对象。

**Test.test**
```js
function test(title, callback)
```
启动一个测试。如果`callback`抛出异常，则测试失败，给出错误信息。

## 编写集成测试
除了单元测试，我们还可以对HTTP handler进行集成测试。集成测试的原理是模仿HTTP请求，调用handler, 得到返回的response，并从response中读出响应内容。

例如：下面的HTTP handler返回今天是星期几:
```js
// src/day.js
export default function() {
	return response.data('' + new Date().getDay())
}
```
我们可以写一个测试接口返回结果的用例:
```js
// test/day.js
import getDay from '../src/day.js';

let test = new IntegrationTest('http handle', getDay);
test.test('get', function () {
    let response = test.get('/');
    assertEqual(response.status, 200, 'bad response status');
    assertEqual('' + response.body, '' + new Date().getDay(), 'bad response content');
});
```

这里我们用到了新的类: `IntegrationTest`。

**IntegrationTest**
```js
function IntegrationTest(name, http_handle)
```
构造一个针对HTTP handle的集成测试对象。`http_handle`接受一个函数或一个[Router](doc/router.html#Router) 实例


**IntegrationTest.request**
```js
function request(options)
```
模拟一个HTTP请求，返回response对象


**IntegrationTest.get**
```js
function get(url, options)
```
模拟GET请求，并返回response