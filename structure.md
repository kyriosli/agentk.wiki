# AgentK 架构
感谢您对AgentK框架的热情！下面我将从[功能点](#功能点)、[程序结构](#程序结构)和[原理](#原理)等方面讲解AgentK的架构

## 功能点
AgentK包含以下功能:

  - 一个进程守护器，可以控制应用程序启停，防止程序意外崩溃，并支持cluster
  - 一个模块编译加载器，可以将`ES6`风格书写的模块编译并执行
  - 一个`coroutine`外壳，可以支持异步事务的协程化书写
  - 一个模块server，可以将模块发布到server上
  - 若干以协程风格封装的模块，封装了以下功能
    - HTTP服务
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
我们将以Q/A的方式解释AgentK的原理，读者有不明白的问题也可以在[issues](../issues)里面提出来，我将会整理到wiki中

### 命令行
#### Q: 为什么以全局方式安装AgentK / 为什么可以使用`ak`命令运行 / `ak`命令是如何运行的

AgentK 在`package.json`里面包含了`"bin"`条目，其内容为:

  "bin": {
    "ak": "bin/agentk.js"
  },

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

#### Q: 如何在windows下运行`ak`
`ak`安装成功后，将创建一个`ak.cmd`文件，在`C:\Users\<用户名>\AppData\Roaming\npm`中，由于`/bin/sh`这一命令在windows下不存在，我们需要将它的内容改为：

    set HOME=%USERPROFILE%
    "C:\Program Files\nodejs\node.exe" --harmony "%~dp0\node_modules\agentk\bin\agentk.js" %*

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
系统将自动执行`daemon.sh`并将用户名和node的安装路径作为参数，并在`daemon.sh`意外退出时重新运行它。详细的