# 说明 

npm install 会有进度条，底层就是 `gauge` 库实现的，第三方库，使用前先安装：`$ npm install gauge`。

# 示例

```
var Gauge = require("gauge")

var gauge = new Gauge()

gauge.show("test", 0.20)

gauge.pulse("this")

setTimeout(function () {
    gauge.show("test", 0.50)
    gauge.pulse('that')
}, 1000)

setTimeout(function () {
    gauge.hide()
}, 3000)
```