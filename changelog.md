### 2016-11-08 1.6.2
  - 添加`<Promise>.yield()`方法，以简化`co.yield(<Promise>)`语法

### 2016-07-29 1.6.0
 - 将`esprima`替换为`acorn`
 - 增加对`async/await`的支持
 - 将测试脚本移除项目，移动到`agentk-modules`项目中

### 2016-07-20 1.5.7
 - 修改`--watch`行为，将根据manifest指定的`main`文件路径寻找其中的`src`目录，如果找不到，则继续使用`${program_dir}/src`

### 2016-07-15 1.5.5
  - 将模块从版本管理中移除

### 2016-05-09 1.5.0

  - 重构ransformer！

### 2016-01-07 1.4.1

  - builder支持选项化编译

### 2015-12-21 1.4.0

  - 使用新的compiler，以ast变换取代字符串替换的方式进行编译


### 2015-12-15 1.3.4

  - 增加版本号显示
  - 去除`ak update`命令的目录参数，改为指定模块名

### 2015-12-14 1.3.3

  - 增加对es6解构声明和解构赋值的支持
  - 增加对es6默认参数的支持
  - 重构跨进程通讯机制，增加`process.sendAndWait` API，master中模块改为按需加载

### 2015-11-03 1.2.5

  - 增加 --dir 参数支持，兼容多种运营服务机制

### 2015-09-16 1.2.0

  - 重写HTTP接口，提供类似fetch api的 Headers/Body/Request/Response 类定义

### 2015-09-10 1.1.0

  - 增加对[类声明](es6_class)的支持

### 2015-09-09 1.0.1

  - 增加了[Router](module_router)预编译功能，能够将级联Router编译为一个js函数，提升运行时性能
  - 增加Router [completion](module_router#router-prototype-complete-cb)功能，能够在Router执行成功时执行回调函数