# AgentK 的config与trigger

为了方便定制与进阶使用，AgentK支持`config`命令，指定不同的系统参数，或自定义命令触发器。`config`命令的使用方法为:

```sh
ak config # 列出所有配置项
ak config xxxx # 打印配置项的值
ak config xxxx yyyy # 设置配置项
ak config -d xxxx # 删除配置项
```

如: `ak config foo.bar "Hello world"`，设置了名为`foo.bar`的配置项，其值为`Hello world`。

### 配置项

目前支持的配置项有:

  - module.server: 设置模块加载server，当依赖的模块在本地不存在时，将尝试从模块server进行加载，格式为`"host:port"`。如: `ak config module.server somedomain.com:8800`。
  - alias.*: 设置别名，可以通过别名来加快命令行使用，如: 运行`ak config alias.st status`成功后，运行`ak st`相当于运行`ak status`
  - trigger.*: 设置触发器, 详见下文

### 触发器

应用程序可以自定义触发器，来覆盖默认的行为或提供新的行为。例如: 默认的`reload`和`restart`一样，将杀死并重启所有worker。如果一个应用程序想自定义`reload`的行为，需要定义一个触发器:

首先，在`manifest.json`中定义一个名为`action`的属性，其值为:
```js
"action": {
  "reload": "src/triggers.js"
}
```
`reload`指向一个模块路径，相对于项目根目录。

然后在`reload`指向的模块(此处为`src/triggers.js`, 用户可自行指定为其它模块)中声明对应的函数:

```js
// src/triggers.js

export function reload() {
	console.log("reload triggered");
}
```

这样当在命令行运行`ak reload <program>`时，该函数将被调用。

除了默认的命令(`stop` `restart` `reload`)外，用户还可以自行定义触发器名称。比如我们想创建名为`foobar`的触发器，可以通过命令`ak config trigger.foobar 1`来声明，然后通过`ak foobar <program>`来触发。