# 目录
+ [简介](#简介)
+ [作者的话](https://github.com/Xcube-Studio/FluentCore/wiki/作者的话)
+ 如何调用FluentCore来启动游戏
+ 如何调用FluentCore来补全游戏文件
+ 如何调用FluentCore来实现验证和外置登录
+ 其他小功能的介绍
## 简介
+ 概述:一个由C#编写的跨平台模块化Minecraft启动核心

该项目的意义:

+ 为启动器开发者提供更加便利的、可靠的启动核心
+ 为其他启动核心开发者提供了一个可以修改并进行二次开发的基础
+ 作者本人自身的C#学习之路

该启动核心目前支持的功能:

+ 支持跨平台 (Windows/Linux上的调试已通过)
+ Minecraft游戏核心的查找
+ Minecraft的参数生成、启动封装 (支持启动最近更新的Forge-1.17.1)
+ 对Offline/Yggdrasil验证的支持
+ 支持AuthlibInjector并搭配Yggdrasil验证器实现外置登录
+ 支持多线程补全Assets、Libraries、游戏主Jar
+ 支持[Bmclapi](https://bmclapidoc.bangbang93.com/)下载源的调用
  + 在此感谢bangbang93提供镜像站服务 如果您支持我们 可以 [赞助Bmclapi](https://afdian.net/@bangbang93)

本项目依赖及运行环境:

+ [.NET 5 Runtime](https://dotnet.microsoft.com/download/dotnet/5.0)
+ [Newtonsoft.Json](https://www.newtonsoft.com/json)

> 您发现了我们项目中的bug? 对我们的项目中有不满意的地方? <br/>
> 或是您愿意加入我们，与我们一同开发？ <br/>
> 联系: Xcube Studio 工作室 QQ群:597704076 / a-275@qq.com (作者本人邮箱)
