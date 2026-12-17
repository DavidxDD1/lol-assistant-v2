# lol 助手 v2 方案

- 依据：`docs/REQUIREMENTS.md`（main `a331873a2758a06e684e0ccf7e6110cab3a4762d`），用户方案原文 `docs/V2_PLAN_FROM_USER.md`
- 基线：League Akari 1.5.1，数据库版本 15，MIT
- 编写：方案设计、文案
- 状态：按 PR #1 头提交 `e1ae811` 的复审意见修订（第 4 版），待复审。本文件只是方案和文案，不包含实现。方案审核通过前，工程协同、后端和开发、前端不开始实现。
- 修订记录见第 11 节。

需求第 3 节的隐私边界优先于本文件的任何功能描述。本文件与需求冲突时，以需求为准。本文件不改变范围。

下文源码路径相对仓库根目录，和需求文档中相对 `/workspace/league-akari-review/src` 的写法指向同一份基线。

---

## 1. 方案概要

v2 在基线上做四件事：

1. 把主导航换成五项：首页仪表盘、玩家搜索、标记玩家、历史归档、设置。
2. 新增主进程的统一数据服务，所有读取他人战绩和生涯数据的路径都经过它，隐私判断在这一层执行。
3. 数据库从 15 升级到 16，新增对局归档、每日统计和玩家隐私观察记录，并清除 v1 的选人交接快照。
4. 移除隐藏身份还原能力、跨大区搜索和自动回退数据源，不启动对局分析和基线遗留的自动化，并关闭应用自更新和外部 shard 加载。

---

## 2. 隐私边界的落地方案

### 2.1 不还原选人阶段被隐藏的身份（需求 3.1）

| 要求 | 方案 |
|---|---|
| 代码中不存在对 `magic` 的调用 | 删除 `src/main/native/magic.ts`，删除 `src/main/native/index.ts` 中的 `export { magic } from './magic'`。`src/main/shards/ongoing-game/champ-select-members.ts` 去掉对 `@main/native` 的 `magic` 导入和调用，`getVisibleChampSelectPuuid` 对 `nameVisibilityType === 'HIDDEN'` 的成员一律返回空，不产生可查询的 puuid。全仓库检索 `magic` 时，要区分原生模块名和其他同名词，例如 `magic` 作为普通字符串出现的位置；静态检查只针对原生模块的导入、调用和文件。 |
| 发布包不包含、也不加载 `magic.*.node` | 从 `resources/magic/` 删除 `magic.win32-x64.node` 和 `magic.darwin-arm64.node`。基线 `electron-builder.yml` 会打包并解出 `resources/**`，删除文件后再加一条排除规则 `!resources/magic/**`，防止以后被重新带入。构建后检查发布目录和 `app.asar.unpacked/resources` 中不存在 `magic.*.node`。 |
| `ongoing-game.deobfuscation` 不再参与判断 | 删除 `champ-select-members.ts` 及相关调用处对这个开关的读取，删除 `src/shared/shards/feature-gating/keys.ts` 中的 `ONGOING_GAME_DEOBFUSCATION_FEATURE_GATE`。即使远端配置仍下发这个键，也没有任何代码读取它。 |
| 不逆向 `magic.*.node` | 实现和测试过程中不分析这两个文件。 |
| `HIDDEN` 成员只显示匿名占位 | 显示“隐藏的玩家”和其已选或已预选英雄。不对该成员发起资料、段位、战绩、熟练度或挑战请求，也不写入新的遇到记录。验收路径见 2.6。 |
| 不生成、不持久化、不恢复选人交接快照 | 去掉 `champ-select-handoff-controller.ts`、`champ-select-handoff.ts` 中写入和读取选人交接快照的逻辑。这条快照在数据库中的实际存储键是 `ongoing-game-main/champSelectHandoffSnapshot`：基线通过 `ongoing-game-main` 命名空间下的设置服务读写，存储时会拼成 `命名空间/键`。同时去掉 `state.ts`、`computed-state.ts` 中依赖该快照恢复身份的分支。需求里的裸键名 `champSelectHandoffSnapshot` 指的就是这个存储键。 |
| 升级到 16 时清除快照 | 见第 3.4 节迁移。 |

v2 不启动对局分析（见 2.6），但上表对保留在仓库中的相关代码仍然成立：即使以后有人重新启用，也不能还原隐藏身份。

### 2.2 不查询、展示或归档他人已经隐藏的战绩（需求 3.2）

**本人判定**：`puuid` 等于当前登录账号的 `puuid`，并且属于当前大区（同一 `region` 和 `rsoPlatformId`）。本人查看自己的数据不受 3.2 限制。

**公开判定（白名单）**：对他人账号，只有当前召唤师资料读取成功，并且 `privacy` 严格等于字符串 `PUBLIC`，才算公开。以下情况一律按不公开处理：资料请求失败、`privacy` 字段缺失、取值为 `PRIVATE`、取值为其他任何值。

**受保护的数据**：对局列表、对局详情、对局时间线、近 20 场胜率、KDA、场次、每日统计、段位、英雄熟练度、挑战，以及新的“遇到过”记录。对局详情和对局时间线包括按 `gameId` 读取的接口，LCU 和 SGP 两侧都算。

**执行位置**：新增主进程 shard `player-data-service`（统一数据服务）。页面不能直接通过通用代理读取受保护数据。服务内部顺序固定为：

1. 确定目标账号和当前大区。目标不属于当前大区时直接拒绝，返回“不在当前大区”。
2. 判断是否本人。
3. 不是本人时，读取该账号当前的召唤师资料，按白名单判定公开状态，并记录这次观察（见 2.3）。
4. 只有本人或已确认公开时，才请求受保护数据。
5. 返回给页面的结果带上公开状态：`self`、`public`、`private`、`unknown`。`private` 和 `unknown` 的结果不携带任何受保护数据，也不携带上一次缓存的受保护数据。

**各入口**：

| 入口 | 规则 |
|---|---|
| 搜索 | 候选账号资料本身可以读取，用于显示名称、编号、头像和状态。段位只对 `self` 和 `public` 读取。`private` 显示“生涯隐藏”，`unknown` 显示“未知”。 |
| 玩家详情 | 进入时先判定公开状态。`private` 或 `unknown` 时显示隐藏状态页，不请求战绩，不显示缓存，不归档。 |
| 从搜索历史打开详情 | 不使用历史里保存的旧 `privacy`，重新走上面的判定。 |
| 从标记页打开详情 | 同上，重新判定。 |
| 归档 | 只有本次刷新判定为 `self` 或 `public` 时才写入。 |
| SGP 手动备用源 | 使用同一套判定。SGP 返回的召唤师资料同样按白名单判断 `privacy`。不能因为 LCU 判定失败就改用 SGP 的旧结果。 |
| 对局详情中的同局参与者 | 见 2.4。 |

**旁路封堵（发布版）**：

发布版中，渲染进程能直接转发请求的入口有五个，全部改用允许清单：只有列入清单的请求才转发，其余一律拒绝。

| 入口 | 位置 |
|---|---|
| `league-client` 协议域 | `src/main/shards/league-client/index.ts` 的 `_registerProtocol` |
| `sgp` 协议域 | `src/main/shards/sgp/protocol-controller.ts` |
| `riot-client` 协议域 | `src/main/shards/riot-client/protocol-controller.ts` |
| `league-client` 的 IPC `http-request` | `src/main/shards/league-client/ipc-handlers.ts`，调用 `requestForRenderer` |
| `riot-client` 的 IPC `http-request` | `src/main/shards/riot-client/ipc-handlers.ts` |

允许清单规则：

- 清单按“方法 + 路径”列出 v2 页面确实需要、且不属于受保护数据的请求，例如静态资源、当前登录账号自身的状态、游戏资源数据。
- 受保护数据不进入清单，包括按 puuid、召唤师 ID 或 `gameId` 读取的对局列表、对局详情、对局时间线、段位、英雄熟练度和挑战，LCU 和 SGP 两侧都算。页面需要这些数据时只能调用统一数据服务。
- 召唤师资料（含 `privacy`）也不通过这些入口提供给页面，由统一数据服务读取并判定后再返回。
- Riot Client 的账号别名查询由主进程的统一数据服务发起，不放进渲染进程可用的清单。
- 清单之外的请求返回拒绝状态，并记录日志，不转发。
- 开发构建可以使用较宽的清单，发布版必须使用上面的允许清单。判断是否发布版以打包结果为准，不能只靠渲染进程传来的开关。

调试事件订阅和全量事件转发：

- `src/renderer/src-main-window/components/settings-modal/lcu-endpoints.ts` 只是调试事件订阅的自动补全列表，本身不是请求工具。
- 发布版关闭调试事件订阅，以及把全部 LCU 原生事件转发给渲染进程或写入日志的开关：`renderer-debug` 的 `sendAllNativeLcuEvents` 和 `logAllLcuEvents`。
- 做法：发布版不注册 `setSendAllNativeLcuEvents` 和 `setLogAllLcuEvents` 这两个 IPC，或者注册后直接拒绝并保持为关闭；`LcuEventDebuggerController` 在发布版不转发、不记录全量事件。设置弹窗中的调试页在发布版不显示。
- v1 或开发环境保存过的调试开关，在发布版中不生效。

LCU 事件订阅：

- 发布版保留 `league-client` 的 IPC `subscribeLcuEndpoint`（`src/main/shards/league-client/ipc-handlers.ts`），因为 v2 页面仍需要订阅普通的 LCU 状态事件。
- 订阅的 URI 按允许清单限制：只有清单内的 URI 才建立订阅，清单之外的 URI 拒绝订阅并记录日志。
- 受保护数据的路径不进入订阅清单，包括按 puuid、召唤师 ID 或 `gameId` 返回对局列表、对局详情、对局时间线、段位、英雄熟练度和挑战的事件路径。
- 比较方式：请求的 URI 与清单中的模式字符串按完全相等比较，不做前缀匹配，也不把清单项当作通配模式展开。
- 请求的 URI 含 `**` 时一律拒绝并记录日志，除非这个完全相同的字符串本身就在清单里。这样不能用 `**` 订阅到清单之外、包括受保护数据的事件。
- `unsubscribeLcuEndpoint` 只取消已有订阅，保持不变。

遇到记录写入旁路：

- 基线 `saved-player` 暴露了 IPC `saveEncounteredGame`（`src/main/shards/saved-player/ipc-handlers.ts`），渲染进程可以直接写入遇到记录，不经过隐私判断。
- 发布版移除这个 IPC，或者让它直接拒绝。v2 不通过它写入新的遇到记录。

外部 shard：

- 基线 `src/main/bootstrap/index.ts` 会加载 `<exe 所在目录>/shards/*.js` 并通过 `manager.useExternal` 注册。外部 shard 可以绕过上面的封堵。
- 发布版不扫描、不加载这个目录下的任何文件。

实现时如果发现某个页面仍依赖这些入口直接读取受保护数据，应改为调用统一数据服务，不能为此把该请求加入允许清单。

**不得用来补数据的来源**：SGP、本地缓存、搜索历史中的旧 `privacy`、归档历史、v1 的遇到记录。任何一处都不能在当前判定不是公开时，向界面提供受保护数据。

### 2.3 隐私状态的复查时机（需求复核留给方案的观察）

新增玩家隐私观察记录，按玩家身份（`selfPuuid`、`puuid`、`region`、`rsoPlatformId`）保存最近一次成功观察得到的公开状态和观察时间。

“成功观察”指资料请求本身成功返回：

- 返回的 `privacy` 为 `PUBLIC`：记录为公开。
- 返回成功，但 `privacy` 缺失、为 `PRIVATE` 或为其他未知取值：这也算一次成功观察，记录为非公开，覆盖上一次的 `PUBLIC`。
- 请求本身失败（网络错误、超时、非成功状态、没有返回资料）：不算成功观察，不覆盖上一次记录。

本次详情判定和观察记录是两件事：

- 请求本身失败时，本次详情判定为 `unknown`，详情页显示“隐私状态未知”，不显示战绩和旧缓存。历史页仍按上一次成功观察的记录过滤。
- 请求成功但 `privacy` 缺失或取值未知时，本次详情判定同样为 `unknown`，详情页显示“隐私状态未知”；同时观察记录被覆盖为非公开，历史页不再显示该账号的归档。

- 历史归档页和每日统计在查询时，按这条记录过滤：他人账号最近一次观察不是 `PUBLIC` 时，其归档记录不显示，也不计入每日统计。从未观察过的他人账号同样不显示。
- 打开历史页本身不发起网络请求，所以“后来变为 PRIVATE”以最近一次成功观察到的状态为准。搜索、详情刷新、归档前的判定都会更新这条记录。
- 详情刷新发现 `PRIVATE` 或 `unknown` 时，不展示上一次缓存的战绩。
- 这条记录只保存公开状态，不保存战绩。玩家重新变为 `PUBLIC` 并被再次成功观察到后，原有归档重新显示。

### 2.4 对局详情和同局参与者

- 需求 3.2 禁止的“对局详情”，按“以该账号为目标发起的请求”理解。目标账号是 `private` 或 `unknown` 的他人时，不请求它的任何一局详情。
- 打开本人或已确认公开的他人的某一局时，这一局的数据里包含同局参与者。展示规则：
  - 同局参与者只显示这一局内的当局数据（英雄、位置、击杀、死亡、助攻、胜负）和这一局数据中已有的名字。
  - 不因为展示同局参与者，再去请求他们的资料、段位、熟练度或生涯数据。
  - 不为同局其他参与者建立归档或每日统计，也不写入新的遇到记录。
  - 点击同局参与者打开其详情时，按打开他人详情处理，重新判定公开状态。
- 归档只保存被打开玩家本人在该局中的数据。

### 2.5 v1 遗留的遇到记录

需求只禁止“新的”遇到记录，并要求保留 `EncounteredGames`。v1 已有的遇到记录是本人参与过的对局产生的，数据保留在库中，不迁移进新的历史归档，也不在历史归档页显示。v2 不再为 `PRIVATE` 的他人账号或选人阶段的 `HIDDEN` 成员写入新的遇到记录。

### 2.6 基线中不在新导航里的功能（需求 3.3）

项目总管已决定：v2 不启动 `OngoingGameMain`，以及依赖它的模块。

| 模块 | 处理 |
|---|---|
| 对局分析 `OngoingGameMain`（含选人阶段） | v2 不在 `src/main/bootstrap/index.ts` 中注册和启动。因此不会在后台给同局玩家加载资料和战绩，不会在没有隐私判断的情况下写 `EncounteredGames` 和 `SavedPlayers` 的遇到标记，也不会在选人阶段自动往聊天室发送标记提醒。 |
| 依赖 `OngoingGameMain` 的模块 | 一并停止：游戏内发送 `InGameSendMain` 依赖 `OngoingGameMain`，v2 不启动它。实现时检查还有哪些 shard 在构造函数中注入 `OngoingGameMain`，这些模块也不能因为依赖缺失而在启动时报错。 |
| 自动化（自动接受、自动选禁、自动点赞、自动符文配置等） | 不在后台运行。v2 不启动 `AutoGameflowMain`、`AutoSelectMain`、`AutoChampionConfigMain`、`AutoMiscMain`。v1 已保存的相关设置在 v2 中不生效，也不改写这些设置。 |
| 工具箱 | 主导航不提供入口。其中的标记玩家能力移到“标记玩家”页。 |
| 辅助窗口、OP.GG 窗口、CD 计时窗口、对局分析悬浮窗 | 不创建，不提供入口，不从托盘、快捷键或启动流程打开。辅助窗口按项目总管的决定处理：基线辅助窗口默认启用（`src/main/shards/window-manager/aux-window/state.ts` 中 `enabled` 默认为 `true`），启动后就会创建，它的渲染进程（`src/renderer/src-aux-window/shards/index.ts`）加载了 `AutoGameflowRenderer` 和 `AutoSelectRenderer`，而且它本身是自动接受、自动选禁的操作入口。v2 不创建辅助窗口。托盘去掉辅助窗口的菜单项，设置弹窗（`MultiWindowSettings.vue`）去掉辅助窗口的开关。v1 保存的辅助窗口启用状态在 v2 中不生效，也不改写这个设置。 |

渲染进程的对应模块：主进程不启动对局分析、游戏内发送、自动化和自更新后，`src/renderer/src-main-window/shards/index.ts` 中注册的对应渲染进程 shard（`OngoingGameRenderer`、`InGameSendRenderer`、`AutoGameflowRenderer`、`AutoSelectRenderer`、`AutoChampConfigRenderer`、`AutoMiscRenderer`、`SelfUpdateRenderer`）要么一并不加载，要么能容忍主进程对应 shard 缺失。不能因为读取不到主进程状态而让主窗口初始化失败。

托盘菜单（`src/main/shards/tray/`）去掉打开这些窗口的项，包括辅助窗口的菜单项。旧路由保留但不挂到导航；直接访问旧路由时跳转到首页。

**“隐藏的玩家”占位的验收路径**：v2 不启动对局分析，选人阶段界面不在 v2 中运行，所以需求 3.1 的匿名占位没有仍在运行的界面路径。验收放在代码和测试层面：

- 单元测试直接调用选人成员收集逻辑（`champ-select-members.ts`）：`HIDDEN` 成员必须以不带 puuid 的占位保留在结果中，不能因为 puuid 为空而被 `collectVisibleChampSelectMembers` 丢掉；占位不携带可用于查询的身份。
- 单元测试确认对占位成员不发起资料、段位或战绩请求。
- 静态检查确认没有 `magic` 的导入和调用，发布包中没有 `magic.*.node`。
- 如果实现后发现仍有可达路径会收集选人成员，这条路径同样必须保留上述占位，并纳入测试。

---

## 3. 数据层

### 3.1 新增表

表名是方案建议，实现时可以按基线命名习惯调整，但字段和约束不变。

**对局归档 `MatchArchive`**

| 字段 | 说明 |
|---|---|
| `selfPuuid`、`puuid`、`region`、`rsoPlatformId` | 玩家身份。`puuid` 是被归档玩家，`selfPuuid` 是当前登录账号。 |
| `gameId` | 对局 ID |
| `gameCreation` | 对局开始时间，毫秒时间戳 |
| `gameDuration` | 对局时长，秒 |
| `queueId` | 队列 |
| `result` | `win`、`loss`、`remake`、`abort`，沿用基线 `computeWinResult` 的分类 |
| `championId`、`position` | 被归档玩家在该局的英雄和位置 |
| `kills`、`deaths`、`assists` | 被归档玩家在该局的数据 |
| `source` | `lcu` 或 `sgp`，记录写入时使用的数据源 |
| `archivedAt` | 写入时间 |

唯一约束：`(selfPuuid, puuid, region, rsoPlatformId, gameId)`。写入使用插入或忽略、或按唯一键更新的方式，重复刷新不产生重复记录。

归档行只包含被归档玩家本人的数据，不保存同局其他参与者。

**每日统计 `MatchDailyStats`**

按玩家身份和日期（北京时间自然日）保存：`games`、`wins`、`losses`、`kills`、`deaths`、`assists`。胜率和 KDA 在查询时按第 4 节口径计算，避免存一份会过期的派生值；如果实现选择落库保存，删除后必须同步重算。

每日统计由归档记录汇总得到。删除历史后，按剩余归档重新计算受影响日期的统计。

**玩家隐私观察 `PlayerPrivacyObservation`**

按玩家身份保存归一化后的公开状态和 `observedAt`。归一化规则见 2.3：资料请求成功且 `privacy` 严格等于 `PUBLIC` 时保存为公开；资料请求成功但 `privacy` 缺失、为 `PRIVATE` 或为其他未知取值时保存为非公开；资料请求本身失败时不写入、不覆盖。这里保存的不是资料里的原始 `privacy` 字符串。

### 3.2 保留的表

`SavedPlayers`、`EncounteredGames`、`Settings`、`Metadata` 保留。历史清理不删除、不改写 `SavedPlayers`，也不删除 `EncounteredGames`。

### 3.3 身份隔离

沿用 `selfPuuid`、`puuid`、`region`、`rsoPlatformId` 组合。腾讯服的 `rsoPlatformId` 区分大区。所有查询都带当前登录账号和当前大区条件。

### 3.4 迁移 15 → 16

新增 `src/main/shards/storage/upgrades/version-16.ts`，把 `LEAGUE_AKARI_DB_CURRENT_VERSION` 改为 16，并在 `src/main/shards/storage/database-lifecycle.ts` 的 `_upgrades` 中注册 `16: v16...`。迁移在一个事务中：

1. 创建 3.1 的新表和索引。
2. 删除 `Settings` 表中键为 `ongoing-game-main/champSelectHandoffSnapshot` 的行。这是基线实际写入的带命名空间的存储键，不能只按裸键名 `champSelectHandoffSnapshot` 删除。
3. 不把 `EncounteredGames` 或任何 v1 旧记录写入新归档。
4. 不改动 `SavedPlayers`。
5. 写入 v2 数据源设置 `player-data-service-main/lolDataSource`，值为 `lcu`，并写入“v2 已初始化数据源”标记 `player-data-service-main/lolDataSourceInitialized`，值为 `true`。两个键都按 `命名空间/键` 的格式写入 `Settings` 表。键名是方案建议，实现时可以调整命名空间和键名，但必须使用这种格式，并且不写入、不改写 `app-common-main/preferredLolSource`。见 5.2。
6. 写入版本 16。

从 v1 数据库升级后，标记数据仍可读取、修改、导入和导出。

**迁移失败时不重建数据库**：基线在升级失败时会把原库改名为备份，然后新建空库并从头迁移（`database-lifecycle.ts` 中 `_rebuildOnUpgradeFailedAttempted` 分支），这样标记数据会读不到。v2 中，升级到 16 失败时：

- 事务回滚，原数据库文件保持原样，不改名、不备份后重建、不新建空库。
- 不继续启动依赖数据库的功能，向用户显示数据库升级失败的错误提示（文案见 `docs/COPY_V2.md`），日志记录失败原因。
- 下次启动时原库仍是升级前的版本，可以再次尝试升级。

设置导入不能把快照写回：基线的设置导入（`src/main/shards/setting-factory/settings-json-file-service.ts` 的 `readSettingsFromJsonFile`）会接受 v1 导出的设置文件，并把文件中的设置项直接写入 `Settings` 表，因此可能把 `ongoing-game-main/champSelectHandoffSnapshot` 重新写回数据库。v2 导入设置时丢弃这一项，不写入数据库，其余设置项照常导入。导入文件中的 `app-common-main/preferredLolSource` 即使被写入，v2 也不读取它来决定数据源（见 5.2）。

测试：按基线真实的写入方式构造 v1 数据库，即通过 `ongoing-game-main` 命名空间的设置服务写入快照，使 `Settings` 表中存在键 `ongoing-game-main/champSelectHandoffSnapshot`，升级到 16 后断言这个键不存在。另构造一个包含该键的 v1 设置文件，导入后断言 `Settings` 表中没有这个键。迁移失败测试：构造一个会让 16 迁移失败的 v1 数据库，升级失败后原库文件仍在原路径，`SavedPlayers` 数据仍在。

---

## 4. 统计口径（需求复核 L7 留给方案）

以下口径已经审核接受。它们不增加功能。

- **日期边界**：每日统计按北京时间（UTC+8）的自然日划分，以对局开始时间 `gameCreation` 为准。历史归档页的日期范围筛选和按日期范围删除，也按北京时间的自然日计算起止。
- **KDA**：`(击杀 + 助攻) / 死亡`。死亡为 0 时按 1 计算，也就是显示 `击杀 + 助攻` 的值。汇总时先合计击杀、死亡、助攻，再计算。
- **重开和中止**：`remake` 和 `abort` 写入归档，并在最近对局时间线中显示，但不计入场次、胜场、失败场次、胜率和 KDA。
- **自定义局和人机局**：计入归档和统计，时间线上标明队列。
- **近 20 场**：跳过 `remake` 和 `abort` 后，需要的原始对局可能多于 20 场。取数上限为最近 100 场原始对局：按开始时间倒序读取，最多读取 100 场，跳过其中的 `remake` 和 `abort`，取前 20 场计入统计的对局。读满 100 场仍不足 20 场计入统计的对局，或者数据源返回的对局不足 100 场时，按实际取得的场次计算，并显示实际场次。归档写入使用同一批取到的对局，包括其中的重开和中止。
- **胜率**：`胜场 / (胜场 + 失败场次)`，没有计入统计的对局时显示“暂无”。

---

## 5. 数据服务和接口

统一数据服务向页面提供以下能力，均通过 IPC 暴露，渲染进程不直接访问 LCU 或 SGP 的受保护数据：

| 能力 | 说明 |
|---|---|
| 当前玩家仪表盘数据 | 本人身份、当前段位、近 20 场胜率、KDA、场次、最近对局时间线。本人不受 3.2 限制。 |
| 模糊玩家搜索 | 见 5.1 |
| 玩家详情刷新 | 判定公开状态后读取战绩并归档，返回公开状态 |
| 历史对局查询 | 按玩家、日期范围查询归档，按 2.3 过滤 |
| 每日统计查询 | 按玩家、日期范围查询，按 2.3 过滤 |
| 历史删除 | 按玩家、日期范围、全部删除，同步更新每日统计 |
| 标记玩家查询和维护 | 沿用现有 `saved-player` 能力，包括导入、导出 |

### 5.1 搜索流程

1. 主进程读取当前腾讯大区（`rsoPlatformId`）。读不到当前大区时不搜索，显示客户端未连接。
2. 解析输入。含 `#` 时拆成名字和编号；不含 `#` 时只有名字。
3. 通过 Riot Client 账号别名查询取得候选（基线 `search-area.ts` 的 `handleSearchByFuzzy`，`GET /player-account/aliases/v1/lookup`）。只有名字时不传编号。
4. 用 LCU 查询候选账号的召唤师资料。默认数据源为 LCU。当前手动选择了 SGP 时，按 SGP 查询候选资料，但仍只查当前大区。
5. 丢弃不属于当前大区的候选，按 `puuid` 去重。
6. 合并段位：只对本人和已确认公开的账号读取段位。读取失败显示“未知”。
7. 点击结果打开玩家详情。

删除基线精确搜索中的跨大区查询：`search-area.ts` 中 `handleSearchByExact` 在腾讯服、偏好 SGP、本区查不到时遍历 `FIXED_TENCENT_SGP_SERVERS` 的逻辑整段删除。

搜索历史：基线搜索历史在腾讯服会显示所有腾讯大区的记录（`search-history.ts` 的 `filteredSearchHistory`）。v2 只显示当前大区的搜索历史。

同名不同编号的账号都列出，用编号、段位和头像区分。搜索结果不提供标记操作。

### 5.2 数据源

- v2 使用自己的数据源设置，默认 `lcu`。基线 `app-common` 的 `preferredLolSource` 默认是 `sgp`，v2 不读取它来决定数据源。
- v2 首次运行使用 LCU，不继承 v1 已保存的 `sgp`。做法：迁移到 16 时写入 v2 数据源设置 `player-data-service-main/lolDataSource`（值为 `lcu`）和“v2 已初始化数据源”标记 `player-data-service-main/lolDataSourceInitialized`（值为 `true`），两个键按 `命名空间/键` 的格式写入，迁移步骤见 3.4。全新安装时同样初始化为 `lcu`。
- 用户之后在 v2 里手动切换的选择保存到 v2 数据源设置，重启后保留。之后的启动不再重置为 LCU。
- LCU 不可用时显示状态，并提供“切换到 SGP”的手动入口。
- SGP 不可用时显示明确错误，并提供“切换到 LCU”的手动入口。
- 不自动切换，也不自动回退。需要去掉的基线行为：
  - `src/renderer/src-main-window/views/player-tabs/components/player-tab/data/source-selection.ts` 中偏好 SGP 但 SGP 不可用时回退 LCU 的 `sgp-api-unavailable` 分支。
  - `src/main/shards/ongoing-game/state.ts` 中 `apiShouldUse` 静默选择 LCU 的逻辑。
- 切换数据源不改变隐私判断。

### 5.3 归档

- 进入玩家详情时自动刷新一次；页面提供手动刷新按钮。
- 首页读取本人数据时，同时归档本人的对局。
- 只归档已打开的玩家和本人，且只在本次判定为 `self` 或 `public` 时写入。
- 归档失败不阻断战绩展示，记录日志并显示非阻断提示。
- 写入幂等，依据 3.1 的唯一约束。

---

## 6. 界面和导航

主导航（`src/renderer/src-main-window/components/sidebar/Sidebar.vue`）改为五项，默认进入首页：

| 导航 | 路由建议 |
|---|---|
| 首页仪表盘 | `/dashboard` |
| 玩家搜索 | `/search` |
| 标记玩家 | `/saved-players` |
| 历史归档 | `/history` |
| 设置 | 打开现有设置弹窗 |

设置不是独立页面，点击后打开现有设置弹窗，并加入数据源、归档和清理相关选项。

### 6.1 首页仪表盘

单列布局，自上而下：

1. 玩家身份和当前段位
2. 近 20 场胜率、KDA、场次
3. 最近对局时间线
4. 次要信息折叠显示

### 6.2 玩家搜索

- 搜索框提示支持不带编号的名字。
- 标明当前搜索范围为当前大区。
- 结果列表显示名称、编号、头像、段位和状态。
- 点击结果打开详情。

### 6.3 玩家详情

- 公开或本人：显示战绩，进入时自动刷新一次，提供手动刷新。
- 生涯隐藏：显示“生涯隐藏”，不显示战绩和旧缓存。
- 状态未知：显示“隐私状态未知”，不显示战绩和旧缓存。

### 6.4 标记玩家

- 延续现有本地标记：查看、修改、删除、打开详情。
- 保留导入、导出和重启回读。
- 打开详情时重新判定公开状态。

### 6.5 历史归档

- 按玩家筛选、按日期范围筛选。
- 显示每日场次、胜率和 KDA。
- 删除指定玩家历史、日期范围历史、全部历史。删除前二次确认。
- 他人账号最近一次成功观察为非公开（已关闭生涯展示，或最近一次读取成功但没有返回公开状态），以及从未被成功观察过的他人账号，其记录不显示，也不计入统计。资料请求本身失败不影响历史页，历史页仍按最近一次成功观察显示。
- 日期筛选和按日期删除按北京时间的自然日计算。

界面文案见 `docs/COPY_V2.md`。

---

## 7. 分工建议

方案审核通过后再开始。以下只是建议，最终分配由项目总管决定。

- 工程协同、后端：迁移 16、新表、统一数据服务和隐私判定、发布版允许清单与调试事件转发、遇到记录写入旁路、外部 shard 的封堵、移除 `magic` 和快照、停用遗留自动化、搜索的大区限制、数据源不回退、归档和清理。
- 开发、前端：五项导航、首页、搜索页、详情页的隐藏状态、标记页、历史页、设置中的数据源选项、界面文案接入。

---

## 8. 测试和验收对应

在需求 7.1 的基础上，方案补充以下检查点：

- 发布版中，通过 `league-client`、`sgp`、`riot-client` 协议域，以及 `league-client` 和 `riot-client` 的 IPC `http-request`，请求允许清单之外的内容时被拒绝；按 `gameId` 读取对局详情和时间线的请求被拒绝。
- 发布版不能打开调试事件全量转发和全量记录；v1 保存过的调试开关不生效。
- 发布版中 `saved-player` 的 `saveEncounteredGame` 不能被渲染进程调用写入。
- 发布版在 `<exe 所在目录>/shards/` 放入 js 文件时不加载。
- v2 不启动 `OngoingGameMain` 及依赖它的模块；选人成员收集逻辑保留 `HIDDEN` 成员为不带 puuid 的占位。
- v1 保存了 `autoCheckUpdates` 和 `autoDownloadUpdates` 为开启时，v2 不检查、不下载更新。
- 发布版能正常启动主窗口，不出现 `Shard not registered`；侧边栏更新状态项、更新入口和更新弹窗都不存在或不可触发，任何保留的入口都不能触发检查或下载更新。
- 升级到 16 的测试按基线真实写入方式构造 v1 数据库，升级后 `Settings` 表中不存在 `ongoing-game-main/champSelectHandoffSnapshot`。
- 导入包含 `ongoing-game-main/champSelectHandoffSnapshot` 的 v1 设置文件后，`Settings` 表中没有这个键。
- 发布版中 `subscribeLcuEndpoint` 订阅允许清单之外的 URI、以及受保护数据路径的 URI 时被拒绝。只与清单项前缀相同、但并不完全相等的 URI 被拒绝；含 `**` 且不完全等于某个清单项的 URI 被拒绝。
- 主进程不启动 2.6 和第 9 节列出的全部 shard 时，包括 `OngoingGameMain`、`InGameSendMain`、自动化相关 shard 和 `SelfUpdateMain`，主窗口初始化成功。
- v1 启用了辅助窗口时，v2 启动后不创建辅助窗口，托盘和设置弹窗中也没有辅助窗口的入口。
- v1 保存了 `preferredLolSource` 为 `sgp` 时，v2 首次运行仍使用 LCU；v2 中手动切换后重启仍保留。
- 升级到 16 失败时原库保留，标记数据仍在。
- 资料请求成功但 `privacy` 缺失或未知时，观察记录覆盖为非公开；资料请求失败时不覆盖，详情页显示“隐私状态未知”。
- 近 20 场在前 20 场原始对局中含重开或中止时，会继续向后取，最多读取 100 场。
- 搜索历史只显示当前大区记录；从搜索历史打开详情会重新读取隐私状态。
- 已归档他人账号最近一次观察不是 `PUBLIC` 或从未观察过时，历史页不显示其记录，每日统计排除。
- 打开公开玩家或本人的某一局时，不为同局其他参与者发起生涯请求，也不为其建立归档。
- 统计口径按第 4 节：北京时间日期边界、0 死亡 KDA、重开和中止不计入。
- 旧路由、托盘和快捷键不能打开不在新导航里的功能，遗留自动化在 v1 设置为开启时也不执行。

腾讯国服验收时顺带确认：公开账号的 `privacy` 确实返回 `PUBLIC`。如果返回其他值，如实记录并交回需求讨论，不放宽白名单判断。做不到现场验收时，记录未验收项，不把自动测试当成国服现场通过。

---

## 9. 发布

- 版本号 `2.0.0`。
- 继续提供 Windows x64 便携版，同时输出源码压缩包和 SHA256 校验文件。
- 应用自更新保持关闭。基线 `autoCheckUpdates` 和 `autoDownloadUpdates` 默认都是 `true`，更新源是上游 Akari。v2 采用项目总管确定的做法 A：不在启动流程中启动 `SelfUpdateMain`，因此不会检查或下载更新。基线 `WindowManagerMain` 在构造函数中注入 `SelfUpdateMain`，主窗口还会订阅它的更新进度（`src/main/shards/window-manager/main-window/window.ts`），直接不注册 `SelfUpdateMain` 会在启动时报 `Shard not registered`。所以同时去掉 `WindowManagerMain` 对 `SelfUpdateMain` 的依赖和这处进度订阅。渲染进程里的更新入口、侧边栏更新状态项和更新弹窗去掉或隐藏。v2 不读取 `autoCheckUpdates` 和 `autoDownloadUpdates`，v1 保存的开启值不起作用。对应的渲染进程 shard 按 2.6 处理，不能让主窗口初始化失败。测试见第 8 节。
- README 发布时更新：基线 README 写“not including Tencent”，v2 改为支持当前腾讯大区；按 MIT 许可保留原作者版权声明 `Copyright (c) 2026 Hanxven`。建议文案见 `docs/COPY_V2.md`。
- 发布说明写明标记文件版本和回退限制，文案见 `docs/COPY_V2.md`。

---

## 10. 已确认的方案口径

以下口径已经审核接受，并按审核意见补充：

1. 历史页按最近一次成功观察到的隐私状态过滤。资料读取成功但 `privacy` 缺失或取值未知，也算成功观察，按非公开覆盖上一次的 `PUBLIC`；只有请求本身失败才不覆盖。请求失败时详情页显示“隐私状态未知”，历史页仍按上次成功观察显示（2.3）。
2. 发布版的通用代理和 IPC 请求入口改用允许清单，调试事件转发、遇到记录写入旁路和外部 shard 一并封堵（2.2）。
3. 统计口径：近 20 场最多读取 100 场原始对局；历史页日期筛选和按日期删除按北京时间；自定义局和人机局计入统计（第 4 节）。
4. 同局参与者只显示当局数据，不追加生涯请求（2.4）。

---

## 11. 修订记录

### 第 2 版（针对头提交 `3ac6c320` 的审核）

| 审核项 | 修改 |
|---|---|
| 口径 1 | 2.3 补写成功观察的定义、缺失或未知 `privacy` 覆盖上一次 `PUBLIC`、请求失败不覆盖，以及详情页和历史页的区别 |
| M1、口径 2 | 2.2 旁路清单补上 `riot-client` 协议域和两个 IPC `http-request`；说明 `lcu-endpoints.ts` 不是请求工具，改为写明发布版关闭调试事件订阅和全量事件转发；受保护数据包含按 `gameId` 的对局详情和时间线；发布版改用允许清单 |
| M2 | 2.6 改为 v2 不启动 `OngoingGameMain` 及依赖它的模块；写明“隐藏的玩家”占位在单元测试和静态检查中验收，`HIDDEN` 成员保留为不带 puuid 的占位 |
| M3 | 第 9 节写明不启动 `SelfUpdateMain`、强制关闭并忽略 v1 保存的开启设置，第 8 节补测试 |
| M4 | 5.2 写明 v2 首次运行使用 LCU，不继承 v1 保存的 `sgp`，v2 中手动切换的选择可以保存 |
| M5 | 文案文件修改历史归档隐藏记录说明；发布说明不写成同局参与者的当局数据也不显示 |
| M6 | 3.4 写明升级到 16 失败时不自动重建，保留原库并提示错误，并把 16 注册进 `_upgrades` |
| 补充 | 2.2 写明发布版不加载 `<exe 所在目录>/shards/*.js`，封堵 `saved-player` 的 `saveEncounteredGame` 写入旁路；3.1 确认每日统计的 KDA 和胜率在查询时计算，删除后结果同步更新 |

### 第 3 版（针对头提交 `c4c4b9d` 的复审）

| 复审项 | 修改 |
|---|---|
| N1 | 第 9 节改为做法 A：不启动 `SelfUpdateMain`，去掉 `WindowManagerMain` 对它的依赖和进度订阅，去掉或隐藏渲染进程的更新入口、状态项和弹窗；“强制关闭这两个设置”改为“不读取这两个设置”。第 8 节补测试：发布版能启动，这些入口不能触发检查或下载 |
| N2 | 3.4 第 2 步改为删除 `ongoing-game-main/champSelectHandoffSnapshot`；2.1 说明实际存储键；测试按基线真实写入方式构造 v1 数据库并断言该键不存在；5.2 和 3.4 的 v2 数据源设置按 `命名空间/键` 格式写 |
| N3 | 3.4 写明设置导入时丢弃 `ongoing-game-main/champSelectHandoffSnapshot`，并补导入测试 |
| N4 | 文案文件按复审给出的措辞修改历史归档隐藏记录说明和发布说明第 2 条，区分“最近一次读取成功但没有返回公开状态”和请求失败 |
| 补充 | 2.2 写明发布版保留 `subscribeLcuEndpoint`，订阅 URI 按允许清单限制；2.6 写明对应渲染进程 shard 不加载或能容忍主进程缺失；3.1 观察记录改为保存归一化后的公开或非公开状态；3.4 迁移步骤补上写入 v2 数据源设置 |

### 第 4 版（针对头提交 `e1ae811` 的复审）

| 复审项 | 修改 |
|---|---|
| N5 | 2.6 的渲染进程 shard 清单补上 `InGameSendRenderer`；第 8 节对应测试改为：主进程不启动 2.6 和第 9 节列出的全部 shard 时，主窗口初始化成功 |
| N6 | 2.6 的窗口那一行加入辅助窗口：不创建，不提供入口，不从托盘、快捷键或启动流程打开；托盘去掉辅助窗口菜单项，设置弹窗去掉辅助窗口开关，v1 保存的启用状态不生效。第 8 节补测试：v1 启用了辅助窗口时，v2 启动后不创建它 |
| 补充 | 2.2 写明订阅清单按模式字符串完全相等比较，不做前缀匹配；请求的 URI 含 `**` 时一律拒绝，除非这个模式本身就在清单里。第 8 节补对应测试 |
