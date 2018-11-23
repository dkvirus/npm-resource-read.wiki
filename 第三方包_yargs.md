# 说明

写命令行工具时获取选项参数的工具库，第三方库使用前先安装：`$ npm install yargs`。

# 示例

test-yargs.js

```
#!/usr/bin/env node
const argv = require('yargs').argv

console.log(argv)
```

运行：`node test-yargs.js --ships 4 --distance 22` => 控制台打印：

```
{ _: [], ships: 4, distance: 22, '$0': 'src/yargs.js' }
```