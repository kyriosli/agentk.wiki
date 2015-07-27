# AgentK 快速上手

**AgentK是什么**

AgentK是一个集应用开发与运行为一体的应用程序框架，从以下几个方面为开发者提供便利：

  - 注重编码规范: 关注项目结构、代码格式、模块规范、异步编程范式、注释与文档生成等方面，为持续开发迭代提供坚实的基础，减少因代码风格等问题导致重构的几率
  - 集成进程守护: 无需安装第三方工具，集成高可靠性的进程守护，最大限度减少代码bug导致服务不可用的可能性
  - 集成常用组件: 集成了路由器、模板引擎等常用的组件，方便快速搭建项目

**AgentK不是什么**

AgentK不是`Express`，后者偏向于应用开发框架。AgentK支持将面向`Express`框架开发的组件引入进来，具体请看[这里](legacy.js#middleware)

AgentK不是`PM2`，后者偏向于进程守护。AgentK提供了类似的功能，并提供了更多针对性优化

AgentK不是`Node.JS`，AgentK将ES6模块代码翻译为`Node.JS`可执行代码，并对面向`Node.JS`开发的功能提供了支持

**如何安装**

你可以通过`npm`安装AgentK:

    npm install kyriosli/agentk -g

Windows用户如果使用非MingGW32等bash子环境，请看[这里](structure#q-%E5%A6%82%E4%BD%95%E5%9C%A8windows%E4%B8%8B%E8%BF%90%E8%A1%8Cak)

使用bash/zsh的用户还可以[启用自动补全](auto_completion)

**如何创建项目**

你可以在空目录下运行`ak init`来创建一个项目，然后使用`ak run`来运行它。

默认创建的项目包含了一个使用了路由器和模板引擎驱动的网站，并包含一个简单的教程。你可以尝试完成该教程来熟练AgentK的使用

**如何修改项目配置**

项目的配置一般存放在`manifest.json`中，包含以下配置项:

  - `workers`: worker进程数（必须使用`ak start`命令启动才生效）
  - `directory`: 工作目录（指代码读写文件时的当前目录，绝对路径或相对于工程根目录）
  - `stdout` `stderr`: 标准输出重定向文件（绝对路径或相对于工作目录，必须使用`ak start`命令启动才生效）
  - `config`: 可选的配置项，可以在代码中通过`manifest.config`来访问。在默认项目中提供了以下配置项:
    - `config.port`: 监听的http服务端口
    - `config.view_engine`: 默认的模板引擎（使用缺省模板文件名，如`index`时，将使用默认模板引擎，并尝试读取`index.<引擎名>`作为模板）
    - `config.views`： 模板文件路径（绝对路径或相对于工作目录）

**如何启动项目**

除了通过`ak run <directory>`外，还可以通过`ak start <directory>`来启动项目，后者将读取`manifest.json`并根据`workers`和`stdout` `stderr`配置来启动进程并启用集群和输出重定向机制

**获取更多帮助**

通过`ak help <command>`可以获得各个命令的帮助信息，你也可以参考[教程](turtorial)或在[issue](../issues)中提问来获得帮助