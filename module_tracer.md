# Tracer: 请求分析工具

Tracer 是AgentK提供的前端请求、后端请求分析工具, 可以分析前端HTTP请求中涉及的后端接口及其参数和返回值,帮助用户进行除错。

## 配置tracer

由于性能和安全性问题, 可以通过在不同环境使用不同的manifest文件, 或者环境变量等方式判断是否为生产环境, 并酌情启用tracer

如: 可以在beta环境的manifest中加入以下项目:

    "config": {
      "tracer": "../../logs/trace.log"
    }

然后在main模块(通常是`webapp/src/index.js`)的开头写上:

    if(manifest.config.tracer) {
        include('module/trace').setup(manifest.config.trace)
    }
    
这样, 在beta环境启动应用后,将把所有的请求记录到`logs/trace.log`文件中。


注意: 由于可能泄漏重要信息, tracer **务必** 不要在生产环境开启

## tracer.setup(path, \[options\])

必须调用tracer.setup才能启用trace功能。tracer的setup函数接受两个参数: `path` 和 `options`。`path` 是tracer生成日志的路径, `options` 是附加的选项。目前支持的选项有:
 
### options.getRemoteAddress

指定如何获取远程地址, 该选项接受一个函数, 将被传入一个`http.Request`对象, 并返回远程IP。默认的实现为: 获取HTTP socket的远端IP。

如果AgentK通过反向代理提供服务, 可以通过HTTP 头得到真正的远程地址, 如: 

    include('module/trace').setup(manifest.config.trace, {getRemoteAddress: req => req.headers.get('x-real-ip')})
    
## 查看tracer日志

可以通过浏览器查看tracer日志。访问`http://{server_ip}:{server_port}/_trace`即可打开控制台(如: [http://l-micefe1.h.beta.cn0.qunar.com:8000/_trace](http://l-micefe1.h.beta.cn0.qunar.com:8000/_trace))。

tracer不能经由nginx转发进行访问, 如果运行在beta环境, 请直接访问beta环境的IP或hostname,并加上服务的端口号。