<p align="center">
  <img src="docs/assets/readme-banner.jpg" alt="SOFTSEEK — 多协议 AI 客户端" width="100%">
</p>

# SOFTSEEK

## ⚠️ 项目尚未完成

> SOFTSEEK 目前处在 **Alpha 开发中**，功能、数据结构与界面都还在变动，**尚不能达到预期效果**。
>
> 语音通话的真机表现（回声、延迟、打断、长时间耗电）尚未验收；导入导出、全版本适配、发布流程均未开始；部分界面只有代码实现，没有经过真机逐套验收。
>
> 请勿把它当作可用的成品，也不要用于生产环境或存放重要数据。

SOFTSEEK（SK）是一个纯 Android 原生、Kotlin + Jetpack Compose 的多协议 AI 客户端，支持 OpenAI Chat Completions 与 Anthropic Messages 协议。

> 本项目为第三方客户端，与任何模型服务商无隶属关系。所有 AI 服务由你自行配置的服务商提供，应用本身不提供任何代理、中转或收费服务。

## 进度快照

| 阶段 | 内容 | 状态 |
| --- | --- | --- |
| P0 | 工具链与工程基线 | 基本完成；API 冒烟样本、设备矩阵未归档 |
| P1 | 工程基础（Hilt、主题、导航） | 完成 |
| P2 | Room、记忆池与清理引擎 | 完成 |
| P3 | Provider、SSE 与基础聊天 | 完成 |
| P4 | 多模态、模型与设置 | 基本完成；生物识别解锁 Key 未接入 |
| P5 | 通话与离线语音 | P5-01～P5-13 完成，P5-14 真机测试进行中 |
| ZL-01 | 视觉体系 / 协议 / 通话增量（23 项） | 约 50%：批次 A 视觉约 90%，批次 B 约 40%，批次 C 约 25%，批次 D 未开始 |
| P6 | 导入导出与全版本适配 | 未开始（0/11） |
| P7 | 测试与发布 | 未开始（0/17） |

按主任务书非可选项估算，整体约完成 66%～68%；这个数字只代表工作量，不代表可用程度。

## 最近改动

**ZL-01 增量：配置、协议与模型底座（批次 B，进行中）**

- 新增 `ProviderType`：OpenAI 兼容 / Anthropic Messages；设置页“接口协议”可切换
- 切换协议自动使用对应默认 Base URL 与内置模型；自定义 Base URL 会保留
- Anthropic Messages：`POST /v1/messages`、`x-api-key` + `anthropic-version`、system/messages 请求结构、`message_start` / `content_block_delta` / `message_delta` / `message_stop` SSE 解析
- Anthropic 支持文本、思考流、图片 base64 与 usage（输入/输出/cache）；不支持 `/models`，使用内置 Claude 预设 + 手动模型 ID
- 首把 `sk-ant-` Key 自动识别并切换到 Anthropic；其他 Key 不强行改协议
- 协议切换后重置模型目录、迁移失效会话模型；当前 82 项单测、ktlint / lint 通过


**阶段 5：通话基础（P5，进行中）**

P5 已完成：

- 通话权限基线：`RECORD_AUDIO`、`POST_NOTIFICATIONS`、`FOREGROUND_SERVICE`、`FOREGROUND_SERVICE_MICROPHONE`、`MODIFY_AUDIO_SETTINGS`、`WAKE_LOCK`；麦克风声明为可选硬件
- Vosk 0.3.47 接入；`AsrEngine` 稳定接口（partial/final/error）
- `VoskModelSpec` 固化 small-cn 42MB 模型 URL、大小 `43,898,754`、SHA-256 `3af8b0e7…5b14ba` 与必需文件清单
- 模型管理：Range 断点续传、3 次网络重试、大小/SHA-256 校验、zip slip/条目数量/解压体积防护、staging 解压后原子替换；失败保留 `.part`
- 设置页“离线识别模型”支持下载进度、取消、失败重试、**从本地 ZIP 导入**；自动扫描两种已有模型目录，完整安装包在缓存时提示“点击继续安装”；模型安装在 `filesDir/models/vosk-small-cn-0.22`
- Vosk 流式识别：`Recognizer.acceptWaveForm` 端点检测、partial 去重、final 输出、句尾 reset、错误事件
- AudioRecord：16kHz/16bit/mono，优先 `VOICE_COMMUNICATION`，回退 `MIC`，可用时显式启用 `AcousticEchoCanceler`
- 系统 TTS 封装：中文语言检测、语速/音调、stop/release、逐句回调；设置页提供试听入口
- 通话状态机：Dialing/Listening/Thinking/Speaking/Ended/Error，半双工录音；ASR Final 触发 `ChatRepository` 流式回复，回复完成后系统 TTS 播报，播报结束回到 Listening；支持键盘输入、静音、挂断释放
- 无 API Key 本地自检：不调用 `ChatRepository`，仍启动麦克风、Vosk 与 TTS，用固定警告完成首次链路验证
- 通话页：进入页面先申请 `RECORD_AUDIO`，授权后才初始化通话；状态/时长、partial 与双方字幕、静音/免提/键盘/挂断按钮、键盘发送、停止生成/打断播报、错误提示
- TTS 分句队列：句末标点切分、80 字硬切、`QUEUE_ADD` 续播、按 utteranceId 过滤 Done/Error，避免旧播报回调误触发
- 音频模式：`MODE_IN_COMMUNICATION`、音频焦点、听筒/免提切换（Android 12+ 走 `setCommunicationDevice`，旧版回退），挂断恢复原模式/路由
- 前台服务：`microphone` 类型、常驻通知、2 小时 Partial WakeLock；通话开始时启动，挂断/异常时释放
- 接近传感器：贴近时调暗屏幕并移除 `KEEP_SCREEN_ON`，离开恢复亮度与常亮
- 通话会话固定 `ReasoningEffort.LOW`、输出上限 4096，写入记忆池配置；挂断后会话保留在列表，聊天参数不受影响
- 新增 5 项 TTS 分句、2 项目录创建、1 项 ZIP 根目录兼容、2 项模型自动检测单测；当前 60 项单测、Lint 0 issue、debug APK 可构建

P5 尚未完成：P5-14 真机测试（用户手动验收中，回声、延迟、打断、1h 耗电待验证）；P5-06 sherpa-onnx TTS 首版按可选不启用。真机清单见 `docs/P5-14_通话真机测试报告.md`。

**阶段 4：多模态、模型与设置（P4，已完成）**

已完成：

- Android 工程骨架、Gradle 版本目录、Compose 主题与导航
- Hilt 依赖注入（`@HiltAndroidApp`、`AppInfo`）
- 主题：跟随系统 / 浅色 / 深色，动态取色、字号缩放、气泡圆角、代码块主题
- 自适应启动图标（含 monochrome）与 SplashScreen
- Room 四张表：`memory_pool_blocks`、`memory_heap_nodes`、`message_attachments`、`memory_pool_config`
- 外键级联、`tags` JSON 转换、枚举转换、`schema` 导出到 `app/schemas/`
- 块/节点/附件/配置 DAO 与 `ConversationRepository`、`MemoryPoolRepository`
- 池块生命周期：新建、重命名、置顶、软删、恢复
- 清理引擎：自动清理默认关闭；手动 `cleanupNow(preview)` 支持预览/取消；阈值 2 条、保护期 24h、置顶排除
- 回收站：`deletedAt` 生效，每日 Worker 永久删除超过 7 天的池块
- 上下文拼装：系统提示、倒序截断、剥离 reasoning、图片按 384 tokens 估算
- Token 估算与 usage 校准
- DataStore 设置体系：单 JSON 键持久化，8 组设置即时生效、重启保留
- API Key：Android Keystore AES/GCM 加密、多 Key、备注、切换、删除，明文不落盘
- 模型：`/models` 刷新与缓存，支持任意模型 ID 手动填写；未返回模型元数据时自动开放思考档位
- 模型/思考档位/最大输出可在会话内切换；参数预设保存、应用、删除、JSON 导出
- 图片：PhotoPicker 多选、EXIF 旋转、长边 1568、JPEG 85、最多 8 张、100MB 缓存上限
- 视觉请求：`content` 数组 + `image_url.detail`，单图 6MB 体积校验；缩略图、全屏预览、待发送删除
- 通用 AI Provider 抽象、DTO、Retrofit/OkHttp 网络层；OpenAI 兼容与 Anthropic Messages 双协议
- OpenAI `POST /chat/completions` SSE：content、reasoning_content、finish_reason、usage、`[DONE]`
- Anthropic `POST /v1/messages` SSE：message_start、content_block_delta、message_delta、message_stop、error
- Base URL 强制 HTTPS；代理、连接/读取/写入超时可配置，下一次请求生效
- 余额、今日/本月/累计 token 用量与预警阈值
- 设置页 8 组：API / 模型 / 聊天 / 通话 / 记忆 / 外观 / 数据 / 关于
- 测试 40 项；整体行覆盖率 82.9%（704/849），分支 51.1%（135/264）
- Android Lint 0 issue、ktlint、JVM 单测、GitHub Actions CI

尚未接入：生物识别解锁 Key、会话导入导出。P5 通话与离线语音基础链路已落地，真机验收后进入 P6。

## 技术栈

- Kotlin 2.0.20
- Jetpack Compose（BOM 2024.10.01，Material3）
- Navigation Compose 2.7.7
- Room 2.7.2 + KSP
- DataStore Preferences 1.1.1
- Coil 2.7.0、ExifInterface 1.3.7
- WorkManager 2.10.0 + Hilt Worker
- Retrofit 2.11.0 + OkHttp 4.12.0 + kotlinx.serialization 1.7.3
- Vosk Android 0.3.47（离线中文 small-cn 模型）
- AGP 8.9.0 / Gradle 8.11.1
- `minSdk 30`，`targetSdk 36`，`compileSdk 36`
- JDK 21

## 构建

前置条件：

1. JDK 21
2. Android SDK Platform 36、Build-Tools 36.0.0、Platform-Tools
3. `local.properties` 中配置 `sdk.dir`（该文件不纳入 Git）

Windows：

```powershell
$env:JAVA_HOME = "D:\Android\jdk21\jdk-21.0.13.1+2"
.\gradlew.bat assembleDebug
```

产物：

```
app/build/outputs/apk/debug/app-debug.apk
```

当前只有 debug 构建，未配置发布签名，也没有上架计划；任何构建产物都仅供自测，不代表可用版本。

## 目录结构

```
app/src/main/java/io/github/we007oneday_byte/softseek/
├── ChatApp.kt
├── MainActivity.kt
├── core/
│   ├── asr/                # Vosk 模型规格/下载/校验/解压 + 流式识别
│   ├── audio/              # AudioRecord + AEC
│   ├── auth/               # Keystore AES/GCM 多 Key
│   ├── constant/AppConstants.kt
│   ├── image/              # ImageProcessor（压缩/缓存）
│   ├── model/AppInfo.kt
│   ├── network/            # BaseUrlValidator / DynamicApiFactory
│   ├── settings/           # AppSettings / ParameterPreset
│   └── tts/                # TtsEngine + 系统 TextToSpeech
├── data/
│   ├── cleanup/            # CleanupEngine
│   ├── local/
│   │   ├── dao/            # 块 / 节点 / 附件 / 配置 DAO
│   │   ├── entity/         # Room 实体与关系
│   │   ├── converter/      # tags / 枚举 TypeConverter
│   │   └── AppDatabase.kt
│   ├── remote/             # OpenAiApi / AnthropicApi / DTO / SSE / Provider
│   ├── repository/         # Room 仓储 + DefaultChatRepository + UsageRepository
│   ├── settings/           # DataStore SettingsRepository
│   ├── model/              # ModelCatalog
│   └── worker/             # 回收站清理 Worker
├── di/                     # AppModule / DatabaseModule / NetworkModule / ProviderModule / AuthModule
├── domain/
│   ├── auth/               # ApiKeyStore
│   ├── context/            # ContextAssembler / TokenEstimator
│   ├── model/              # 领域模型
│   ├── provider/           # AiProvider / RoutingAiProvider / ProviderType
│   └── repository/         # 仓储接口
└── ui/
    ├── components/common/   # CommonButton / SettingItem / MarkdownText
    ├── navigation/          # AppNavGraph
    ├── screens/             # chat / settings / guide / call / about
    └── theme/               # Color / Type / Theme / ThemeMode
```

Room schema 导出目录：`app/schemas/io.github.we007oneday_byte.softseek.data.local.AppDatabase/1.json`。

## 质量检查

```powershell
.\gradlew.bat ktlintCheck lintDebug testDebugUnitTest jacocoDebugReport assembleDebug
```

覆盖率报告：`app/build/reports/jacoco/jacocoDebugReport/html/index.html`。

CI 工作流见 `.github/workflows/android.yml`，在 push / PR 时执行构建、lint 与单测。

## 设计约束

- 无 WebView：所有界面使用 Compose 原生实现
- 无自建服务端：客户端直连你配置的 OpenAI 兼容或 Anthropic Messages 服务
- 无数据上传：API Key、聊天记录、记忆池仅保存在本机
- 最小权限：按功能申请，不申请无关权限
- 全 Kotlin：不引入 Java/Kotlin 混合实现

## 文档

需求分析与开发任务书见 [`docs/SOFTSEEK_需求分析与开发任务书.md`](docs/SOFTSEEK_需求分析与开发任务书.md)。

## 开源贡献边界

项目以 MIT 协议开源，欢迎 Issue 与 PR，但**并非所有改动都会被接受**。下面这些边界和当前代码现状绑定，目的是守住「本地优先」和「原生实现」两条底线。

分支上也有明确约定：`main` 只保留可回溯的稳定基线，未完成的增量统一进 `AlphaT` 测试分支，**不接受直接向 `main` 提交**。

### 欢迎的贡献

- **缺陷报告**：设备型号、Android 版本、复现步骤，以及 `filesDir/logs` 里的 `softseek-error.log` / `softseek-crash.log` 片段
- **文档修正**：错别字、失效链接、与代码不一致的描述
- **小范围修复**：现有界面或交互的明确 bug，且不改变既有设计语言
- **测试补充**：单元测试、Robolectric 测试、边界与异常用例
- **适配反馈**：特定机型、系统版本的兼容性问题与验证结论

### 需要先开 Issue 讨论

- **新增模型协议**：现有只支持 OpenAI 兼容与 Anthropic Messages 两种，再加协议要评估路由、能力矩阵与设置项成本
- **改动数据库 schema**：`memory_pool_blocks`、`memory_heap_nodes`、`message_attachments`、`memory_pool_config` 四张表，以及记忆池清理、回收站保留策略
- **引入新依赖**：尤其是体积大、带原生库、或需要额外权限的库
- **跨模块重构**：包结构调整、批量重命名、大规模文件搬迁
- **新增视觉主题**：必须遵循 [`docs/视觉主题系统任务书.md`](docs/视觉主题系统任务书.md) 的十套体系与 token 规范，而不是另起一套
- **改动默认值**：默认 Base URL、默认模型、默认思考档位、默认最大输出、默认协议

### 不接受

- 引入 WebView、React Native、Flutter 等套壳方案，或把核心界面改成网页
- 自建服务端、代理、中转、共享 Key、任何形式的「免费额度」分发
- 统计、埋点、崩溃上报、广告、账号体系等联网采集
- 上传或落盘明文 API Key、聊天记录、记忆池内容
- 破坏 `minSdk 30`、纯 Kotlin、Compose 原生这三条基线
- 与十套视觉主题冲突的全局改版，或直接替换品牌资产
- 纯格式化、纯改名、批量调整 import 之类无法逐行审查的大 diff
- 从 GPL/AGPL 项目复制代码，或提交无授权的字体、图标、模型、图片

### 提交与合并

1. 功能与修复提到 `AlphaT`，说明动机、影响范围、验证方式
2. 一个 PR 只做一件事；同一 PR 里不要混入无关格式化
3. 合并前必须通过 `ktlintCheck`、`lintDebug`、`testDebugUnitTest`
4. 涉及界面的改动附截图，浅色与深色各一张
5. 提交信息使用 `feat:` / `fix:` / `docs:` / `chore:` / `test:` 前缀
6. 贡献即视为同意以 MIT 协议发布

## License

MIT
