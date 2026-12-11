<div align="center">

# 还债的人力资源官

**The Debt-Ridden HR Officer**

你欠了六十万。你靠一份假学历混进公司，当上了 HR。
现在，公司让你负责筛人 —— 找出别人简历里的谎。

<br/>

![Platform](https://img.shields.io/badge/Platform-Android%207.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-2.1.10-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Compose](https://img.shields.io/badge/Jetpack%20Compose-BOM%202025.12.00-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white)
![Version](https://img.shields.io/badge/Version-1.3.3-B8860B?style=flat-square)
![Tests](https://img.shields.io/badge/Tests-240%20passed-386641?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

**香港城市大学（东莞）· EE5415 课程个人项目**
作者：**雷声炀** · GitHub：[@twntgost](https://github.com/twntgost)

</div>

---

## 目录

- [项目背景](#项目背景)
- [游戏截图](#游戏截图)
- [玩法概述](#玩法概述)
- [系统详解](#系统详解)
- [表现与美术](#表现与美术)
- [技术栈](#技术栈)
- [工程架构](#工程架构)
- [内容与素材规模](#内容与素材规模)
- [存档与兼容](#存档与兼容)
- [构建与测试](#构建与测试)
- [文档索引](#文档索引)
- [已知限制](#已知限制)
- [后续计划](#后续计划)
- [许可与致谢](#许可与致谢)

---

## 项目背景

这是一个单机 Android 文字策略游戏，起初是 **EE5415 课程的个人项目**，后来被逐步打磨成一个**能完整通关**的小游戏：有 252 个工作日、504 份随机简历、8 个结局、竞猜、贷款、调薪与晋升，以及一整套双语内容。

它想表达的事情很简单，也足够讽刺：

> 一个简历造假的人，被公司雇来抓简历造假。
> 他比谁都清楚简历上的话能有多假 —— 因为他自己那份也是假的。

全程第一人称叙述，没有战斗，没有抽卡演出。玩家每天面对的就是**两份简历、六个能力值、一个还不完的债**，以及"要不要赌一把"的念头。

这一版还刻意去掉了"UI 味"：

- 用**牛皮纸、杜邦纸、手写红笔圈、做旧印章**这些真实的纸面材质，而不是一套通用的扁平组件；
- 关键操作都配了**纸声与笔声**（拆档案袋、翻简历、笔尖划纸、盖章、撒钱）；
- 今日简报做成**浏览器窗口**，能力值做成**人事档案**，推送成功会**盖一枚骑缝章**。

---

## 游戏截图

| 开始界面（印刷海报） | 今日简报（浏览器窗口） |
| :---: | :---: |
| ![开始界面](screenshots/01-menu-zh-locked.png) | ![今日简报](screenshots/06-day-entry.png) |

| 简历筛选（红笔圈出造假） | 推送成功（骑缝章） |
| :---: | :---: |
| ![简历筛选](screenshots/20-recruiting-serif-peek.png) | ![推送成功](screenshots/22-result-success-stamp.png) |

| 状态面板（财务夹 / 能力档案） | 设置（齿轮） |
| :---: | :---: |
| ![状态面板](screenshots/07-status-energy-cells.png) | ![设置](screenshots/73-settings.png) |

| 开场动画结束（游戏开始了） | 用户须知（含项目说明） |
| :---: | :---: |
| ![开场](screenshots/70-opening-screen.png) | ![用户须知](screenshots/72-terms-with-project.png) |

> 截图均为 Pixel 尺寸（1080×2400）设备渲染，非设计稿。

---

## 玩法概述

### 每日循环

```
        ┌────────────────────────────────────────────┐
        │  今日简报：岗位需求 / 两位候选人 / 保底剩余  │
        └───────────────────┬────────────────────────┘
                            ▼
        ┌────────────────────────────────────────────┐
        │  看两份简历 → 用红笔圈出你认为造假的部分     │
        │  （只能标记 1 项；标记正确会提高推送成功率）  │
        └───────────────────┬────────────────────────┘
                            ▼
        ┌────────────────────────────────────────────┐
        │  推送其中一份：概率判定 → 录用 / 未录用      │
        │  结果影响：信任、连续失败、累计成功、提成     │
        └───────────────────┬────────────────────────┘
                            ▼
        ┌────────────────────────────────────────────┐
        │  月末：发工资 → 晋升/涨薪 → 还款 → 计息      │
        │  技能成长：健康 / 多巴胺 / 英语 三选一 +1     │
        └───────────────────┬────────────────────────┘
                            ▼
        下一工作日（共 252 天，直到还清债务或迎来结局）
```

### 核心矛盾

- **你要还 60 万**，月薪只有 6000，利息每年还会滚；
- **工作能力越高，越容易看穿简历**，但能力要靠成功推送慢慢攒；
- **信任是双刃剑**：连续失败会掉信任，信任掉到负数立刻完蛋；
- **造假的人不止候选人**：你自己的档案一旦被查，就是另一种结局。

---

## 系统详解

### 六项能力值

| 属性 | 初始值 | 作用 |
| --- | :---: | --- |
| ⚡ 工作能力 | 1 | 决定"审阅揭示"等级（看到多少线索），并决定保底节奏 |
| 🛡 信任 | 3 | 公司对你的信任；< 0 立即触发结局；≥10 章末永久涨薪 +2000 |
| ✨ 待用运气 | 0 | 主动启用后提升推送成功率（每点 +1 个百分点，最多 10 点） |
| ❤️ 健康 | 5 | 冬季感冒会扣 5 点；见底触发健康结局 |
| 💧 多巴胺 | 5 | 长期低迷会累积"低多巴胺月份"，满 3 个月触发结局 |
| 🌐 英语 | 2 | 2019 年 6 月的"外派机会"判定条件之一 |

### 审阅揭示等级（工作能力）

| 工作能力 | 你能看到什么 |
| :---: | --- |
| ≤ 20 | 不显示任何造假提示，只能自己核对资料 |
| 21 – 30 | 提示"哪个字段需要复核" |
| 31 – 40 | 追加"造假类型"与"唯一一句假话" |
| ≥ 41 | 追加"真实情况"与"判定依据" |

### 保底与成功奖励

- 工作能力达到 **20 / 30 / 50** 时，分别每第 **5 / 4 / 3** 次提交必成功（只取最高档，跨月保留）。
- 普通成功率：`min(95%, 基础成功率 + 标记正确 +15% + 启用运气点数×1%)`。
- 累计成功 **3 / 6 / 9 / …** 次时，可当场选择：**工作能力 +1** 或 **信任 +1**。

### 连续失败

- 第 2 次连续失败：信任 −1；
- 第 4 次及以后每逢偶数次失败：信任 −2；
- 成功即清零连续计数。

### 竞猜（可跳过）

- 每场一次机会，最低 500 元；第 n 次有效下注上限为 `5000 × 1.3^(n−1)`，并与"当前月薪 ×3"取较小值；
- 赔率 `1.9 + 0.1 × 历史运气峰值`（含本金）；
- 猜中：返还本金 × 赔率；猜错：返还 0，待用运气 +1（上限 10）；
- 每兑现 5 次：多巴胺 +1；
- 每场左右选项在开局时打乱并持久化，结算按稳定 ID，不按左右位置。

### 财务

- 月薪 = `6000 + 累计涨薪 + 累计晋升`；
- 章末信任 ≥10：永久 +2000；累计成功 50 / 100 / 150 首次分别 +3000 / +4000 / +5000；
- 涨薪次月生效；年末奖金 = 当年月薪 ×3；
- 利息：2016 年 **9%**，2017 年起 **18%**（按还款后债务计算，HALF_UP 到分）；
- **破产条件**：债务 > 60 万，或债务 > 0 且现金 ≤ 0。

### 固定事件与生涯

- **章节 2 首工作日**：当天推送必成功，额外信任 +5；
- **章节 4 首工作日**：上司离职，信任重置为 3（已涨工资保留）；
- **2019 年 6 月**：检查工作能力 ≥20、英语 ≥10、信任 ≥10，符合则触发外派结局线；
- **2019 年 12 月第二工作日**：感冒，健康 −5，扣后 <2 立即死亡；
- **聘用者生涯**：约 10% 在入职半年内离职；在职满 126 个工作日有 30% 概率晋升（最多 2 次）；每离职一人信任 −1，每晋升一次信任 +1。

### 八个结局（11 套正文映射）

| 结局 ID | 标题 |
| --- | --- |
| `overseas_repaid` | 远赴重洋 · 人生逆袭 |
| `debt_free_restart` | 一身轻松 · 苦涩重启 |
| `overseas_indebted` | 凭空消失 · 逍遥法外 |
| `bankruptcy` | 深渊滚雪球 · 赌徒末路 |
| `indebted_layoff` | 时代一粒灰 · 困顿底层 |
| `health_death` | 时空交错 · 时代尘埃 |
| `low_dopamine` | 烂命一条 |
| `exposed` | 露出马脚 |

> 优先级：低多巴胺 > 破产 > 健康死亡 > 第七章结束 > 身份暴露 > 外派。

---

## 表现与美术

这一版的重点是**降低"AI 味很浓的扁平化"**，所以大量 UI 元素做成了有材质、有手作痕迹的东西：

| 元素 | 实现 |
| --- | --- |
| 牛皮纸 / 杜邦纸 / 颗粒 | `assets/textures/*.png`，平铺绘制（`ImageShader` + `TileMode.Repeated`） |
| 手写红笔圈 | `assets/ink/circle_1..5.png`，5 种手绘抖动，**每次随机取一枚**，从左到右揭开 |
| 做旧"推送成功"印章 | `assets/stamps/stamp_pushed_1..5.png`，随机磨损 + 落章角度 **0–360° 随机**，**骑缝**压在弹窗与背景之间 |
| 开场独白 | 自下而上滚动、画面压暗；**长按 6 倍速**；结束后居中大字距显示"游戏开始了" |
| 今日简报 | 白色**浏览器窗口**（地址栏 + 三色圆点 + 状态栏），并压住背景暗纹 |
| 简历卡片 | 白色简历纸 + 投影 + 硬描边；卡头卡其色带，正文白色区分 |
| 金额数字 | 千分位逗号 + **美钞墨绿** + 等宽数字（与普通数值区分） |
| 状态面板 | 方案 B 分区：**财务夹**（还债进度）+ **能力档案**（比例条 + 阈值刻度） |
| 音效 | 53 条：简历确认、竞猜、结局、拆档案袋、翻页、笔尖、盖章、撒钱；全局音量 0.55 |

**字体**：中文思源黑体 / 思源宋体，英文 **Inter**（正文可读性）与 Space Grotesk（标题），结局用 Cormorant Garamond，金额用等宽 JetBrains Mono。

**双语**：全部界面文案与内容包均为中文 / 英文两套（340 个文案 key，内容包 `month1.json` / `month1.en.json`），英文有专门的布局扫描测试防止溢出。

---

## 技术栈

| 项 | 版本 |
| --- | --- |
| 语言 | Kotlin **2.1.10** |
| UI | Jetpack Compose（BOM **2025.12.00**，material3 **1.4.0**） |
| 构建 | Android Gradle Plugin **9.3.2** · Gradle **9.5.0** |
| JDK | 17（`sourceCompatibility/targetCompatibility = 17`） |
| compileSdk / minSdk / targetSdk | **37 / 24 / 37** |
| 架构 | 单 Activity + Compose，`:core`（纯 Kotlin）+ `:app` |
| 序列化 | kotlinx.serialization JSON |
| 异步 | kotlinx.coroutines（`StateFlow` + `Mutex` 串行化命令） |
| 存档 | DataStore Preferences + JSON 存档槽 |
| 时间 | kotlinx-datetime |

**设计原则**：规则引擎是纯 Kotlin、无 Android 依赖，因此所有玩法规则都能在 JVM 上跑单测与 18,000 局全流程模拟。

---

## 工程架构

### 模块划分

```
:core  —— 纯 Kotlin，不依赖 Android
  engine/     GameEngine（命令 → 新状态）、保底/概率、财务预览、生涯掷点
  model/      GameState、Command、Phase、候选人/内容模型
  i18n/       340 个 Key + 中英 Strings
  money/      Money 值类（分单位、HALF_UP、千分位格式化/解析）
  random/     SplitMix64 可重放随机源（存档里保存种子与状态）
  content/    内容包加载与校验（manifest + SHA-256）

:app   —— Android 表现层
  ui/         home / menu / workbench / dossier / news / ending / components / theme
  presentation/ GameViewModel（唯一入口，串行 dispatch）
  data/       save（两个存档槽 + 迁移）、settings（语言/音效）、content（加载）
  audio/      AudioEvent → SoundCatalog → AudioPlayer 三层
  di/         AppContainer（手写依赖注入）
```

### 数据流

```
Compose 点击
   → GameViewModel.dispatch(command)        // Mutex 串行，防连点
   → GameEngine.apply(state, command)       // 纯函数：校验 + 计算新状态
   → SaveRepository.write(newState)         // 先落盘，成功后再发布 UI
   → AppUiState / StateFlow                 // 界面重组
   → GameAudio.play(AudioEvent)             // 音效是业务事实的副作用
```

**关键约定**：先存档、后展示。写盘失败时保留旧状态并弹重试横幅，避免"UI 显示成功但存档没写进去"。

### 状态机

```
Opening → DayEntry → Recruiting → SuccessReward（如需）
        → MonthIncome → Repayment → InterestCheck
        → MonthlySkill → GrowthCheck → FinalCheck / 下一日
```

进入 `Ended` 后状态冻结：不兑现未到期竞猜、不补发工资或技能。

### 目录树（节选）

```
.
├── android/
│   ├── core/src/main/kotlin/com/example/hrrepayment/core/
│   │   ├── engine/  model/  i18n/  money/  random/  content/
│   │   └── ...
│   ├── app/src/main/java/com/example/hrrepayment/
│   │   ├── ui/  presentation/  data/  audio/  di/
│   │   └── ...
│   ├── app/src/main/assets/
│   │   ├── content/   month1.json / month1.en.json / betting*.json / legacy-v1.json
│   │   ├── audio/     53 条 wav
│   │   ├── textures/  kraft / tyvek / grain
│   │   ├── ink/       circle_1..5.png
│   │   ├── stamps/    stamp_pushed(_1..5).png
│   │   ├── brand/     cityu_dongguan.png
│   │   ├── avatar/    22 张候选人立绘
│   │   └── resumes/   简历图标
│   ├── app/src/main/res/font/   8 个字体家族、20 个 TTF
│   └── tools/                    素材生成脚本（纹理 / 红笔圈 / 印章 / 音效）
├── docs/        项目书、技术文档、开发日志、每轮确认内容、代码库审查报告、设计提案
├── screenshots/ 8 张设备渲染截图
└── 还债的人力资源官-v1.3.3.apk
```

---

## 内容与素材规模

| 项 | 规模 |
| --- | --- |
| 时间跨度 | 2016-07 → 2019-12，42 个月、**252 个工作日** |
| 简历 | **504 份**（每日 2 份），中英各一套 |
| 新闻 | 每日 2 条，含竞猜市场 |
| 结局 | **8 个 ID / 11 套正文映射** |
| 文案 key | **340** 个（中英双语） |
| 音效 | **53 条** WAV（16-bit / 22.05 kHz / 单声道） |
| 字体 | **8 个字体家族 / 20 个 TTF**（约 6.4 MB） |
| 内容包 | 中文 1.7 MB + 英文 1.9 MB + 竞猜 0.4 MB |
| 安装包 | 约 **16.8 MB**（v1.3.3，正式签名） |

**所有美术素材都是程序化生成的**（`tools/gen_*.py`）：牛皮纸、杜邦纸、颗粒、5 种手写红笔圈、做旧印章、以及全部音效。没有使用任何来源不明的外部素材，可在 `tools/` 里直接复现。

---

## 存档与兼容

- 采用 **DataStore Preferences + JSON 存档**，共 **2 个存档槽**；
- 存档结构 `saveSchemaVersion = 3`，包含随机种子与随机状态，因此**读档后概率可重放**；
- 内置 `legacy-v1.json` **旧存档迁移**与 `SaveRecovery` 损坏恢复流程；
- 版本号、规则版本、内容哈希都会写入存档并做校验，内容包不匹配会给出明确提示而不是静默崩溃。

---

## 构建与测试

### 环境

- JDK **17**
- Android SDK Platform **37**（compileSdk 37）
- 本机可用 Gradle Wrapper，无需预装 Gradle

### 常用命令

```bash
cd android

./gradlew :app:assembleDebug          # 构建调试包
./gradlew test lintDebug              # 单元测试 + Lint
./gradlew :app:assembleRelease        # 正式包（需自备 keystore，见下）
./gradlew :app:connectedDebugAndroidTest   # 设备测试（需模拟器/真机）
```

### 正式包签名

仓库**不包含**签名密钥。请自己在 `android/keystore/` 放一个 keystore，并在 `app/build.gradle.kts` 的 `signingConfigs.release` 中配置路径与口令；未配置时只构建 debug 包。

### 测试现状（v1.3.3 提交）

| 类别 | 数量 | 结果 |
| --- | ---: | :---: |
| `:core` 单元测试 | 147 | ✅ 全通过 |
| `:app` JVM 测试 | 44 | ✅ 全通过 |
| 设备端测试（API 37.1 模拟器） | 49 | ✅ 全通过 |
| Lint | — | ✅ 0 issues |

值得一提的几个测试：

- **全流程模拟**：18 种策略 × 1,000 个随机种子 = **18,000 局**完整通关模拟，验证 8 个结局都能从正常开局走到；
- **命令重放一致性**：在每一个命令后做存档/读档，验证状态完全一致；
- **英文布局扫描**：自动检查英文界面是否存在溢出/截断；
- **截图回归**：`PreviewScreenshotTest` 渲染 17 个关键界面并落盘截图，用于人工比对。

---

## 文档索引

| 文档 | 内容 |
| --- | --- |
| [项目书](docs/项目书_框架与已定设定.md) | 世界观、角色、剧情正文、结局文案、已定设定 |
| [技术文档](docs/技术文档.md) | 规则契约、状态模型、UI 合同、素材流水线、测试门槛 |
| [开发日志](docs/开发日志.md) | 每一轮改动的原因、实现与验证记录 |
| [每轮确认内容](docs/每轮确认内容.md) | 与作者逐轮确认的定稿清单（含被否掉的方案） |
| [代码库审查报告](docs/代码库审查报告_2026-11-02.md) | 架构/质量审查与风险清单 |
| [团队组合效应设计提案](docs/团队组合效应_设计提案.md) | 已评估但未实现的玩法提案 |

---

## 已知限制

- **音效是程序化合成的占位音**，不是真实录音；替换只需换掉 `assets/audio/` 里的文件。
- **英文文案**为机翻初稿 + 人工改写，个别句子的语感仍可打磨。
- **未适配深色模式与大字体**（这是刻意取舍：UI 有大量纸面材质，深色会破坏整体观感）。
- **只在一台 API 37.1 模拟器上做设备测试**；Android 7.0（minSdk 24）真机尚未验证。
- 规则里有几处"作者定"的取舍（如竞猜可跳过、无生活固定开支），可能在后续版本调整。

---

## 后续计划

- [ ] 真实录音替换占位音效
- [ ] 英文文案二次润色（母语者审校）
- [ ] 深色模式与可访问性（大字体）方案
- [ ] 更多月份/章节内容扩展
- [ ] 存档云同步（可选）

---

## 许可与致谢

- **代码**：MIT License（见 [LICENSE](LICENSE)）。
- **游戏文本与剧本**：© 2026 雷声炀，仅用于课程展示与学习交流。
- **字体**：Inter、Noto Sans SC / Noto Serif CJK、JetBrains Mono、Cormorant Garamond、Space Grotesk、Source Serif —— 均为 SIL Open Font License，可自由随应用分发。
- **字体与贴图之外的素材**：全部由 `android/tools/` 下的 Python 脚本程序化生成，无第三方版权素材。
- 本作中的公司、人物、事件均为虚构，与真实企业或个人无关。

<div align="center">

**EE5415 · City University of Hong Kong (Dongguan)**
Made with Kotlin & Jetpack Compose

</div>
