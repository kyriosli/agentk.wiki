# 模块server与发布模块

AgentK支持从远程自动下载依赖的模块，

## 启动server

在AgentK安装目录中自带了一个server目录，可以直接启动，也可以修改其配置文件。

**配置文件修改**

注：如果您是全局安装的AgentK，可能需要sudo权限来修改文件。
```sh
(sudo) vi /usr/local/lib/node_modules/agentk/server/manifest.json
```

```json
{
  "main": "index.js",
  "directory": "",                      -- 工作目录
  "stdout": "log/stdout.log",           -- server日志
  "stderr": "log/stderr.log",
  "config": {
    "storage": {
      "name": "file",
      "directory": "modules",           -- 模块存储目录
      "host": "www.example.com:8800"    -- 本机域名＋端口
    },
    "port": "8800"                      -- 监听端口
  }
}
```
其中的配置项有: 

  - `directory` 工作目录(绝对路径或相对于`manifest.json`所在目录)
  - `config.storage.directory` 用户上传模块的存储目录(绝对路径或相对于工作目录)
  - `stdout`和`stderr` 标准输出重定向到文件路径(绝对路径或相对于工作目录)
  - `config.storage.host` 本机其它项目默认下载路径
  - `config.port` 监听端口

配置修改指南:

  1. 如果您想修改server执行目录，可以只改`directory`
  2. 如果您想要本机项目从本机加载代码，可以将`config.storage.host`改成`localhost:8800`
  3. server还支持将代码上传到阿里云存储，您可以将config改成以下形式来启用:

```json
"config": {
    "storage": {
        "name": "aliyun_oss",
        "keyfile": "/home/kyriosli/oss.json",
        "bucket": "bucket_name",
        "host": "bucket_name.oss-cn-beijing.aliyun.com"
    }
}

```

其中`bucket`和`host`中的区域需要改为实际值。然后在`/home/kyriosli/oss.json`中填写:

```json
{
    "ak": "***********",
    "secret": "**************************"
}
```

## 发布模块

发布模块前，需要配置server host。有三种指定server host的方式，按照优先级顺序分别为：

  1. 环境变量，设置如`set MODULE_SERVER_HOST=localhost:8800`
  2. config，如`ak config server.host localhost:8800`
  3. 修改`server`的`manifest.json`，指定`config.storage.host`

进入要发布的模块所在目录(一般在项目目录的`src/module`)，运行`ak publish module_name`发布模块。

注意：

  1. `ak publish`命令支持一次发布多个模块
  2. 模块名不包含`.js`
  3. 配置自动补全后，`ak publish`命令支持对模块名称进行补全
