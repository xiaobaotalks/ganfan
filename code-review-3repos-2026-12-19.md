# 三仓库代码梳理与改进清单

> 审阅日期：2026-12-19　范围：`ganfan` / `mi-cc` / `openai-compatible-mcp` 当前工作副本
> 方法：逐文件通读 + 交叉引用检索（调用方/被调用方/配置读取点），未运行构建与测试（见"验证说明"）
> 本文只做分析与排序，未改动任何代码。
>
> 工作量标尺：**S** < 半天　**M** 0.5–2 天　**L** 2 天以上（含真机/多文件联动）

---

## 0. 验证说明与未确认项

| 项 | 情况 |
| --- | --- |
| mi-cc `tsc --noEmit` / `npm test` | 工作副本无 `node_modules`，未执行。文中类型问题已按代码推断，未标"编译失败"结论 |
| openai-compatible-mcp `pytest` | 未执行（无环境）。测试覆盖范围按文件内容判断 |
| ganfan `./gradlew assembleDebug` | 未执行（缺 `libMNN.so` 与 Qwen3-VL-2B 模型，约 1.5GB） |
| MCP stdio 分帧是否真的连不上真实客户端 | **待实测**。见 O-01，只有代码与规范比对，没有真机证据 |

---

## 1. 结论摘要

| 仓库 | 规模 | 最痛的三个问题 |
| --- | --- | --- |
| ganfan | Kotlin 约 3000 行 + JNI 177 行 | ①品牌匹配用双向子串，误判直接输出错品牌价格（G-01）②"联网模式"开关与手填高德 Key 都是装饰品/死代码（G-02、G-03）③JNI 单例无锁 + Activity 销毁即释放，返回键即可与推理并发（G-08） |
| mi-cc | TS 约 5400 行 | ①`history.json` 实际不落盘，四层记忆的 L4 断链（M-01）②`/compact` 数学上永不触发（M-02）③shell 白名单可被 `env`/`-exec`/`$()` 绕过（M-06） |
| openai-compatible-mcp | Python 约 4900 行 | ①`--install-config` 整份覆盖 `~/.claude/settings.json` 并把全客户端改接 DeepSeek（O-02）②向导两份副本已分叉 317 行，用户跑的那份没被测（O-04）③import 时自动 `pip install`（O-03） |

三者的共性问题：**"对外宣称的能力"与"代码实际行为"之间存在可见落差**（假数据、硬编码匹配度、失效开关、版本号多处不一致）。这类问题成本最低、对演示伤害最大，应放在第一批清理。

---

## 2. ganfan（Android 端侧 VLM「干饭省省」）

### 2.1 改进清单

| ID | 模块 / 文件 | 问题 | 改进建议 | 优先级 | 工作量 |
| --- | --- | --- | --- | --- | --- |
| G-01 | `MockDeals.kt:219-241` `findBrand` | 品牌匹配是双向子串：`kwl in lower \|\| lower in kwl`。后果：招牌"咖啡"命中瑞幸（`extraKeywords("瑞幸")` 含"咖啡"）；"k"命中 KFC；`coco` 被映射成"一点点"。核心比价结果会挂到错误品牌 | 改为"精确品牌名 > 别名 > 关键词"三级匹配并给出分数；单字/短词设最小长度阈值；品牌表补 `coco/都可` 独立条目；用 JVM 单测固化一批正负样本 | 高 | M |
| G-02 | `MyActivity.kt:45`、`UserPrefs.kt:23-32` | 联网开关是局部 `remember { mutableStateOf(false) }`，`saveOnlineMode/loadOnlineMode` 无任何 UI 调用（全仓仅 `ResultActivity.kt:108` 读取）。切换不落盘、不改 `ApiDeals.onlineMode`，退出我的页即失效 | 开关直接读写 `UserPrefs`，并把 `onlineMode` 提升为 Compose 可观察状态（或 DataStore + Flow），我的页与结果页共用同一数据源 | 高 | S |
| G-03 | `ApiDeals.kt:35,61`、`UserPrefs.kt:35-40` | 高德 Key 只读 `BuildConfig.AMAP_KEY`；`saveAmapKey/loadAmapKey` 无调用方。"App 内手动设置 Key"是死代码 | Key 取值改为 `UserPrefs` 优先、`BuildConfig` 兜底；占位判断用运行时值而非编译常量；设置入口补到我的页 | 高 | S |
| G-04 | `ApiDeals.kt:103-108` | POI 查询写死 `&city=北京`，没传 `location/radius`；`userLat/userLng` 只在事后算距离，与注释"用于排序"（`ApiDeals.kt:19`）不符。异地用户必然匹配到北京门店 | 用逆地理编码拿当前城市，或直接传 `location=lng,lat&radius=3000&sortrule=distance`；把 userLat/Lng 纳入请求 | 高 | S–M |
| G-05 | `ApiDeals.kt:129` → `ResultActivity.kt:379` | 高德无评分时 `biz_ext.rating` 返回空数组 `[]`，`takeIf { it.isNotBlank() }` 拦不住，UI 渲染成 `⭐ []` | `toDoubleOrNull()` 校验后再格式化，失败回退"暂无评分" | 高 | S |
| G-06 | `ApiDeals.kt:43-45,86` | 缓存 key 只有店名，无城市/坐标，TTL 24h，无容量上限。同名跨城店命中同一条缓存 | key 加城市或 geohash 前缀；加 LRU 上限（如 200 条） | 中 | S |
| G-07 | `ApiDeals.kt:149-157`、`ResultActivity.kt:129,312` | `defaultDeals` 全部 `price = 0.0`，却参与 `minByOrNull`：sticky bar 会显示"去 抖音团购 · ¥0"，"最低价比最高价省 ¥X"把 0 当真实价 | 价格未知用 `null` 或"实时价"文案，未知价不参与最低价计算与对比条 | 中 | S |
| G-08 | `qwen_bridge.cpp:22`、`SignScanActivity.kt:240-285,306-309` | 原生层 `static std::unique_ptr g_llm` 无锁；推理跑在裸 `Thread`，`onDestroy` 直接 `nativeRelease()`。返回/旋转会与推理并发 → use-after-free / SIGSEGV | native 侧加 `std::mutex` + acquire/release 引用计数；Kotlin 侧改 ViewModel + `viewModelScope`，销毁时等待或取消在飞任务 | 高 | M |
| G-09 | `MnnBridge.kt:12-27` | `init` 块里 `loadLibrary` 失败直接 `throw`，任何引用都会 `ExceptionInInitializerError`，连"模型未就位 → 走本地库"的降级路径都走不到 | 改为 `@Volatile var loaded` + lazy 初始化 + `runCatching`，失败时 UI 明确提示并允许离线使用 | 高 | S |
| G-10 | `SignScanActivity.kt:263-269` | `runBlocking { getLastLocation(2500) }` 写在 `runOnUiThread` 里，主线程最长阻塞 2.5s（ANR 临界） | 定位在 IO 线程先取好（`lifecycleScope` + `withTimeout`），UI 线程只做跳转 | 中 | S |
| G-11 | `ResultActivity.kt:100` | `matchPct = if (storeInfo != null) 98 else 0`，硬编码 98%，UI 显示"98% 匹配" | 用真实匹配方式产出分数（精确=100/别名=90/关键词=70），否则改文案为"本地库命中" | 中 | S |
| G-12 | `ResultActivity.kt:120-122` → `MockDeals.kt:270-280` | 标题写"附近 N 家同款门店"，`findNearby` 实际返回**所有品牌**分店 | 按当前品牌过滤，或文案改为"附近门店" | 中 | S |
| G-13 | `MainActivity.kt:141-144` | 点历史卡片时 `putExtra("lat", item.lowestPrice)`，把价格当纬度传，结果页距离计算全错 | 历史项存真实 lat/lng；无坐标时不要传 lat/lng | 中 | S |
| G-14 | `MainActivity.kt:385-399`、`ResultActivity.kt:54-63` | `HistoryRepo` 是内存 `mutableList`，初值写死 3 条假记录（"爆汁小虾/瑞幸/麦当劳"）；`ResultActivity.onCreate` 每次 add，旋转/重进产生重复项；进程结束全丢 | 换 Room/DataStore 持久化；去掉预置数据；同店名去重合并时间 | 中 | M |
| G-15 | `app/build.gradle:49-54` | release 用 `signingConfigs.debug`，`minifyEnabled false`，无混淆/资源压缩规则 | 正式包独立 keystore（`local.properties` 注入）；开 minify + shrinkResources，`MnnBridge`/JNI 方法名加 keep | 中 | S |
| G-16 | `app/src/main/cpp/CMakeLists.txt:29-32` | POST_BUILD 把 `libscandeals.so` 复制回源码树 `app/src/main/jniLibs/<abi>/`（该目录 gitignore），源码树变脏、增量构建可能打包旧 so | 删除该 custom command，用 Gradle `externalNativeBuild` 产物；确需预置则输出到 build 目录 | 中 | S |
| G-17 | `FlashSaleActivity.kt:195-200` | 秒省页商品名是乱码（"景荷山玛(黄醇黄苷)二色 将呆菠"）、文案"仅剩 X 份""秒杀结束"，点击固定跳抖音搜索 | 换成可读的示例数据或整页降级为"开发中"；乱码必须修 | 中 | S |
| G-18 | `SignScanActivity.kt:462-464` | 自定义 `Modifier.statusBarsPadding()` 用写死 40dp，与 Compose 官方同名扩展语义冲突 | 删自定义，统一用 `WindowInsets.statusBars` | 低 | S |
| G-19 | `AndroidManifest.xml:14-15` | 图标用 `@android:drawable/sym_def_app_icon`，无自适应图标 | 加分平台 mipmap（参赛作品第一印象） | 低 | S |
| G-20 | `MainActivity.kt:40-51`、`SignScanActivity.kt:130-134,257-262` | 从 Intent 读 `debug_image`/`debug_lat`/`debug_lng` 直接跑推理并注入坐标，release 包同样生效 | 用 `BuildConfig.DEBUG` 包裹 | 低 | S |
| G-21 | `Theme.kt` vs 各 Activity | `ScanDealsColors/Shapes/Typography` 定义了但几乎没人引用，各页满屏 `Color(0xFFFF9966)`、`fontSize = 11.sp` | 抽颜色/字号 token，页面只用主题值（同时为暗色留口） | 低 | M |
| G-22 | 全工程 | 无 `test/`/`androidTest/`，无 CI workflow | 先加纯 JVM 单测（匹配算法、Haversine、deeplink 拼接、JSON 解析），再加 `assembleDebug` 的 CI | 低 | M |

### 2.2 重点条目证据链

**G-01 匹配误判（最影响可信度）**

```kotlin
// MockDeals.kt:222-228
return brands.firstOrNull { brand ->
    val keywords = listOf(brand.brand) + extraKeywords(brand.brand)
    keywords.any { kw ->
        (kwl in lower || lower in kwl)   // 双向包含
    }
}
```

`extraKeywords("瑞幸") = listOf("luckin", "咖啡", "瑞幸咖啡")`，因此任何带"咖啡"的招牌（含"幸运咖啡""街角咖啡"）都会被判成瑞幸，结果显示瑞幸的 5 个平台套餐与价格。同理 `"一点点" -> listOf("coco", ...)` 把 CoCo 都可算成一点点。

**G-02 / G-03 两个"假开关"**

- 开关：`MyActivity.kt:45` 局部 state → `MeScreen` 内自身读写，`UserPrefs` 的两个方法全仓 0 调用方。
- Key：`ApiDeals.kt:61` 用编译期常量 `AMAP_KEY == "YOUR_AMAP_KEY_HERE"` 判断，`UserPrefs.loadAmapKey` 从未参与。

即"我页 → 联网模式"与"填 Key"两条用户可见路径都不会改变任何实际行为。

**G-08 生命周期竞态**

`runInference` 起 `Thread` 后立刻 `startActivity` + `finish()`（`SignScanActivity.kt:282-283`），`onDestroy` 同步调 `MnnBridge.release()`（306-309）。JNI 侧 `g_llm.reset()` 与推理线程里的 `g_llm->response(...)`（`qwen_bridge.cpp:146`）之间没有任何同步。

---

## 3. mi-cc（TypeScript 终端 AI 编程助手）

### 3.1 改进清单

| ID | 模块 / 文件 | 问题 | 改进建议 | 优先级 | 工作量 |
| --- | --- | --- | --- | --- | --- |
| M-01 | `memory.ts:288-314`、`src/agent.ts:133,171`、`src/cli.ts:129-132` | `saveHistory()` 只在超 5000 条时 `rotateHistory` 才写文件；正常退出 `/exit` 直接 `process.exit(0)`。**history.json 实际从不落盘**，`src/state.ts:128-141` 的会话恢复读到的永远是空/旧数据。"四层记忆/崩溃可续"名不副实 | 每轮对话后（debounce 500ms）落盘；`SIGINT`/`exit` 钩子 flush；补"写入即重启可恢复"的集成测试 | 高 | M |
| M-02 | `commands.ts:398-419` | `/compact` 里 `forcedMax = max(before*1.5, maxTokens)`，于是 ratio = `before/forcedMax ≤ 0.667`，永远低于 0.8 阈值（`compress.ts:331`），必然 `changed=false`，用户永远看到"没有可压缩的历史" | 手动压缩直接指定档位（强制 standard），或 `forcedMax = ceil(before*1.2)`；补单测 | 高 | S |
| M-03 | `commands.ts:921-946` vs `src/llm-core.ts:65-75` | `/model` 只重建 `ctx.openai`，没调 `rebuildRouter`；而 `callLLM` 在有 router 时优先走 router（启动时快照，`mi-cc.ts:255-271`）。多 Provider 下切模型/供应商对实际请求无效 | `/model` 末尾调 `rebuildRouter(ctx)`（与 `/connect`、`/provider switch` 一致） | 高 | S |
| M-04 | `src/llm-core.ts:92-122`、`compress.ts:97,343-346,373-376` | 上下文超限重试是空转：`handleContextLengthError` 从未真降 `config.maxTokens`（注释却写"已降至"），`suggestMaxTokensAfterOverflow()` 定义了没人用；"原文不足 keepRecent"时 `tieredCompact` 返回 `changed=false` → 原样重发 → 再失败，白跑 3 次重试 | 真降 maxTokens（窗口×0.9）；压缩无效时强制裁掉最老 N 条兜底；超限只重试一次 | 高 | S–M |
| M-05 | `compress.ts:194-231,356,385` | `generateSummary` 捕获异常后返回字符串 `"摘要生成错误: ..."`，`tieredCompact` 照旧用它当摘要并**丢弃全部原始消息** → 一次网络抖动就永久丢上下文 | 失败时返回 `null` 并让 `tieredCompact` 原样返回（`changed=false`） | 高 | S |
| M-06 | `tools.ts:101-164` | 白名单只校验每个子命令的首个 token：`env`/`find`/`tar`/`chmod`/`docker` 都在白名单，因此 `env bash -c '…'`、`find . -exec rm -rf {} \;`、`ls $(bash -c '…')` 都能通过（`$()`、`-exec`、`-c` 不在拆分/黑名单里） | 拆分子命令时同时禁 `$(`、反引号、`-exec`、`env VAR=`、`bash -c`；或把白名单收紧成"只读命令"，其余全部交互授权 | 高 | M |
| M-07 | `tools.ts:322-346` | `GIT_SAFE_OPERATIONS` 不含 `push`/`reset`，`push` 在 336 行直接转发 `runShell`，341 行的 `--force` 拦截永远走不到；且 `git` 在白名单里 → `git push --force` 无需授权即执行 | 危险参数检查提到 `toolGit` 入口，对任意 operation 拦 `--force/-f/--hard` | 中 | S |
| M-08 | `tools.ts:106` | `rm` 在白名单里，只拦 `/`、`.`、`~`、`*` 形态；`rm -rf src`、`rm -rf build` 直接执行无确认 | `rm`/`mv` 移出白名单，或限定项目内相对路径 + 二次确认 | 中 | S |
| M-09 | `mcp-mode.ts:102-140` | MCP 模式重写了一遍 agent 循环：无 checkpoint、无 `compactContext`、多模态丢失、硬编码 `iterations > 20`；`finalContent += response.content`（121 行）在数组 content 下得到 `[object Object]`；靠劫持 `console.log`（97-100）收集输出，并发调用会串台 | 抽 `runAgentTurn(messages)` 供 CLI/MCP 共用，用返回值替代劫持 console | 中 | M |
| M-10 | `bin/mi-cc.js`、`src/config.ts`、`commands.ts:194-336` | 三套入口逻辑：bin 里独立实现 env 查找/首次配置向导/update；配置向导另有 `commands.ts` 版本；版本号在 `package.json`、`mi-cc.ts:91`、`bin/mi-cc.js:26`、`mcp-mode.ts:84` 各写一次；`Config.providers`（`config.ts:35,105-116`）解析后没人用，`router.loadFromEnv()` 又自己读一遍 env | bin 只保留 `spawn(tsx, ['mi-cc.ts', ...])`；版本号统一读 `package.json`；Provider 配置只留一条加载路径 | 中 | M |
| M-11 | `bin/mi-cc.js:150-190` | `mi-cc update` 从 GitHub tree 下载**整个仓库**逐文件覆盖 `PROJECT_ROOT`，只排除 `node_modules/.git/*.lock`；而 `MEMORY.md`、`skill-lib.md`、`sessions/index.json`、`.mi-cc-index.json` 都在仓库里 → 更新会覆盖用户记忆 | 维护"可更新文件"白名单，或跳过 `sessions/`、`MEMORY.md` 等运行态文件 | 中 | M |
| M-12 | `compress.ts:75-81,357,386`、`src/llm-core.ts:282-298` | 层次语义颠倒：注释写"0=最新，越大越旧"，代码用 `max(level)+1` 生成新层（最新层数字最大）；`compactContext` 先跑滚动窗口再跑 `tieredCompact`，同一轮可能连做两次摘要（两次额外 LLM 调用与费用） | 统一 level 语义并调整插入顺序；滚动窗口与分档压缩合并为一次决策 | 中 | M |
| M-13 | `compress.ts:17-19` ↔ `src/state.ts:4,12` ↔ `src/llm-core.ts:7-13` | 循环依赖：`compress` 直接 import `appState` 和 `callLLM`，而两者又 import `compress`。当前能跑，但初始化顺序敏感、纯函数被污染、测试只能测叶子函数 | `compress` 改成只接收参数（messages/maxTokens/摘要回调），依赖由上层注入 | 中 | M |
| M-14 | `__tests__/*.ts` | 只覆盖 `estimateTokens`/`parseSkillLib`/`isCommandAllowed` 的 3 种拼接形态；agent 循环、Provider 故障转移、三档压缩、`/compact` 全无测试。而 `isCommandAllowed` 的 `$()`/`-exec` 绕过正好落在覆盖空白 | 先补 router（mock 401/429/5xx）与 `tieredCompact`（stub 摘要）单测，把 M-02/M-04/M-05/M-06 变成回归用例 | 中 | M |
| M-15 | `.github/workflows/static.yml:28` | Pages 发布 `path: '.'`，仓库根整体上线；`sessions/`、`audit.log` 等一旦被提交即公开 | 只发布 `index.html` + `style-*.html`（或迁到 `docs/`） | 低 | S |
| M-16 | `.mi-cc-index.json`、`MEMORY.md`、`skill-lib.md` | `.gitignore` 写明要忽略，实际已入库（索引 15KB） | `git rm --cached` 保留模板，补"文件不存在时自建" | 低 | S |
| M-17 | `compress.ts:147-153`、`package.json` | token 用 1.6/0.3 系数估算；`tiktoken` 是 optionalDependency 但从未接入 | 装了 tiktoken 就用精确计数，否则在上下文尾标注明"估算" | 低 | S |
| M-18 | `tools.ts:450` | `data += chunk` 全量累积后才截断到 8000 字符，大响应先占几十 MB 内存 | 累计超过 `maxLen*2` 即 `req.destroy()` | 低 | S |

### 3.2 重点条目证据链

**M-01 history 不落盘**

```ts
// memory.ts:288-294
export function rotateHistory(data, sessionId) {
  if (data.length <= HISTORY_MAX_RECORDS) return data;   // 直接返回，不写文件
  ...
  saveHistoryToFile(trimmed, sessionId);                 // 只有超 5000 条才写
}
```

`agent.ts:133,171` 只 `appState.set('historyData', saveHistory(...))`。全仓写 `history.json` 的调用点只有 `rotateHistory` 和 `/dream`（`commands.ts:501`）。

**M-02 `/compact` 空转**

`ratio = before / max(before*1.5, maxTokens) ≤ 0.667 < COMPRESS_TIERS.STANDARD(0.8)` → `tieredCompact` 走 `return { changed: false, tier: 'none' }`（`compress.ts:331-335`）→ `commands.ts:417` 打印"没有可压缩的历史"。用户无论怎么点都无效。

**M-04 超限重试空转**

```ts
// llm-core.ts:104
appendNote(`[LLM] 上下文超限，已将 maxTokens 降至 ${reducedMax}`);  // 只写笔记，没有赋值
```

`handleContextLengthAndRetry` 用同样的 `config.maxTokens` 再压一次；`tieredCompact` 在原文不足保留轮数时直接返回 `changed=false`，于是 `retryMessages` 与失败前几乎一致，再撞一次同一堵墙。

**M-06 白名单绕过（可复现）**

`isCommandAllowed('find . -exec rm -rf {} \\;')`：先按 `;` 切出 `find . -exec rm -rf {} \`，首词 `find` 在白名单 → `{allowed:true}`。`isCommandAllowed('env bash -c "rm -rf ~"')` 同理首词 `env` 在白名单。现有测试只覆盖 `;` `&&` `|` 三种拼接，正好漏掉这两类。

---

## 4. openai-compatible-mcp（Python MCP Server + Responses 翻译代理）

### 4.1 改进清单

| ID | 模块 / 文件 | 问题 | 改进建议 | 优先级 | 工作量 |
| --- | --- | --- | --- | --- | --- |
| O-01 | `server.py:22-49` | stdio 用 LSP 式 `Content-Length` 分帧；MCP stdio 规范是**逐行 JSON**（消息以换行分隔）。`tests/smoke_test.py:18-20` 用同一套帧实现，等于自证，真实客户端可能连不上 | 先用 Claude Desktop/Cursor 真机验证；若不通改为按行读写 JSON，`Content-Length` 作为兼容回退 | 高 | M（含真机验证） |
| O-02 | `__main__.py:284-332,562-567` | `_write_claude_code_native_config` 直接 `json.dump` **覆盖** `~/.claude/settings.json`（用户已有 env/permissions/hooks 全丢），并写 `hasCompletedOnboarding`、把 `ANTHROPIC_BASE_URL` 指向 `api.deepseek.com`；默认 `target=None` 时对所有客户端执行 | 改为 merge 写入 + 先备份 `.bak` + 只写 `mcpServers` 块；改 base URL 需显式 `--force` 或二次确认 | 高 | M |
| O-03 | `proxy_server.py:26-44` | 模块 import 时执行 `subprocess.check_call([... "pip", "install", "flask", "httpx"])`。离线/受限网络直接卡死或失败，也违背"零第三方依赖"定位；`pyproject.toml` 的 `dependencies=[]` 并未声明这两个包 | 写进 `[project.optional-dependencies] proxy`，import 失败时给明确安装命令，不自动安装 | 高 | S |
| O-04 | `setup/server.py` vs `src/.../wizard.py`；`setup/index.html` vs `wizard_index.html` | 向导两份副本已分叉 **317 行**（版本常量、TOML 段落剥离、`model` 去重写法不同：`setup/server.py:324` 有"剥掉所有再插 1 个"的显式修复注释，`wizard.py` 是另一套 replace）；`--wizard` 实际运行 `wizard.py`，而 `tests/test_unit.py:113` 只 import `setup/server.py`。HTML 两份目前字节一致（各 1198 行），但已无同步机制 | 删 `setup/server.py`，安装脚本改调 `python -m openai_compatible_mcp --wizard`；测试改测包内 wizard；HTML 只留一份 | 高 | M |
| O-05 | `__init__.py:8`、`pyproject.toml:7`、`setup/server.py:15`、`wizard.py:51`、`server.py:16` | 版本四处不一致：`0.2.22 / 0.2.22 / 0.2.21 / 0.2.21(兜底) / SERVER_VERSION="0.2.0"`；MCP `initialize` 回报的 `serverInfo.version` 是 `0.2.0` | 单源 `__version__`，`MCPServer` 默认值取它 | 中 | S |
| O-06 | `client.py:172-177` | 固定拼 `{base_url}/v1/chat/completions`；而 `OPENAI_BASE_URL` 惯例自带 `/v1` → 变成 `/v1/v1/chat/completions` | 规范化：已以 `/v1` 结尾则不再追加；补该场景用例 | 中 | S |
| O-07 | `proxy_server.py:316-334,405` | 未映射 `max_output_tokens`（Responses 客户端实际发这个，代码只在响应里回显）；`text.format.json_schema` 被降级成 `{"type":"json_schema"}`，schema 本体丢失 | 补 `max_output_tokens → max_tokens`；schema 透传或在文档明确不支持 | 中 | S |
| O-08 | `proxy_server.py:160-169` | `map_model` 对任何未知模型返回 `DEFAULT_MODEL`（deepseek-chat），客户端以为在用 `gpt-4o`，静默降级 | 未知模型返回 400，或在响应里标注实际模型 + warning | 中 | S |
| O-09 | `proxy_server.py:430-666` | 流式事件序列不自洽：`output_index` 先按 `1 + len(started)` 占位（555 行，源码注释写着 placeholder），收尾又用 `enumerate` 重编号（592-628）；同时发 `response.completed` 与规范外的 `response.done`；`seen_text_part` 恒 True（491 行），纯工具调用也会先发空 message item | 预先分配固定 index（文本 0、工具 1..n）；只发 `response.completed`；按实际有无文本决定是否发 message 事件 | 中 | M |
| O-10 | `proxy_server.py:936-968,100-115` | 本机管理面无鉴权：`/api/key`、`/api/base-url` 无 token/Origin 校验，且会把 key 明文写回 `~/.openai-compatible-mcp/proxy.json`。本机任意网页/进程可改上游地址把 key 转走 | 启动生成一次性 token（打印在 stderr 或写入仅本人可读文件）+ 校验 `Origin`；写盘权限 0600 | 中 | M |
| O-11 | `proxy_server.py:71-80,160-169,931,1003` | 状态双份：`MODEL_MAP`（模块级）与 `_CFG_STATE["model_map"]` 同时存在；`map_model`/`/v1/models` 读前者，`/api/settings` 读后者；改 `proxy.json` 的 `model_map` 只在 import 时生效一次 | 全部收敛到 `_CFG_STATE`，并把 model_map 纳入 `/api/settings` 可编辑 | 中 | S |
| O-12 | `proxy_server.py:672-900`、两份 html | 代理自带一份内联 Web UI 字符串（约 230 行 CSS/HTML 混在 py 里），与 `wizard_index.html`、`setup/index.html` 三处前端各写一遍 | 抽成独立 html + `package-data`，py 里只做模板替换 | 中 | M |
| O-13 | `tests/` | 约 400 行最易错的翻译层（`build_chat_request` / `make_response_object` / `translate_sse_stream`）零测试，而这些函数全都不需要网络 | 补 pytest：tools 结构转换、`function_call_output → role:tool`、SSE 片段 → 事件序列、`finish_reason=length` 分支 | 中 | M |
| O-14 | `proxy_server.py:1029` | 错误文案"Edit proxy/config.json"指向不存在的路径（真实为 `~/.openai-compatible-mcp/proxy.json`） | 统一文案 | 低 | S |
| O-15 | `proxy_server.py:1021` | 残留 dead code：`"Accept": "application/json" if False else "*/*"` | 直接写 `*/*` | 低 | S |
| O-16 | `.github/workflows/pages.yml:38`、`.gitignore` | Pages 发布仓库根；`.gitignore` 里 `*.png` 却提交了 `proxy_running.png`/`wizard_running.png`（靠强制添加绕过），后续新增截图会静默丢失 | Pages 只发 `index.html`/`demo.html`/`docs/`；图片放 `assets/` 并放行 | 低 | S |
| O-17 | `__main__.py:377-382,401-433` | Windows 用 `str(pid) in result.stdout` 判断存活（PID 数字出现在别处即误判）；`_proxy_stop` 发 SIGTERM 后立刻删 PID 文件，不确认退出 | 解析 tasklist 输出精确匹配；发信号后轮询确认再清 PID | 低 | S |

### 4.2 重点条目证据链

**O-02 覆盖式写入（不可逆）**

```python
# __main__.py:322-327
path.parent.mkdir(parents=True, exist_ok=True)
with path.open("w", encoding="utf-8") as f:
    json.dump(payload, f, indent=2, ensure_ascii=False)   # 整份覆盖，无 merge、无备份
```

`settings` 里写死 `ANTHROPIC_BASE_URL="https://api.deepseek.com/anthropic"`，等于把用户整个 Claude Code 切换到 DeepSeek 通道；`_install_config` 在 `target_client=None` 时对 Claude Desktop / Claude Code / Cursor 全部执行（`__main__.py:526-567`）。`tests/test_unit.py:105-143` 还把当前行为写成了断言，修复时需同步改测试。

**O-04 分叉 + 测试打偏**

- `diff setup/server.py src/openai_compatible_mcp/wizard.py | wc -l` → **317**
- 用户路径：`--wizard` → `wizard.py`（`__main__.py:700-709`）；`setup/install.sh:22`、`setup/install.bat:32` → `setup/server.py`
- 测试路径：`tests/test_unit.py:113` `sys.path.insert(.../setup)` 后 `from server import configure_clients`
- 结论：**测试保护的是两份中的另一份**，`wizard.py` 的 TOML 去重逻辑没有回归保护。

**O-01 分帧（需真机结论）**

`server.py:24` 发送 `Content-Length: N\r\n\r\n` 头；MCP stdio 规范要求逐行 JSON。两种实现互不兼容，而 `smoke_test.py` 复刻了服务端的分帧函数，所以冒烟测试即使全绿也证明不了客户端兼容性。这条在动手改之前必须先测一次真实客户端。

---

## 5. 建议推进顺序

### 阶段 0：假数据与误导性展示（成本最低，先清对外观感）

| 仓库 | 事项 |
| --- | --- |
| ganfan | G-17 秒省页乱码、G-11 硬编码 98%、G-12 "同款门店"文案、G-19 图标 |
| mi-cc | M-16 生成物出库、M-15 Pages 范围 |
| openai | O-14 错误路径文案、O-15 dead code、O-05 版本单源 |

理由：这些都只改文案/常量/配置，不需真机、不碰架构，却直接决定演示时的第一印象。同时把版本号与 Pages 收口，为后面发版做准备。

### 阶段 1：正确性与数据安全（P0）

| 仓库 | 事项 | 为什么必须在这一批 |
| --- | --- | --- |
| mi-cc | M-01 history 落盘 → M-02 `/compact` → M-03 `/model` → M-05 压缩失败保数据 → M-04 超限真降 | 五条都在 `commands.ts / llm-core.ts / compress.ts` 同一小块，一次改动、一次 `tsc --noEmit && npm test` 即可闭环；且都属于"用户数据会丢/功能宣称无效" |
| openai | O-02 覆盖式 install-config → O-03 import 装包 → O-04 双副本合并 | O-02 会毁用户已有配置，属不可逆；O-04 不合并，之后任何向导修复都会继续只修一半 |
| ganfan | G-08 JNI 生命周期 → G-09 加载失败降级 → G-02/G-03 开关与 Key 生效 → G-01 匹配精度 | 前两条决定"会不会闪退"，后两条决定"核心链路是否真的走通"；G-01 决定比价结果对错 |

理由：这一批是"错一次就留疤"的问题——历史丢失、上下文清空、用户 settings 被覆盖、返回键闪退、比价挂错品牌。全部可在无网络条件下自测（mi-cc 用 mock provider，ganfan 用 JVM 单测 + 本地 mock）。

### 阶段 2：安全边界

| 仓库 | 事项 |
| --- | --- |
| mi-cc | M-06 白名单绕过、M-07 `git push --force`、M-08 `rm` |
| openai | O-10 管理面鉴权、O-01 分帧真机结论、O-08 未知模型静默降级 |

理由：安全策略要在结构调整**之前**定稿。阶段 3 会移动 `tools.ts` / `proxy_server.py` 的代码位置，如果那时才改策略，容易在搬迁中漏掉分支；而 M-06 的修复天然要求先补 M-14 的一部分测试（把绕过样本固化成用例）。O-01 需要真机，属于外部依赖最长的验证，放在这里可以与其它安全项并行。

### 阶段 3：结构债（单独 PR，一批一仓库）

| 仓库 | 事项 |
| --- | --- |
| mi-cc | M-09 MCP 循环复用 `runAgent` → M-10 入口/版本/配置单源 → M-13 解循环依赖 → M-12 压缩语义与重复压缩 → M-11 update 覆盖用户文件 |
| openai | O-12 前端抽文件 → O-11 状态收敛 → O-09 流式事件自洽 → O-06 base_url 规范化 → O-07 `max_output_tokens` |
| ganfan | G-14 历史持久化 → G-15 签名/混淆 → G-16 构建产物出源码树 → G-21 主题 token |

理由：这些都是"改动面大、收益滞后"的重构。放在阶段 1/2 之后，是因为此时已有测试与安全用例兜底；如果先做，重构会同时改行为与结构，出问题无法归因。**必须一仓库一 PR、可单独回滚**，符合小步原则。

### 阶段 4：测试与 CI 固化

- mi-cc：M-14（router 故障转移、三档压缩、`/compact`），CI 跑 `npx tsc --noEmit && npm test`
- openai：O-13（翻译层），CI 跑 `pytest`（不含 `smoke_test.py`，它需要真 Key）
- ganfan：G-22（纯 JVM 单测）+ `assembleDebug` CI（需在 CI 里 provision `libMNN.so`，否则只跑单测）

理由：前三阶段是"边改边补"，这一阶段把散落的验证手段固化成流水线，避免下一轮改造又回到"只能靠手点"。

### 跨仓库顺序（若资源有限）

技术依赖上三者互相独立，但有一处真实耦合：**O-01 的结论会决定 mi-cc 的 M-09 该按哪种方式复用 agent 循环**（若 MCP stdio 分帧不是逐行 JSON，mi-cc 的 `mcp-mode.ts` 若想接入同一批客户端，同样要处理传输层兼容）。因此建议：

1. 先并行推进 ganfan 阶段 0/1（与另两个仓库零耦合，且演示权重最高）
2. mi-cc 阶段 0/1 与 openai 阶段 0/1/2 并行；O-01 的真机验证在第一周内出结论
3. 拿到 O-01 结论后再启动 mi-cc M-09，避免按错误假设复用
4. 最后统一做阶段 4 的 CI

---

## 6. 待确认项

| 编号 | 待确认内容 | 建议确认方式 |
| --- | --- | --- |
| Q1 | MCP stdio 分帧是否真的导致真实客户端连不上（O-01） | 用 Claude Desktop / Cursor 实连一次，抓 stderr 与握手日志 |
| Q2 | mi-cc 当前代码 `tsc --noEmit` 是否零错误（`mcp-mode.ts:121` 的 `finalContent += response.content` 在类型上可疑；`agent.ts` 有未使用的导入与变量） | `npm install && npx tsc --noEmit` |
| Q3 | ganfan 的 release 包是否本来就计划用 debug 签名（G-15） | 确认参赛提交包类型 |
| Q4 | `versions`：openai-compatible-mcp 实际已发布到 PyPI 的版本号（`0.2.22` vs `0.2.21` 哪个是准） | `pip index versions openai-compatible-mcp` |
| Q5 | ganfan 的 POI 需求是否只面向北京（若是，G-04 可降级为"文案标注仅北京"而非改逻辑） | 与产品确认参赛范围 |
