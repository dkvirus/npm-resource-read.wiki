# 说明

npmlog 包中使用，解决终端输出会被阻断的问题，啥意思？？

# 示例

```
const setBlocking = require('set-blocking')
setBlocking(true)
console.log(someLargeStringToOutput)
```