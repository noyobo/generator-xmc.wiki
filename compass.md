## Install http://compass-style.org/
请确认本地已安装:
- ruby
- compass

```
$ gem update --system
$ gem install compass
```

如果你看到类似的 `ERROR:  Could not find a valid gem` 的错误提示, 请参照 https://github.com/jekyll/jekyll/issues/1409 更改 gem sources

使用淘宝的镜像
```bash
$ gem sources --remove http://rubygems.org/
$ gem sources -a http://ruby.taobao.org/
$ gem sources -l
*** CURRENT SOURCES ***
http://ruby.taobao.org    
$ gem install rack 
```

```bash
$ gem list compass  # 查看 compass 安装情况

*** LOCAL GEMS ***

compass (1.0.1)
compass-core (1.0.1)
compass-import-once (1.0.5)
```

## compass 用法指南

> 推荐阅读: http://www.ruanyifeng.com/blog/2012/11/compass.html

## [gulp-compass-compile](https://www.npmjs.org/package/gulp-compass-compile)

基于 `gulp-compass-compile` 构建 scss