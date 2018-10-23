# 说明

打印工具包，打印的输出语句更好看。

# 示例

[完整中文文档](https://github.com/klauscfhq/signale/blob/master/docs/readme.zh_CN.md)

```
const signale = require('signale');

signale.success('Operation successful');
signale.debug('Hello', 'from', 'L59');
signale.pending('Write release notes for %s', '1.2.0');
signale.error('this is error')
signale.fatal(new Error('Unable to acquire lock'));
signale.watch('Recursively watching build directory...');
signale.complete({prefix: '[task]', message: 'Fix issue #59', suffix: '(@klauscfhq)'});
```

