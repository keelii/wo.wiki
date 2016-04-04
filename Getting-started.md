# 快速入门

wo 是一个 <abbr title="Command Line Interface">CLI</abbr> 工具，这表示你只能用命令行的形式来完成任务, wo 仅提供了四个主要的命令，几乎可以满足日常开发使用

wo 的名字来源于一句英语口语：「Wow, that's amazing.」

## 命令简介

### $ wo gen

使用 wo gen 命令可以新建一个项目，系统会自动生成一个规范的项目目录结果和一些测试文件

    # project_name 默认是 project
    wo gen [project_name]
    # 不新建文件夹，仅在当前初始化新项目，添加 --currdir 参数
    wo gen --currdir

### $ wo build

打包出上线需要的文件

1. 压缩脚本，添加文件头时间缀
2. 编译 sass ，替换图片路径为线上绝对路径，添加文件头时间缀
3. 压缩优化 png 图片
4. copy 不用处理的文件，比如鼠标图片 .cur
5. [可选 --nunjucks]打包生成静态 html 页面
6. [可选 --sprite]生成雪碧图片 sprite, 图片较多时生成比较耗时，需要的时候生成即可

### $ wo start

开启本地服务器,开始本地开发流程

1. 打包出源文件到本地服务器目录：默认 `www`
2. 启动本地服务器根目录指向 `www`
3. 监控项目里面 sass, template 文件变化实时编译输出到服务器根目录

### $ wo deploy

打包出源文件并且部署静态资源到到测试环境

1. 打包出源文件
2. 以ftp的方式上传源文件到测试环境中

### $ wo clear

清除缓存文件，默认直接删除 build 和 www 目录

## 目录结构及用途

使用 wo new 命令新建出项目的结构如下：

    / project
    ├─.www
    └─app
        ├─components
        │  └─module
        ├─tests
        │  └─jasmine
        │      └─spec
        └─views
            ├─layout
            └─maco

* app 表示项目级别的源文件，比如样式、脚本
* components 表示独立功能组件，可以被页面引用多次，甚至跨项目复用
* views 表示项目页面模板，最终生成静态页面
* www 表示使用 wo start 命令后启动的本地服务目录指向

## component 的定义

某些模块维护、迭代到一定时间需要从项目里面抽离出来，每个 componet 都有只属于这个组件的资源文件：
sass, template, javascript 比如示列项目中的 footer 组件：

    / footer
    ├── footer.html
    ├── footer.js
    ├── footer.scss
    └── i
        └── npm.png

这样做有几个好处：

1. 有利于组织项目内模块化
2. 跨项目复用

几点建议：

* 组件内部资源**主**文件建议与 **组件名同名** ，否则会影响发布出来的html资源引用关系
* 一但组件独立成 component, 建议内部资源尽量 **不要** 对项目资源产生依赖

## views 的定义

views 是我们实践开发的产出，最终会被编译成 html 交付，我们的示例项目里面文件目录是建议的规范

    / views
    ├── inc
    │   └── footer.html
    ├── layout
    │   └── layout.html
    ├── maco
    │   ├── default.html
    │   └── user.html
    ├── page1.html
    └── index.html

* inc/ 表示静态的 html 模块，比如：公共头尾
* layout/ 表示页面需要从这些模板继承而来, layout 并不 **实现** 页面的块，它只规定页面的公共部分
* maco/ 表示页面可以复用的静态 html 片段, 比如生成一个通用 list
* \*.html 文件表示具体业务页面，比如：`intro.html, home.html, list.html`

## 还有一点

如果想要更好的使用 wo 来开发项目，学习好下面几样技术有很大帮助：

1. [sass](http://sass-lang.com/)
2. [nunjucks](https://github.com/mozilla/nunjucks)
3. [glob](https://github.com/isaacs/node-glob)
4. [nodejs](http://nodejs.org/)
