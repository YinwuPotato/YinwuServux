# YinwuServux · MiniHUD 数据同步

[下载 1.1.3 版](https://github.com/YinwuPotato/YinwuServux/releases/latest) · [English](README.en.md) · [LGPL-3.0](LICENSE)

在 Canvas 26.4.1 上实现 Servux 的容器预览、村民交易、实体信息和结构边界框。客户端安装对应游戏版本的 MiniHUD、malilib 及其依赖，开启 **Entity Data Sync** 和所需的 HUD 元素。

## 1.1.3 更新

- 结构同步按玩家和世界区分订阅。玩家切换维度或取消订阅后，迟到的区块任务与待发送数据会失效。
- 静止时每 40 tick 复查周边区块。已有队列继续逐 tick 分批处理，同一结构的重发间隔为 600 tick。
- 新配置的回退版本串改为 `servux-fabric-26.4.1`。能识别客户端版本时，仍优先按实际客户端应答。
- 配套中继 YinwuClientVer 1.0.1 会在版本消息未发出时记录警告，成功转发记录改为调试级别。

## 快速安装

| 安装位置 | 文件 | 作用 |
|---|---|---|
| Canvas 后端 `plugins/` | `yinwu-servux-1.1.3.jar` | 提供 `servux:entity_data` 与 `servux:structures` |
| Velocity 代理 `plugins/` | `yinwu-clientver-1.0.1.jar` | 在代理转换协议时向后端传递真实客户端版本 |

1. 停服，移出旧版，按表安装后重启。跨版本代理环境需同时安装后端插件和[版本中继](velocity-客户端版本中继/README.md)。
2. 后端首次启动会生成 `plugins/YinwuServux/config.yml`。本版面向 Canvas 26.4.1，新配置的回退版本串是 `servux-fabric-26.4.1`。升级时请核对已有配置和版本改写表。
3. 使用 `/yinwuservux status` 查看状态。管理命令也可用别名 `/yservux`，需要 `yinwu.servux.admin` 权限。

> 默认允许所有玩家查看附近容器。若需限制访问，设置 `permission: "yinwu.servux.use"`，并在权限管理插件中明确撤销普通玩家的默认授权，再按组授权。

## 1. 实体与方块实体协议

早期协议对照版本：`servux-fabric-26.3-0.12.2` + `minihud-fabric-26.3-0.41.2`

通道：**`servux:entity_data`**（模组用的是 1.20.5+ 的 custom payload 机制，线格式与 Bukkit 插件消息一致，
所以服务端插件可以直接和 Fabric 客户端对话）

所有包以 **varint 类型号**开头（**注意：类型号不是枚举序号**）：

| 类型号 | 名称 | 负载 | 方向 |
|---|---|---|---|
| 1 | S2C_METADATA | 原版 NBT | 服务端 → 客户端 |
| 2 | C2S_METADATA_REQUEST | 原版 NBT（`{version:2}`） | 客户端 → 服务端 |
| 3 | C2S_BLOCK_ENTITY_REQUEST | BlockPos（打包 long） | 客户端 → 服务端 |
| 4 | C2S_ENTITY_REQUEST | varint 实体 ID | 客户端 → 服务端 |
| 5 | S2C_BLOCK_NBT_RESPONSE_SIMPLE | BlockPos + int 长度 + gzip NBT | 服务端 → 客户端 |
| 7 | C2S_UNREGISTER_REPLY | 原版 NBT | 客户端 → 服务端 |
| 10/11 | S2C_NBT_RESPONSE_START / DATA | 分片（本插件暂未实现） | 服务端 → 客户端 |

其中 **gzip NBT 是 masa 自己的格式**（`DataByteBufUtils`）：

```
[int 长度][ gzip( [byte 类型=10][UTF 根名（空串）][NBT 负载] ) ]
```

等价于原版 `NbtIo.writeAnyTag(tag, output)`；本插件就是按这个字节序列手工拼的。

### 握手是硬性要求

客户端的校验很严格（`EntityDataManager.receiveServuxMetadata`）：

```java
int version = nbt.getIntOrDefault("version", -1);
String servux = nbt.getStringOrDefault("servux", "?");
if (version != 2 || !servux.startsWith("servux-fabric-" + MC_VERSION)) {
    // 不匹配 → 注销通道 + 把 MiniHUD 的 ENTITY_DATA_SYNC 关掉
}
```

所以服务端回的元数据**必须**含 `version = 2` 和以 `servux-fabric-<客户端自己的 MC 版本>` 开头的 `servux` 字符串。
**在此之前发的方块实体响应会被客户端直接丢弃**。

### 多版本支持（ViaVersion / ViaBackwards，2026-09-28 修订）

代理只翻译游戏协议，**不翻译自建通道的负载**，所以跨版本兼容只能由插件做。实测定论：

| | MiniHUD 0.38.16（1.21.11） | 0.40.7（26.2） | 0.41.2（26.3） |
|---|---|---|---|
| 包类型编号 | 1–13 | 1–13 | 1–13 |
| 握手元数据 | 原版 `writeNbt` | 原版 `writeNbt` | 原版 `writeNbt` |
| 数据响应 | masa gzip | masa gzip | masa gzip |

**线上格式完全一致**（1.21.11 那版只是类名混淆，`class_2540.method_10794` 就是 `FriendlyByteBuf.writeNbt`）。
唯一随版本变的是 `servux` 版本串 —— 而**客户端握手包里只有 `version`、没有版本串**（实测负载就是 16 字节的 `{version:2}`），
所以服务端必须自己查出客户端版本。客户端校验（MiniHUD 0.40.7 反编译）：

```java
int version = nbt.getIntOrDefault("version", -1);
String servux = nbt.getStringOrDefault("servux", "?");
if (version != 2 || !servux.startsWith("servux-fabric-" + MaLiLibReference.MC_VERSION)) {
    LOGGER.warn("entityDataChannel: Mis-matched protocol version! …");
    if (version >= 2) HANDLER.encodeClientData(UnregisterReply(...));   // 通知服务端注销
    HANDLER.unregisterPlayReceiver();
    Configs.Generic.ENTITY_DATA_SYNC.setBooleanValue(false);            // 功能直接关掉
}
```

因此插件通过 **ViaVersion API**（反射，无硬依赖）取客户端协议号并映射成 MC 版本名：

| 协议号 | `ProtocolVersion#getName()` | 回给客户端的版本串 |
|---|---|---|
| 777 | `26.3` | `servux-fabric-26.3` |
| 776 | `26.2` | `servux-fabric-26.2` |
| 774 | `1.21.11` | `servux-fabric-1.21.11` |

区间名（如 `26.1-26.1.2`）取前半段；读不到时退回 `config.yml` 的 `servux-version-string`。
识别成功且与自身版本不同时，每位玩家只记一条 INFO；`debug: true` 可看逐条明细。

#### 同协议号多小版本：必须用改写表兜（2026-09-28 实测踩到）

ViaVersion 与 Velocity 都**无法区分共用同一协议号的小版本**：

| 协议号 | 覆盖的 MC 版本 | ViaVersion 给出的名字 |
|---|---|---|
| 775 | 26.1 / 26.1.1 / 26.1.2 | `26.1-26.1.2`（区间） |
| 773 | 1.21.9 / 1.21.10 | `1.21.9-1.21.10`（区间） |

自动识别只能取区间前半段（`26.1`），于是**26.1.1 / 26.1.2 客户端会被它自己拒绝**：

```
Mis-matched protocol version! (Expected: 2 but got 2 running on: servux-fabric-26.1)
```

解决：`config.yml` 里两张改写表（改完 `/yinwuservux reload` 生效，无需重启）——

```yaml
# 按识别到的版本改写（影响该版本的所有玩家；若同协议号玩家版本不一，优先用下面按玩家名的表）
client-version-overrides:
  "26.1": "26.1.2"

# 按玩家名改写（key 不区分大小写，最保险）
player-version-overrides:
  ExamplePlayer: "26.1.2"
```

版本号问玩家即可（F3 调试界面第一行就是完整版本号）。

### 版本从代理拿：`velocity-客户端版本中继`

**实测发现后端拿不到真实版本**：代理上的 ViaVersion 已经把协议翻译成服务端版本，所以后端 ViaVersion 对 26.2 客户端也只报 26.3
（线上症状：26.2 客户端日志 `Mis-matched protocol version! (Expected: 2 but got 2 running on: servux-fabric-26.3)`，
随后 `Unknown custom packet payload: servux:entity_data`）。因此加了一个极小的 Velocity 插件：

- `yinwu-clientver-1.0.1.jar` → 放进 `velocity\plugins\`
- 它取玩家的**原始**协议版本（优先 ViaVersion 的 `ViaAPI#getPlayerProtocolVersion`，退回 Velocity 自带的 `Player#getProtocolVersion`），
  在 `ServerPostConnectEvent` 时通过频道 `yinwu:clientver` 把版本串（如 `26.2`）发给后端
- 后端 YinwuServux 收到后按玩家记住，握手时优先用它；若该玩家已握过手，还会按正确版本补发一次元数据

Velocity 已转换协议的跨版本网络需要**成对安装**后端与中继。没有代理的直连服只需安装后端。

### 历史验证记录（2026-09-28）

以下日志来自早期版本。中继 1.0.1 的成功消息仅在调试级别输出。

> 下面这些 `代理告知 …` / `是跨版本客户端 …` 行现在**默认不再显示**（已挪进 `debug: true` 分支），
> 保留在文档里作为当时的验证证据。日常只会在出问题时看到一条「客户端 MC 版本未能识别」。

```
# Velocity
[clientver] 玩家甲 -> van（客户端 MC 26.2）
[clientver] 玩家乙 -> van（客户端 MC 26.3）
# Van
[servux] 代理告知 玩家甲 的客户端是 MC 26.2（服务端 26.3，跨版本）
[servux] 玩家甲 是跨版本客户端（MC 26.2，服务端 26.3），已按它的版本回 servux-fabric-26.2
[servux] 代理告知 玩家乙 的客户端是 MC 26.3（与服务端一致）
```

- 26.2 客户端：容器预览 / 村民信息恢复正常，不再出现 `Mis-matched protocol version` ✓
- 26.3 客户端：回的就是 `servux-fabric-26.3`，行为与改动前一致 ✓
- 时序：中继到达（14:10:50）早于客户端握手（14:10:59）✓ —— `ServerPostConnectEvent` 早于客户端的元数据请求，无需补发即可命中

### 踩过的坑

| 现象 | 原因 | 修复 |
|---|---|---|
| 客户端 `Mis-matched protocol version! (Expected: 2 but got 2 running on: servux-fabric-26.3)` + `Unknown custom packet payload` | 客户端握手包只有 `{version:2}`，服务端不知道对方 MC 版本，回了配置里的 26.3 | 中继插件取真实版本 |
| 后端 ViaVersion 对 26.2 客户端也报 26.3 | 代理上的 ViaVersion 已把协议翻译完，后端看到的是翻译后的版本 | 改由代理侧取原始版本 |
| Velocity 报 `Can't create plugin yinwu-clientver / No injectable constructor` | 用了 `javax.inject.Inject`，Velocity 4.2 的 Guice 7 不再支持 | 改用 `com.google.inject.Inject`（本地用同一套 Guice 预检通过） |

**支持范围：1.21.11 及以上**（这是 MiniHUD 里第一个带 `ServuxEntitiesPacket` 的世代；1.20.1 的 0.27.1 根本没有这个类，无从支持）。
更早的实现有个真 bug：版本号读不到（`-1`）就**不回包**，客户端收不到元数据会一直重试（实测每秒 11 次）把日志刷爆，
而且让本来能用的客户端完全拿不到数据。现在改为照上游做法**一律回包、一律供数**，读不出握手内容时每位玩家只记一条 INFO。

---

## 2. 区域线程（Canvas / Folia）怎么处理

这是本插件最关键的设计点：

```
插件消息回调（在玩家所属区域线程上）
  ├─ 只读玩家自身状态：getWorld() / getEyeLocation()（做 8 格距离校验）
  └─ Bukkit.getRegionScheduler().execute(plugin, world, pos.x>>4, pos.z>>4, ...)
        └─ 在【方块所属区域线程】上：
             ServerLevel.getBlockEntity(pos)
             BlockEntity.saveWithFullMetadata(registryAccess())
             序列化成 masa 的 gzip NBT 格式（纯数据操作）
             └─ player.getScheduler().execute(...)  ← 回到【玩家所属区域线程】
                  player.sendPluginMessage(...)
```

即：**绝不在错误的线程上碰方块实体**，跨区域时不使用 `getBlockEntity`，全部通过 region scheduler 调度；
回包也必须回到玩家自己的调度器再发。`plugin.yml` 已声明 `folia-supported: true`。

---

## 3. 从源码构建

使用 JDK 25，在项目根目录打开 Windows 命令提示符。示例中 `%USERPROFILE%\Minecraft\Van` 是已启动过的 Canvas 服务端目录，需包含 `libraries` 和 `versions`。请将路径替换为自己的目录。

```bat
set "YINWU_SERVER_ROOT=%USERPROFILE%\Minecraft"
build-javac.bat
```

构建脚本读取 Canvas API、服务端 JAR 和依赖库，使用 `javac --release 21` 编译，生成 `yinwu-servux-1.1.3.jar`。请使用与目标服务端匹配的依赖版本。

## 4. 配置（`plugins/YinwuServux/config.yml`）

| 键 | 默认 | 说明 |
|---|---|---|
| `permission` | 空 | 留空 = 所有玩家可用（**等于允许翻别人箱子**）；建议填 `yinwu.servux.use` 并用 LuckPerms 授权 |
| `servux-version-string` | `servux-fabric-26.4.1` | 无法识别时使用的版本串，需与客户端匹配 |
| `max-distance` | `8.0` | 允许请求的方块与玩家眼睛的最大距离；`0` = 不限。用于挡住改包客户端远程翻箱 |
| `max-requests-per-second` | `80` | 每玩家每秒请求上限，防刷 |
| `allow-other-player-inventory` | `false` | 默认不提供其他玩家的背包与末影箱数据 |
| `debug` | `false` | 打印每次请求/回包 |

命令：`/yinwuservux status`（看配置与已握手玩家数）、`/yinwuservux reload`（热重载配置）

## 5. 客户端需要什么
- 安装与客户端游戏版本一致的 **MiniHUD**、malilib 及其 Fabric 依赖。
- MiniHUD 的 **Entity Data Sync / Servux 开关**必须打开（配置里的 `ENTITY_DATA_SYNC`），否则客户端根本不会发握手
- MiniHUD 的"容器预览/物品栏预览"HUD 元素要启用
- **村民信息 / 交易显示**：打开 MiniHUD 的 **Villager Info** 覆盖层。它内置了图书管理员专用的交易搜索逻辑
  （`OverlayRendererVillagerInfo`）：扫描范围内所有图书管理员，筛出"绿宝石 → 附魔书"的交易并列出附魔与价格
  （找经验修补就靠这个）。数据来自实体 NBT 里的 `Offers`，走本插件的实体分支（类型 4/6）
- 握手元数据里的 `servux-fabric-<版本>` 必须匹配实际客户端版本。跨版本部署时检查中继和改写表，否则客户端会关闭同步。

## 6. 已知限制

- **实体分支已实现**（类型 4/6）：村民信息与交易显示、箱子船 / 驴 / 展示框等实体容器都能预览
- 请求其他玩家实体时，默认清空其 `Inventory` / `EnderItems`（`allow-other-player-inventory: false`，与 Servux 默认一致）
- **实体数据通道不支持分片**：单个容器 NBT 压缩后超过约 32 KB 时（例如塞满成书的箱子）不回包，服务端日志会给出提示。
  此限制只针对 `servux:entity_data`。结构通道使用独立的分片逻辑。
- 不做"服务端给玩家发物品栏"那类额外权限控制（对应 Servux 的 `nbtAllowPlayerInventory` 等设置）

## 7. 排查

| 现象 | 检查点 |
|---|---|
| 客户端完全没反应 | MiniHUD 的 Entity Data Sync 是否打开；`debug: true` 后看服务端有没有收到握手（类型 2） |
| 握手到了但预览不显示 | 元数据里的 `servux` 版本串是否与客户端 MC 版本一致；日志里有没有"协议版本不足"警告 |
| 远处的箱子无法预览 | `max-distance` 调大 |
| 预览一段时间后失效 | 客户端可能因超限注销；看 `debug` 日志与 `max-requests-per-second` |

## 8. 村民信息牌的位置

多人游戏中，原版不会把村民的职业方块记忆同步到客户端本地实体。MiniHUD 因此通常把信息牌显示在村民头顶。若希望信息牌显示在讲台旁，Minecraft 26.2 / 26.3 客户端可自行构建 [YinwuVillagerPin](客户端mod补充/YinwuVillagerPin/README.md)。补丁从缓存的实体 NBT 读取 `job_site`，仅影响安装补丁的玩家。

## 附录：结构边界框通道 `servux:structures`（1.1.0 新增）

除容器预览外，本插件还实现了 masa Servux 的**结构同步**通道，让 MiniHUD 能在世界里画出结构边界框（村庄、试炼密室、远古城市等）。

| 项 | 值 |
|---|---|
| 通道 | `servux:structures` |
| 协议版本 | 3 |
| 包类型号 | 1 `S2C_METADATA` · 2 `S2C_STRUCTURE_DATA` · 3 `C2S_STRUCTURES_REGISTER` · 4 `C2S_STRUCTURES_UNREGISTER` |
| 刷新节奏 | 逐 tick 推进队列，中心区块未变时每 40 tick 复查。相同结构至少间隔 600 tick 才重发 |
| 视距余量 | 额外 2 个区块 |
| 每 tick 区块上限 | 160（Folia 上把首轮同步摊开，避免一次派发几百个区域任务） |
| 大包 | 走 `PacketSplitter` 分片 |

**发给客户端的 NBT**（键名由客户端 `minihud.util.StructureData` 的解析代码确定）：

```
{ Structures: [ { id: "minecraft:village_plains",   // 必须是客户端 StructureType 认得的原版结构名
                  ChunkX: int, ChunkZ: int,         // 客户端不读，按原版格式带上
                  Children: [ { BB: [I; x1,y1,z1,x2,y2,z2] }, ... ] } ] }
```

> ⚠️ **BB 的上界是闭区间**（原版 `BoundingBox` 的 NBT 约定），而 Bukkit 的 `BoundingBox` 上界是**开区间**——
> 写入时要 −1，否则客户端画出来的框会大 1 格。

**为什么读已生成数据而不是按种子算**：MC 的结构定位是 `structureSeed(世界种子低 48 位) + 每个结构集各自的 salt`，
不同结构用不同派生随机源，插件无法可靠复刻；只要区块生成完，结果就在区块数据里。

**一个踩过的坑**：结构通道收到的注册/注销包**没有分片长度前缀**，包体直接是 `[varint 类型][NBT]`。
若按"首片带 varint 总长"去读，会把类型号当总长、把 NBT 的 `0x0A`(TAG_Compound) 当包类型，
于是日志出现"结构通道收到未处理的包类型 10"。所以实现里先探测第一个 varint 是否是合法包类型：
是 → 直接当完整包；不是 → 才交给 `PacketSplitter` 累积。

---


## 来源

本项目独立实现 Servux 的协议。Servux、MiniHUD 和 malilib 源自 masa 的项目，相关协议与上游项目说明见 [英文文档](README.en.md#attribution)。

## 许可证

详见 [LICENSE](LICENSE)。
