# YinwuClientVer · Velocity 客户端版本中继

在代理已将客户端协议转换为后端版本时，中继从 ViaVersion 或 Velocity 获取玩家的原始协议版本，在 `ServerPostConnectEvent` 触发后通过该玩家的 `yinwu:clientver` 通道通知后端。

将 [发布页](https://github.com/YinwuPotato/YinwuServux/releases/latest) 中的 `yinwu-clientver-1.0.0.jar` 放到 Velocity 的 `plugins/`，将 YinwuServux 主包放到 Canvas 后端。重启代理和后端后检查握手。共用协议号的游戏版本还需要配置后端的版本改写表。

## 从源码构建

使用 JDK 25，将 Velocity API、Guice、SLF4J 及相应编译依赖放到本目录的 `libs/` 下，在本目录执行以下命令。ViaVersion 是可选依赖。

```bat
javac --release 21 -encoding UTF-8 -proc:none -cp "libs/*" -d out src\io\yinwu\clientver\YinwuClientVer.java
jar --create --file yinwu-clientver-1.0.0.jar -C out . -C src velocity-plugin.json
```
