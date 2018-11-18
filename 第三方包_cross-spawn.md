# 说明

跨平台的执行子进程的工具库，第三方库，使用前先安装：`$ npm install cross-spawn`。

# 示例

```
const spawn = require('cross-spawn');

// 异步执行方法
const child = spawn('npm', ['list', '-g', '-depth', '0'], { stdio: 'inherit' });

// 同步执行方法
const result = spawn.sync('npm', ['list', '-g', '-depth', '0'], { stdio: 'inherit' });
```