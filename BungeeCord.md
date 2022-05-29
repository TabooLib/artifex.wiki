# BungeeCord

由 Artifex 内置的运行于 BungeeCord 平台下的几种组件，独立脚本或工程脚本均可以使用。

## 类型适配函数

用于快速创建 BungeeCord 相关类型：

```kotlin
// 获取玩家
fun bungeePlayer(name: String): ProxiedPlayer?

// 获取所有在线玩家
fun bungeePlayers(): List<ProxiedPlayer>

// 获取服务器对象
fun server(name: String): ServerInfo?

// 获取所有在线服务器
fun servers(): Map<String, ServerInfo>

// 将 TabooLib 类型转换为 BungeeCord 类型
fun ProxyCommandSender.bungeePlayer(): ProxiedPlayer
fun ProxyCommandSender.bungeeSender(): CommandSender
```
