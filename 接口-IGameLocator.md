#### 目录

- [定义](#定义)
- [第一章](#chapter-1)
- [第二章](#chapter-2)

## 定义

用于获取 .minecraft/versions 目录中所有正确的 `GameInfo`，其中提供三个方法  

1. 快速遍历 `IEnumerable<GameInfo> EnumerateGames()`
2. 正常遍历，并找出错误的核心 `IReadOnlyList<GameInfo> GetGames(out IReadOnlyList<string> errorGameNames)`
3. 针对某个特定的 `绝对Id` 查找对应的 `GameInfo`

希望被创建在一个专门的 `游戏核心管理服务` 下，并被复用

## IGameLocator