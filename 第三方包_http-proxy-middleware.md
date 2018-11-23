# 说明

截止2018.11.23，版本 v0.19.0，还没发布 1.0 版本。

代理中间件。

# 示例

```
var express = require('express');
var proxy = require('http-proxy-middleware');

var app = express();

app.use('/api', proxy({target: 'http://www.example.org', changeOrigin: true}));
app.listen(3000);
```

启动服务，原本访问接口为：`http://localhost:3000/api`。

使用代理后接口变为：`http://www.example.org/api`。