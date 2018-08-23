## 1. 继承 EventEmitter

process 是 EventEmitter 的实例对象，也有 on 和 emit 方法。

```
// 监听事件
process.on('some_event', function() { 
    console.log('some_event 事件触发'); 
});

// 触发事件
setTimeout(function() { 
    process.emit('some_event'); 
}, 3000); 
```

## 2. 全局属性

属性 | 说明
--- | ---
`process.platform` | 查看系统是 'win32'(windows) 还是 'darwin'(mac)
`process.arch` | 查看系统是 x64(64位系统) 还是 x86(32位系统)
`process.version` | node 版本：v8.11.3
`process.pid`| node程序进程号
`process.getuid()` | 当前运行的 process 自身进程号
`process.title = 'npm'` | 属性用于获取或设置当前进程在 ps 命令中显示的进程名字

## 3. process.argv

输出命令行参数，返回值是一个数组，第一个值为 node 安装路径，第二个值为命令脚本路径，之后才是传递的参数。

```
$ npm logo 
```

```
[ '/Users/dkvirus/.nvm/versions/node/v8.11.3/bin/node',
  '/Users/dkvirus/.nvm/versions/node/v8.11.3/bin/npm',
  'logo' ]
```

## 4. process.execPath

返回 node 安装路径。

## 5. process.env 

查询或者设置环境变量。

```
// 查询所有环境变量
console.log(process.env)

// 设置环境变量
process.env.HOME='/Users/dkvirus'
```

## 6. process.exitCode

当进程正常结束，或通过process.exit()结束但未传递参数时，此数值标识进程结束的状态码。