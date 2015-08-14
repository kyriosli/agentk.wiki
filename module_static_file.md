# AgentK 静态文件处理模块

[文档](http://kyriosli.github.io/agentk/doc/static_file.html)

示例：
```js
import Router from 'router.js';
import staticFile from 'static_file.js';
let route = new Router();
route.prefix('/static/', staticFile('static'))
```

**staticFile函数**

`staticFile`函数的原型为:
```js
function staticFile(directory, option)
```
`directory`是静态文件目录，`option`是可选项。支持的选项有:

  - no_cache:`boolean` 禁用缓存，默认为false
  - expires:`number` 浏览器端缓存时间(ms), 默认为0
  - cached:`number` 服务端缓存时间(ms), 默认为 3s
  - gzip:`boolean` 是否启用gzip, 默认为false

**mime type**

可以通过全局方式设置mime type, 如:
```js
import {mimeTypes} from 'static_file.js';

mimeTypes.mp3 = 'audio/mpeg'
```