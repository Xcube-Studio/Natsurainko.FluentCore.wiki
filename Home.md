# 目录
+ [简介](#简介)
+ 作者的话
+ 如何调用FluentCore来启动游戏
+ 如何调用FluentCore来补全游戏文件
+ 如何调用FluentCore来实现验证和外置登录
+ 其他小功能的介绍
## 简介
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
  + 在此感谢

本项目依赖及运行环境:

+ [.NET 5 Runtime](https://dotnet.microsoft.com/download/dotnet/5.0)
+ [Newtonsoft.Json](https://www.newtonsoft.com/json)

>
>
>
