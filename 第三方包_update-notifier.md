# 说明

如果包有更新，下一次运行 cli 工具时会有提示。有个小限制，每次检查更新是在后台做的，并且 24 小时只会检测一次。

![update-notifier](https://raw.githubusercontent.com/wiki/dkvirus/npm-resource-read/images/update-notifier.png)

# 示例

```
const updateNotifier = require('update-notifier');
const pkg = require('./package.json');

const notifier = updateNotifier({pkg});

notifier.notify();
```