# 创建rc脚本

很多服务器系统通过rc脚本来控制服务的启停（如上线前停止服务，上线后启动服务），AgentK提供了生成rc脚本的支持，可以为某个项目生成一个启动脚本。

使用方法如下：
```sh
(sudo) ak rc-create script_name /path/to/project --user=www
```
将创建名为`/etc/init.d/script_name`的脚本，支持`start|stop|restart|reload|status`命令，使用`www`用户执行`AgentK`对项目进行启动/停止/重启等操作。

`rc-create`支持的参数有：

** user **

提供一个用户名，将以该用户的身份调用AgentK。默认为root

** alias.xxx **

添加新的命令，或覆盖默认命令的行为。如果项目支持额外的trigger(详细参见[config与trigger](config_and_trigger))，可以在这里指定；如果需要覆盖某个命令的行为（如一个上线任务使用的发布系统会自动在上线完成时调用`start`命令，而这个任务只是更新了配置文件，可以通过alias将`start`覆盖为`reload`）。如:


  - `--alias.foobar=foobar` 添加名为`foobar`的触发器命令
  - `--alias.foobar=foobaz` 添加名为`foobar`的命令，将触发名为`foobaz`的触发器
  - `--alias.start=reload`  将`start`命令覆盖为`reload`命令