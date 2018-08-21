# 说明

使用 node 原生 fs 删除目录，如果该目录下还有子文件就无法删除。`rimraf` 不管有没有子文件，都给干掉，跟 linux 系统里 `rm -rf` 命令比较像。使用前需要先安装 `$ npm install rimraf`。

# 示例

```
var rimraf = require('rimraf')

// 同步删除，不管 work 目录下是否有子文件，都给删掉
rimraf.sync('D://work')
``` 