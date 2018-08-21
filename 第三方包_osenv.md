# 说明

获取操作系统相关数据，使用前先安装 `$ npm install osenv`。

# 示例

```
var osenv = require('osenv')

var temp = osenv.tmpdir()      // 缓存目录 => /var/temp
var home = osenv.home()        // 当前登录用户主目录 => /Users/dkvirus
var path = osenv.path()        // $PATH 环境变量
var editor = osenv.editor()    // 系统默认使用文本编辑器 => vi 
var shell = osenv.shell()      // 系统默认使用 shell => /bin/bash 
var user = osenv.user()        // 当前系统登录用户名 => dkvirus
```