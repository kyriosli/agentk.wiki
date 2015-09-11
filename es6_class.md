#　ES6 类的声明

在ES6中支持以`class`关键字声明一个类，以更优美的形式书写面向对象的代码。AgentK中对其提供了有限的支持，请阅读以下说明得到使用方式及AgentK对类的声明的支持信息。

### 声明类

类的声明形式为:
```js
class ClassName <extends SuperClassName> {
    // method declarations
}
```
类可以可选地指定最多一个父类。可以在类body中声明类函数。

### 函数声明

函数声明有四种类型: `constructor` `method` `get` `set`.

#### constructor

`constructor`是一个类的构造函数，在`new`表达式中被调用，

示例代码:
```js
class Student {
    constructor (name) {
        console.log("constructor called");
        this.name = name;
    }
}

let bob = new Student("Bob Scott");
console.log(bob.name); // "Bob Scott"
```

#### method

可以为类声明多个函数:
```js
class Player {
    play () {
        this.playing = true;
    }

    stop () {
        this.playing = false;
    }
}

let player = new Player();
player.play();
console.log(player.playing); // true
```
可以通过`static`关键词将方法声明为静态方法，如:
```js
let instance = null;
class Player {
    static getInstance() {
        if(!instance) {
            instance = new Player();
        }
        return instance;
    }
}

// 调用静态方法
Player.getInstance();
```

#### getter 与 setter

类可以声明`getter`与`setter`。`getter`与`setter`在属性被访问时被调用

示例代码:
```js
class Player {
    get playing () {
        // 
        return this._playing;
    }

    set playing (playing) {
        console.log("playing set to " + playing);
        this._playing = playing;
    }
}

let player = new Player();
player.playing = true;
```

### 继承与`super`

在类声明时，可以通过`extends`关键词指定父类名。父类名称是一个当前上下文可见的标识符，如:

```js
class Person {
    constructor (name) {
        this.name = name;
    }

    sayHi () {
        alert("Hi, " + this.name);
    }

    getInfo () {
        return "name=" + this.name;
    }
}

class Student extends Person {
    constructor (name, grade) {
        super(name);
        this.grade = grade;
    }

    getInfo () {
        return super.getInfo() + "; grade=" + this.grade;
    }

}

let bob = new Student("Bob Scott", 10);
bob.sayHi(); // "Hi, Bob Scott"
console.log(bob.getInfo()); // "name=Bob Scott; grade=10"
```
我们看到: 在构造函数中，可以通过`super()`调用父类的构造函数；也可以通过`super.xxx()`调用被覆盖的父类方法

### 导出类

以下的导出方式是被允许的：
```js
class Test {
    ...
}
// 1. 以类名为符号导出
export Test;

// 2. 以别名导出
export Test as Class_Test;

// 3. 导出为默认符号
export default Test;

// 3. 直接导出
export class Test {
    ...
}

// 4. 直接导出为默认符号
export default class Test {
    ...
}

// 5. 直接导出为默认符号，匿名类
export default class {
    constructor () {}

    foobar () {
        return new constructor(); // 匿名类内部可以通过`constructor`访问构造函数
    }
}
```
