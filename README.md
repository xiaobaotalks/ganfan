# 干饭省省 · GanFanShengSheng（ScanDeals）

**端侧 AI 干饭比价 App** —— 扫一下餐厅招牌，1 秒比价 5 个平台，全程离线、隐私不出手机。

> 🏆 端侧 AI 创新挑战赛（MNN + Qwen 赛道）参赛作品
> 📱 Android App（Kotlin + Jetpack Compose + C++/JNI + MNN 端侧推理）

---

## 一、一句话介绍

对准餐厅招牌拍一张照，端侧 Qwen3-VL-2B 大模型在手机本地识别商家品牌，随即对比**抖音团购 / 美团 / 美团外卖 / 淘宝闪购 / 京东秒送** 5 大平台的团购价，按 GPS 自动匹配最近分店，一键跳转官方 App 买券。

**核心卖点：** 完全离线 · 隐私零上传 · 1-2 秒识别 · 5 平台聚合比价。

---

## 二、功能特性

| 模块 | 功能 |
|------|------|
| 📸 **招牌识别** | 拍照 / 图库选图 → 端侧 VLM 识别店名、菜系、招牌文字、置信度 |
| 💰 **五平台比价** | 抖音团购、美团、美团外卖、淘宝闪购、京东秒送同套餐价格对比，高亮最低价 |
| 📍 **GPS 最近分店** | Haversine 距离计算，同品牌多分店中匹配最近门店 |
| 🔗 **一键跳转** | deeplink 直达官方 App 搜索结果，Web URL 兜底 |
| 🔒 **完全离线** | 招牌照片 100% 本地处理，飞行模式可用；联网模式可选（默认关） |
| ⚡ **秒省页** | 饭点限时秒杀商品列表 |
| 👥 **省圈页** | 本地干饭群、拼单拼团 |
| 👤 **我的页** | 识别历史、联网/离线模式开关、隐私说明、帮助 |

底部 4 Tab：**首页 / 秒省 / 省圈 / 我的**，单 Activity + state 切换（`MainShell`），切换丝滑不重建。

---

## 三、技术栈

| 层级 | 技术 / 版本 |
|------|-------------|
| 端侧推理 | **MNN** + **Qwen3-VL-2B-Instruct**（INT4 量化，约 1.5GB） |
| 移动端 | Android + **Jetpack Compose**（BOM 2024.10.00）+ **Kotlin 2.0.21** |
| 原生层 | **C++17 / JNI / CMake 3.22.1** |
| 相机 | CameraX 1.3.4 + 系统相机（TakePicture + FileProvider） |
| 网络 | **OkHttp 4.12.0**（高德 POI 半真实数据） |
| 定位 | Android `LocationManager`（GPS） |
| 工程配置 | `minSdk 24` / `targetSdk 35` / `compileSdk 35` / `abiFilters arm64-v8a` |

---

## 四、项目结构（实际仓库）

```
ganfan/
├── README.md                          # 本说明（项目总览）
├── index.html                         # 产品官网展示页（单文件 HTML）
├── cloud_demo.py                      # 云端 Demo：模拟识别 + 5 平台比价核心逻辑
│
├── android-app/ScanDeals/             # Android App 工程
│   ├── build.gradle / settings.gradle / gradle.properties
│   ├── gradlew / gradlew.bat / gradle/wrapper/
│   └── app/
│       ├── build.gradle               # 模块构建配置（依赖、ABI、AMAP_KEY）
│       └── src/main/
│           ├── AndroidManifest.xml    # 权限、Activity、FileProvider、图标
│           ├── java/com/mqwen/scandeals/   # Kotlin 源码（约 3000 行）
│           ├── cpp/                    # C++ JNI + MNN 推理桥
│           │   ├── qwen_bridge.cpp     # nativeInit / runVlm / release（带互斥锁）
│           │   ├── CMakeLists.txt
│           │   ├── include/MNN/ ...    # MNN 公开头文件
│           │   └── llm/ ...            # MNN-LLM 头文件
│           └── res/                    # 资源（图标、颜色、主题、FileProvider 路径）
│
├── docs/                              # 全部文档（见第八节）
│
└── *.py / *.ps1                       # 辅助脚本（录屏、发布、文档生成、SDK 下载等）
```

> 注：`tools/`（SDK/NDK/JDK）、`models/`（模型文件）、`logs/`（截图产物）、`jniLibs/*.so` 均在 `.gitignore` 中，不入库，需本地准备。

---

## 五、核心代码模块（`java/com/mqwen/scandeals/`）

| 文件 | 行数 | 职责 |
|------|------|------|
| `MainActivity.kt` | 554 | 首页 + `MainShell`（4 Tab 单页切换）+ 底部栏 + `HistoryRepo` 历史 |
| `SignScanActivity.kt` | 467 | 拍照/图库选图、异步初始化 LLM、跑推理、解析 JSON、跳结果页 |
| `ResultActivity.kt` | 621 | 比价结果页：商家卡、5 平台 `DealGrid`、附近门店、底部购买栏、deeplink 跳转 |
| `MockDeals.kt` | 281 | 本地比价数据库：7 品牌 × 多分店 × 5 平台；品牌匹配 + 最近分店 + 附近查询 |
| `ApiDeals.kt` | 163 | 半真实数据层：高德 POI 查店（带 24h 缓存），离线降级 MockDeals |
| `MyActivity.kt` | 428 | 我的页：联网模式开关（持久化）、历史/隐私/关于/帮助 4 个 Dialog |
| `FlashSaleActivity.kt` | 200 | 秒省页（限时秒杀列表） |
| `CircleActivity.kt` | 138 | 省圈页（干饭群列表） |
| `LocationProvider.kt` | 73 | GPS 定位封装（last-known + 单次请求，带超时） |
| `MnnBridge.kt` | 37 | JNI 桥封装（先加载 `libMNN.so` 再加载 `libscandeals.so`） |
| `UserPrefs.kt` | 40 | SharedPreferences（联网模式、高德 Key） |
| `cpp/qwen_bridge.cpp` | 175 | MNN LLM 原生推理实现，全局 `g_llm` 加 `std::mutex` 保护 |

**数据流：**

```
拍照 → MnnBridge.runVlm(图片, 提示词) → qwen_bridge.cpp → MNN 推理
     → 返回 JSON{店名,菜系,招牌,置信度} → ResultActivity
     → MockDeals/ApiDeals 匹配品牌与最近分店 → 渲染 5 平台比价
```

---

## 六、快速开始

### 1. 准备模型

参考 [docs/model-download.md](docs/model-download.md)，从 ModelScope 下载
**Qwen3-VL-2B-Instruct-MNN**（约 1.5GB）并 `adb push` 到 App 外部目录：

```
/sdcard/Android/data/com.mqwen.scandeals/files/qwen3-vl-2b/Qwen3-VL-2B-Instruct-MNN/config.json
```

### 2. 编译 MNN 引擎（`libMNN.so`）

按 [android-app/ScanDeals/README.md](android-app/ScanDeals/README.md) 中的 cmake 参数编译，
产出 `libMNN.so` 放入 `app/src/main/jniLibs/arm64-v8a/`。

### 3. 配置环境

在 `android-app/ScanDeals/local.properties` 中：

```properties
sdk.dir=你的AndroidSDK路径
amap.key=你的高德Web服务Key   # 可选，不配置则走纯 Mock 数据
```

### 4. 构建

```bash
cd android-app/ScanDeals
./gradlew assembleDebug
```

APK 输出：`android-app/ScanDeals/app/build/outputs/apk/debug/`。

### 5. 无真机？跑云端逻辑 Demo

```bash
python3 cloud_demo.py      # 模拟招牌识别 + 5 平台比价，5 个品牌用例
python3 -m http.server 8000   # 浏览产品官网 index.html
```

---

## 七、性能与隐私

**性能（iQOO Neo 11 实测）**
- 推理速度：飞行模式下约 **13.86 tok/s**
- 招牌识别耗时：**1-2 秒**
- 模型大小：约 **1.5GB**（INT4 量化）

**隐私**
- 招牌照片 **100% 本地处理**，不上传任何服务器
- 联网模式下仅请求高德 POI 公开数据（店名 / 地址 / 评分）
- 不收集任何个人信息

---

## 八、文档索引（`docs/`）

**产品 / 商业类**
- [商业计划书.md](docs/商业计划书.md) —— 融资 300 万种子轮完整 BP
- [作品描述.md](docs/作品描述.md) —— 参赛作品描述（创意 / 用户痛点 / 价值）
- [creative-plan.md](docs/creative-plan.md) —— 创意方案

**技术 / 数据类**
- [data-strategy.md](docs/data-strategy.md) —— 团购数据方案（A 纯 Mock / B 半真实 / C 爬取）对比，选定方案 B
- [model-download.md](docs/model-download.md) —— 模型下载指南
- [ram-accesskey-guide.html](docs/ram-accesskey-guide.html) —— 阿里云 RAM AccessKey 配置指引

**开发计划类**
- [development-plan.md](docs/development-plan.md) —— 开发计划 v0.5（官方三教程整合）
- [development-plan-v0.2.md](docs/development-plan-v0.2.md) —— 早期开发计划
- [phase0-tasks.md](docs/phase0-tasks.md) / [phase1-tasks.md](docs/phase1-tasks.md) —— 分阶段任务
- [day1-acceptance.md](docs/day1-acceptance.md) —— Day1 验收

**发布类**
- [publish-status.md](docs/publish-status.md) —— 小红书 / 公众号发布状态
- [xiaohongshu-post.md](docs/xiaohongshu-post.md) / [xiaohongshu-post-v1.md](docs/xiaohongshu-post-v1.md) —— 发布文案

---

## 九、辅助脚本

| 脚本 | 用途 |
|------|------|
| `cloud_demo.py` | 云端 Demo：模拟识别 + 5 平台比价核心逻辑 |
| `record_demo.py` | 一键录屏演示（adb screenrecord + logcat） |
| `generate_docx.py` | 生成发布图文 docx |
| `xhs_publish.py` / `mb_helper.py` / `get_shot.py` | 小红书发布辅助 |
| `download_*.ps1` / `install_sdk.ps1` | SDK / NDK / MNN / 模型下载脚本（Windows） |
| `setup_oss*.ps1` / `oss_*.ps1` | 阿里云 OSS 上传脚本 |

---

## 十、项目状态

- ✅ Android App 核心链路跑通（拍照 → 端侧识别 → 5 平台比价 → 跳转）
- ✅ 4 Tab UI 完成（首页 / 秒省 / 省圈 / 我的）
- ✅ 端侧 MNN 推理集成（含线程安全保护）
- ✅ 已修复：历史跳转经纬度、联网模式持久化、秒省数据、应用图标、品牌匹配精度
- ✅ 参赛图文已发布（小红书 + 公众号，见发布状态文档）
- ✅ 已产出商业计划书（融资 300 万）与作品描述

**已知限制 / TODO**
- [ ] 真实团购数据接入（当前 MockDeals 为主，ApiDeals 走高德 POI 半真实）
- [ ] 相机拍照闪光灯控制、CameraX 实时预览增强
- [ ] iOS 端（基于 MNN 跨平台）
- [ ] 单元测试与 CI

---

## 十一、相关链接

- [ModelScope - Qwen3-VL-2B-Instruct-MNN](https://www.modelscope.cn/models/MNN/Qwen3-VL-2B-Instruct-MNN)
- [MNN 端侧推理框架](https://github.com/alibaba/MNN)
- 仓库：https://github.com/xiaobaotalks/ganfan

## 📝 License

本项目为参赛作品，开源协议待补充。
