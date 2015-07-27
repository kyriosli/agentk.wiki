# AgentK 自动补全

AgentK支持`bash` 和 `zsh`环境的自动补全。你可以通过运行`ak completion`来获得关于自动补全的帮助。

建议将自动补全安装到你的shell环境的配置文件中，这样可以每次登陆或打开终端后立即生效。如:

    ak completion >> ~/.bashrc (or ~/.zshrc)

如果你有shell使用经验，也可以选择将自动补全安装到全局配置文件中，如:

    sudo ak completion > /etc/bash_completion.d/agentk

安装完后，通常需要重新登录或重新打开终端才能生效。不过你可以通过下面的命令立即生效:

    $(ak completion)

AgentK支持以下补全:

  - 对命令进行补全: 在只有一个参数，或者运行`ak help`时
  - 在`stop`/`restart`/`reload`/`logs`命令中，对当前运行的程序进行补全
  - 在`publish`命令中，对当前目录下的模块列表进行补全
  - 在`service`命令中，对子命令进行补全
  - 在`service install`命令中，对当前系统的用户名列表进行补全
  - 在`service uninst`命令中，对当前已安装的守护进程的用户名进行补全


更多阅读可以参考[这里](structure#q-ak%E5%91%BD%E4%BB%A4%E6%98%AF%E5%A6%82%E4%BD%95%E8%AF%86%E5%88%AB%E5%8F%82%E6%95%B0%E7%9A%84--ak%E7%9A%84tab%E8%A1%A5%E5%85%A8%E6%98%AF%E6%80%8E%E4%B9%88%E5%AE%9E%E7%8E%B0%E7%9A%84)