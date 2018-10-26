# 说明

React 组件，用于生成二维码。第三方包，使用前先安装 `$ npm install qrcode.react`。

二维码，实际上就是一个字符串，通过特殊方式变换为图形展示。

# 示例

当做普通 html 标签用，有两个属性：
- value：要生成二维码的字符串；
- size：二维码的大小。

```
var React = require('react');
var QRCode = require('qrcode.react');

<QRCode value="http://facebook.github.io/react/" size={150} />,
```

