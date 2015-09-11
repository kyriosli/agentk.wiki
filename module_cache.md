# 使用模块cache

模块的编译是非常耗时的过程，AgentK目前支持通过`node-shared-cache`([https://github.com/kyriosli/node-shared-cache](https://github.com/kyriosli/node-shared-cache))模块对编译结果进行缓存。

## 安装

`node-shared-cache`需安装到AgentK能够找到的地方，如果AgentK是全局安装的，则`node-shared-cache`同样需要全局安装；如果AgentK安装到了某个用户指定目录下，`node-shared-cache`也需要安装到该目录。

`node-shared-cache`仅支持Linux和OSX，开始前您需要安装以下依赖：

  - C++编译器
  - node-gyp

执行`(sudo) npm install -g node-shared-cache`开始安装和编译。

## 使用

AgentK默认使用1MB的内存进行缓存，缓存块大小为1KB，通过LRU算法进行Cache替换。在机器重启前，缓存会一直存在。

如果遇到了未知错误需要清空缓存，可以采取以下办法

** Linux (Centos / Fedora) **

删除 `/dev/shm/agentk-module-cache`

** Linux (Debian / Mint / Ubuntu) **

删除`/run/shm/agentk-module-cache`

** OSX **

运行 `node -e "require('/usr/local/lib/node_modules/node-shared-cache').release('agentk-module-cache')"`

