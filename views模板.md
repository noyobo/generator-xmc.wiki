## views

`.xtpl` 文件采用 https://github.com/kissyteam/xtemplate 语法

开发中 require `views` 需要引用 `../views/t-render`

比如:

```javascript
var a = require('./mods/a');
var hello = require('./views/hello-render') // 一定要加上 -render !

module.exports = function() {
    var html = hello({name:'world'})
    alert(html)
    a.init();
    if ('@DEBUG@') {
      console.log('when @DEBUG@ show log');
    };
}
```

> 如果你使用的是 sublime text 推荐 : https://sublime.wbond.net/packages/Xtemplate 语法高亮插件