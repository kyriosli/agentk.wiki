## 使用ES6语法 ##

AgentK 提供了一个子系统，可以将Node.JS目前不支持的ES6语法翻译为ES5语句。下面罗列了可以用到的语法特性，以及存在的需要规避的问题：

### 一、let/const

AgentK对`let/const`的支持通过强制指定Node.JS的启动参数为`--harmony`来实现。通过将变量类型指定为`let/const`来实现其块级作用域.

```js
{
    let xxx = 1;
    var yyy = 2;
}
typeof xxx // undefined
typeof yyy // number
```

### 二、字符串模板

AgentK在低版本Node.JS(<4.0)中将字符串模板编译为字符串和变量的拼装，如
```js
url = `http://${host}:${port}${pathname}?${query}`;
// 等价于
url = 'http://' + host + ':' + port + pathname + '?' + query + '';
```

### 三、Class

AgentK在低版本Node.JS(<4.0)中将`class`语句/表达式编译为基于原型的js类声明，如
```js
class Test {
    constructor () {
        this.firstname = 'John';
        this.lastname = 'Smith';
    }

    get name () {
        return this.firstname + ' ' + this.lastname
    }

    say(text) {
        alert(this.name + " says: " + text)
    }
}
```

`class`还支持`extends`指定父类，并通过`super`关键字访问父类的构造器和方法
```js
class MyTest extends Test {
    constructor () {
        super();
    }

    sayHello() {
        super.say("hello");
    }
}
```

### 四、速记

对象构造器中可以省略`property`与key相同，或者`property`为函数的情景:

```js
var test = 'hello'
var obj = {test}; // {test: 'hello'}
var obj = {
    foo () {
        //
    }
} // {foo: function}
```

### 五、箭头函数

使用箭头来更快地声明函数：

```js
[1, 2, 3, 4, 5].map(x => x * x); // [1, 4, 9, 16, 25]
test = (a, b) => {
    if(a) {
        // blah
    }
    ...
    return b;
};
```

注意：如果在非Block箭头函数中返回对象表达式，需要加上括号：
```js
[1, 2, 3, 4].map((x, i) => ({
    index: i,
    value: x
})); // [{index: 0, value: 1}, ...]
```

** 注意： ** 在低版本Node.JS(<4.0)中，在箭头函数中使用`arguments/this`表达式会得到一个错误的值

### 六、变长参数

在函数参数声明的末尾可以声明一个剩余参数列表，接受变长参数:

```js
function test(a, ...b) {
    console.log(b); // [2, 3, 4]
}
test(1, 2, 3, 4);
```

变长参数也可以用在类方法中:
```js
class Test {
    test(a, ...b) {
        //
    }
}
```

** 注意： ** 剩余参数机制在箭头函数中使用了旧版本js引擎的一个bug，此特性在0.12.x，4.x, 5.x上测试通过

### 七、默认参数

在函数中可以为参数指定默认值:
```js
function test(a, b = 2, c = a + b) {
    console.log(c); // 3
}
test(1);
```

默认参数可以和变长参数在一起使用：
```js
function test(a, b = 2, ...c) {
    return a + b + c.length
}
test(1); // 3
test(1, 1); // 2
test(1, 3, 5, 7); // 6
```

### 解构赋值

通过解构赋值可以将对象中的某个值批量赋予某个变量：
```js
// 用于变量声明
function test() {
    return {a: 1, b: 2, c: 3}
}
let {a, b, c} = test();
console.log(a, b, c); // 1 2 3

// 可以指定别名
let {foo: bar} = {foo: 1234};
console.log(bar); // 1234

// 用于变量赋值
[a, b, c] = [4, 5, 6];
console.log(a, b, c); // 4 5 6

// 可以嵌套使用
{a, foo: {b}} = {
    a: 7,
     foo: {
        b: 8
    }
};
console.log(a, b); // 7 8

// 可以指定默认值
({a, b = 1}) = {a: 2};
console.log(a, b); // 2 1

// 用于函数参数
function test({a, b}) {
    console.log(a, b) // 1 2
}
test({a: 1, b: 2});

// 可以和函数默认参数一起使用
function test({a, b} = {a: 1, b: 2}) {
    console.log(a, b); // 1 2
}
test();

// 甚至可以这么写:
function test([a, b = 2] = [0]) {
}

// 用于for...of
let cases = [{x: 0}]
for(let {x} of cases) {
    console.log(x); // 0
}

// 可以对对象进行赋值
let test = {};
[test.a] = [1];
({b: test.b}) = {b: 2}
console.log(test); // {a: 1, b: 2}