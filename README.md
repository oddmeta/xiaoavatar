# XiaoAvatar · 会讲 PPT 的数字人

> 上传一个 PPT，或把一份文档变成 PPT，数字人就能在指定时长内把它讲完。

一直在想给 OddTTS 项目做一下实际一点的应用，但是一直停留在想，然后上周周末跟EasyDarwin的蔡总一起聊了一下，他建议我可以把我几年前做的数字人重新捡起来。于是，XiaoAvatar 来了。

XiaoAvatar 是一个集 **数字人实时互动、数字人直播、PPT 讲解** 于一体的项目：基于 Django 提供 Web 管理台，基于 aiohttp 媒体引擎完成数字人渲染、TTS 驱动、虚拟摄像头 / WebRTC 输出。

<div align="center">

<p>
  <a href="https://github.com/oddmeta/xiaoavatar" target="_blank">⭐ GitHub</a> ·
  <a href="https://www.oddmeta.net" target="_blank">🏠 官方网站</a> ·
  <a href="https://oddmeta.net/docs/xiaoavatar/README.html" target="_blank">📖 文档中心</a>
</p>

<p>
  <a href="https://www.python.org/downloads/"><img src="https://img.shields.io/badge/python-3.12+-blue.svg" alt="Python 3.12+"></a>
  <a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT"></a>
  <a href="https://github.com/oddmeta/xiaoavatar"><img src="https://img.shields.io/github/stars/oddmeta/xiaoavatar?style=flat-square&color=orange" alt="GitHub Stars"></a>
</p>

<p>
  <a href="https://oddmeta.net/docs/xiaoavatar/README.en.html">English</a> <a href="https://oddmeta.net/docs/xiaoavatar/README.chs.html">中文</a>
</p>

</div>

---

## 目录

- [功能概览](#功能概览)
- [PPT 讲解功能（重点）](#ppt-讲解功能重点)
  - [它解决什么问题](#它解决什么问题)
  - [完整链路](#完整链路)
  - [一、素材准备](#一素材准备)
  - [二、讲稿生成](#二讲稿生成)
  - [三、讲解运行](#三讲解运行)
  - [四、离线导出视频](#四离线导出视频)
  - [五、操作演示](#五操作演示)
  - [六、技术架构与关键接口](#六技术架构与关键接口)
  - [七、相关配置默认值](#七相关配置默认值)
- [快速开始](#快速开始)
- [模型下载](#模型下载)
- [代码目录结构说明](#代码目录结构说明)
- [待办 / 待优化项](#待办--待优化项)

---

## 功能概览

| 模块 | 说明 |
| --- | --- |
| 实时互动 | 数字人对话，支持 LLM + TTS + ASR + 知识库检索、动作编排 |
| 数字人直播 | 接入 B 站 / 抖音弹幕，自动回复互动、推流 |
| **PPT 讲解** | **上传 / 生成 PPT → 按目标时长生成讲稿 → 数字人虚拟摄像头讲解 → 可导出 MP4** |
| 角色订制 | 照片 / 视频生成数字人素材，含动作编排生成 |
| 音色模仿 | 声音克隆与音色管理 |
| 知识库 | 多格式文档解析、检索增强，可关联数字人 |
| 背景图管理 | 数字人背景替换 |
| SKILL 管理 | 安装 / 管理技能，其中 PPT 类 Skill 可用于文档生成 PPT |

---

## PPT 讲解功能（重点）

### 它解决什么问题

传统做法是「人对着 PPT 讲 + 录屏剪辑」，耗时且需要真人出镜。
PPT 讲解功能把这件事做成一条自动化流水线：

1. 把一份 **PPT（或任意文档）** 交给系统；
2. 设定 **目标时长**（例如 5 分钟）；
3. 选一个数字人，点「开始讲解」；
4. 数字人自动逐页讲解，画面为 **PPT 全屏 + 右下角数字人画中画 + 右上角倒计时**，并可实时出现在 OBS 虚拟摄像头中，或导出一段 MP4 视频。

整个讲解过程 **按时长自动收敛**：内容多了会压缩甚至跳过低优先级页面，内容少了会补充 Q&A 互动环节。

### 完整链路

```
上传 .pptx/.pdf ─┐
                ├─▶ 解析：提取文本/备注 + 逐页渲图 + 自动标注优先级
文档生成 PPT ───┘
        │
        ▼
按目标时长预算字数 ─▶ LLM 生成口语化讲稿（含开场导读 / 结束致谢 / 可选 Q&A）
        │
        ▼
开始讲解：引擎合成画面（PPT + 画中画 + 倒计时）+ 逐页 TTS 播报 + 自适应语速
        │
        ├─▶ MJPEG 预览 & 控制台（暂停/继续/上一页/下一页/停止）
        ├─▶ OBS Virtual Camera 实时输出（可叠加到直播/会议）
        └─▶ 离线导出 MP4（后台渲染，不占用虚拟摄像头）
```

### 一、素材准备

**两种来源：**

- **上传 PPT**：支持 `.pptx` / `.pdf`，解析后自动生成逐页预览图。
- **文档生成 PPT**：上传 `docx / doc / md / txt / pdf`，由 LLM 生成大纲与文案并自动排版，可直接进入讲解。
  - **生成方式**（弹窗内选择，失败会自动回退脚本直出）：
    - **脚本直出（默认）**：python-pptx 版式生成，稳定快速、无额外依赖；
    - **guizang-ppt-skill**：生成横向翻页网页 PPT（单 HTML 文件，含 WebGL 背景、演讲者视图、观众屏同步、讲稿备注、章节幕封、数据大字报、图片网格等模板），「电子杂志 × 电子墨水」风格；
    - **dashi-ppt**：Dashi PPT 基于预置视觉主题组合页面，生成可离线打开、可在浏览器编辑的 HTML 演示，支持导出 PPTX / PDF；
    - **md2pptx**：Markdown 转 PowerPoint；
    - 以及 **SKILL 管理** 中安装的其它 PPT 类 Skill。
  - **设计主题**：随生成方式切换，如歸藏杂志风的「墨水经典 / 靛蓝瓷 / 森林墨 / 牛皮纸 / 沙丘」，Dashi 提供 12 套主题。
  - **页数控制**：可设置最多页数（默认 10，范围 3–30）。

**解析流程：**

- 逐页提取文本框、表格与 **演讲者备注**；
- 使用 LibreOffice headless 转 PDF，再用 PyMuPDF 逐页渲染为 **1280×720 PNG** 页面图；
- 无 LibreOffice 时自动降级：按统一模板（标题 + 要点）用 PIL 重绘页面图；
- 由 LLM 对每页做标注：**优先级 1–9**（9 最重要，首尾页默认 7–8）、**可跳过**开关、**核心要点 / 可选要点**；这些标注用于讲稿生成与内容超出时自动跳页，详情页可人工修改并「保存标注」。

### 二、讲稿生成

- **字数预算**：在详情页设定 **目标讲解时长（秒）** 与 **基准语速（字/秒，默认 4.0）**，`目标时长 × 语速` 得到总字数预算，再按各页权重分配到每一页（详情页展示预计时长、总字数与「含开场导读 / 含结束致谢 / 已标注可跳 N 页」等状态）。
- **LLM 讲稿**：生成自然、口语化、承上启下的逐页讲解稿（单页字数控制在预算 ±20% 内）；LLM 不可用时按句边界切分提取文本兜底。
- **固定结构**：自动加入 **开场导读**（主题 / 目标受众 / 预计收获）与 **结束致谢**（结尾自然出现「再见」与「Thank you」）。
- **内容不足 → Q&A 互动**：若讲稿预计时长明显短于目标时长，自动追加互动问答段（通用话术模板 + LLM 生成的问题），并生成一张虚拟「互动问答」页面图 `qa.png` 放在末尾；每条问答之间带静默停顿，给听众思考时间。
- **内容远超 → 智能裁剪 / 跳页**：依据可跳过标注压缩可省略细节；若仍放不下，按优先级把低优先级整页标记为「可跳过」（讲稿段落显示「可跳过 · P7」等标签），讲解时自动跳过或由人工在详情页调整。
- 讲稿生成后可在详情页 **逐段编辑并保存修改**，或重新生成。

### 三、讲解运行

- **画面合成**（`engine/presentation/compositor.py`）：
  - 画布默认 1280×720，PPT 按 contain 等比缩放居中，深色底；
  - 数字人画中画默认宽 320、圆角描边，贴合右下角；
  - 右上角 **倒计时角标**：剩余不足 60 秒变琥珀色，超时显示红色「超时 mm:ss」，暂停时显示「已暂停」。
- **逐页播报**（`logic/presentation/presenter.py`）：
  - 每页通过 TTS 下发讲稿，依据引擎播报状态判定本页讲完（未检测到发声则超时兜底）后自动切下一页；
  - **自适应语速**：每页结束后根据「已耗时 vs 剩余字数与剩余时间」重算下一页语速，限幅在基准语速的 0.85～1.2 倍、单页最大变化 ±0.08，向目标时长收敛；无法追回时以最高语速讲完并提示超时；
  - **自动跳页**：内容超出时按优先级从低到高跳过标记为可跳过的页面；
  - **Q&A 环节**：剩余时间达到阈值时切换到问答页，按模板播报并静默停顿，直至时间耗尽或讲完。
- **讲解控制台**：MJPEG 画面预览（与 OBS 虚拟摄像头同源，仅画面不含声音）+ **实时状态**（剩余时间、目标/已讲、当前段落/总段数、当前语速/基准语速、节奏倍率、Q&A 阶段、已跳过页面）+ **逐页讲解记录**（字数、实际耗时、语速、剩余时间、状态）；按钮支持 **上一页、暂停/继续、下一页、停止讲解**（暂停在当前页讲完后生效，倒计时冻结、角标显示「已暂停」）。
- **输出方式**：默认虚拟摄像头输出（OBS 采集 OBS Virtual Camera 画面 + 虚拟声卡 / 系统音频），WebRTC / RTMP 推流可后续扩展。

### 四、离线导出视频

- 在详情页「开始讲解」卡片中点击 **导出视频（MP4）**（列表页的「导出视频」按钮会跳转到详情页导出记录区）：按所选讲稿与高级参数在后台离线渲染，写出带音轨的 MP4，**不占用虚拟摄像头**；
- 渲染为实时节奏，导出耗时约等于视频时长，支持进度查询、取消、预览、下载、删除；
- 详情页下方同时展示 **导出记录**（创建时间 / 数字人 / 状态 / 进度 / 时长 / 大小 / 操作）与 **讲解记录**（开始时间 / 数字人 / 状态 / 目标 / 已讲 / 操作「控制台」）。

### 五、操作演示

#### Step 1 · 文档生成 PPT

在「PPT讲解」页点击「文档生成 PPT」：选择文档，填写标题与最多页数，选择生成方式（脚本直出 / guizang-ppt-skill / dashi-ppt / md2pptx 等）与设计主题，点击「生成 PPT」。

![文档生成 PPT](docs/presentation/step1-generate-ppt-from-a-document.png)

#### Step 2 · 检查幻灯片与可跳过标注

解析完成后进入详情页：每页展示预览图、优先级（1–9，9 最重要，首尾页默认 7–8）、「可跳过」开关以及核心要点 / 可选要点，可人工调整后「保存标注」；顶部支持「重新生成」与「删除素材」。

![幻灯片与可跳过标注](docs/presentation/step2-generated-ppt-preview.png)

#### Step 3 · 生成并编辑讲稿

设定「目标讲解时长（秒）」与「基准语速（字/秒）」，点击「生成讲稿」。讲稿包含开场导读、逐页正文与结束致谢；内容不足会追加 Q&A 互动段，远超会标注可跳页。每段讲稿均可直接编辑并「保存讲稿修改」。

![生成讲稿](docs/presentation/step3-generate-speech-draft-automaticly.png)

#### Step 4 · 开始讲解 / 导出视频

选择数字人与讲稿后：

- **开始讲解（虚拟摄像头）**：实时输出到 OBS 虚拟摄像头（PPT 主画面 + 右下角数字人画中画 + 右上角目标时长倒计时），结束后自动释放摄像头；
- **导出视频（MP4）**：后台离线渲染带音轨 MP4（实时节奏，耗时约等于视频时长，不占用虚拟摄像头），完成后在「导出记录」中预览 / 下载 / 删除；
- 「高级参数」默认取自系统设置「PPT讲解」；下方「讲解记录」展示目标/已讲时长，可进入控制台。

![开始讲解与导出](docs/presentation/step4-speech-operations.png)

#### Step 5 · 讲解控制台

控制台左侧为画面预览（与 OBS 虚拟摄像头同源）：PPT 主画面 + 右下角数字人画中画 + 右上角「剩余 mm:ss」倒计时；右侧为实时状态（剩余时间、目标/已讲、当前段落/总段数、当前语速/基准语速、节奏倍率、Q&A 阶段、已跳过页面）；右上角提供「上一页 / 暂停 / 下一页 / 停止讲解」。

![讲解控制台](docs/presentation/step5-speech-dashboard.png)

#### Step 6 · 逐页讲解记录

每讲完一页都会记录字数、实际耗时、语速与剩余时间，可看到自适应语速随进度收敛（如 1.00x → 0.92x → … → 0.85x），倒计时同步递减。

![逐页讲解记录](docs/presentation/step6-record-of-the-ppt-explanation.png)

> OBS 配置：添加「视频采集设备」并选择 XiaoAvatar 虚拟摄像头即可获取讲解画面；音频来源选虚拟声卡或系统音频采集。如需 PPT 高保真还原版式，请安装 LibreOffice（缺失会自动降级为模板重绘）；基于 Skill 的文档生成 PPT 使用 Playwright 截图（`requirements.txt` 已包含，优先复用本机 Chrome / Edge）。

### 六、技术架构与关键接口

| 层次 | 位置 | 职责 |
| --- | --- | --- |
| Web 应用 | `apps/presentation/` | 素材 / 讲稿 / 场次 / 导出模型，上传解析、讲稿生成、渲染与控制台视图 |
| 文档转 PPT | `apps/presentation/services/doc_to_ppt.py`、`services/deck/` | 文档提取 → LLM 大纲 → 生成 `.pptx`，多生成方式与主题 |
| 讲稿生成 | `apps/presentation/services/script.py`、`qa_templates.py`、`intro_page.py` | 字数预算、LLM 讲稿、开场导读 / 结束致谢、Q&A 与跳页标注 |
| 页面渲图 | `apps/presentation/services/render.py` | 提取文本、LibreOffice + PyMuPDF 渲图、降级重绘 |
| 画面合成 | `engine/presentation/compositor.py` | PPT 主画面 + 数字人画中画 + 倒计时角标 |
| 讲解编排 | `logic/presentation/presenter.py`、`manager.py` | 逐页播报、自适应语速、跳页、Q&A、控制队列 |
| 引擎路由 | `router/presentation_routes.py` | `/api/presentation/start`、`/control`、`/status` |
| 离线导出 | 引擎 `streaming: 'file'` + ffmpeg | 后台渲染 MP4 |

**引擎 HTTP 接口：**

- `POST /api/presentation/start`：创建虚拟摄像头（或文件）会话并启动讲解编排器；
- `POST /api/presentation/control`：`pause | resume | next | prev | stop`；
- `GET /api/presentation/status`：返回当前页、倒计时、实时语速、每页记录、跳页与 Q&A 标记。

**数据模型：** `Presentation`（素材）、`PresentationSlide`（幻灯片与标注）、`PresentationScript`（讲稿段落）、`PresentationSession`（讲解场次）、`PresentationExport`（导出视频）。

### 七、相关配置默认值

系统设置页提供 **「PPT讲解」** Tab（对应 `config.yaml` 的 `presentation:` 段），主要默认值：

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| 画布宽 / 高 | 1280 × 720 | 合成输出分辨率 |
| 画中画宽度 / 边距 | 320 / 24 | 数字人右下角贴图 |
| 语速（字/秒） | 4.0 | 讲稿字数预算基准 |
| 语速下限 / 上限（相对倍率） | 0.85 / 1.2 | 自适应语速限幅 |
| 播报空闲判定 | 1.2 秒 | 翻页时机 |
| Q&A 最短时长 | 15 秒 | 剩余时间达到该值才进入 Q&A |
| Q&A 停顿时长 | 6 秒 | 每条互动之间的静默等待 |
| 自动跳页 | 开启 | 内容超出时跳过低优先级可跳页 |

---

## 快速开始

### 环境要求

- Python 3.10+（推荐 3.12），Windows 或 Linux
- NVIDIA 显卡 + 驱动（CUDA 13 构建的 PyTorch）
- 外部依赖：
  - `ffmpeg`（需在 PATH 中）
  - LibreOffice（可选，用于上传 PPT 的高保真渲图；缺失自动降级为模板重绘）
  - Playwright（已列入 `requirements.txt`，基于 Skill 的文档生成 PPT 截图时优先复用本机 Chrome / Edge）
  - OBS Virtual Camera + 虚拟声卡（实时虚拟摄像头输出时使用）
  - Node.js 18+（仅抖音弹幕采集需要）

### 安装与启动

```bash
# 1. 安装依赖（务必按 requirements.txt 中的说明，torch 需 cu130 构建）
pip install -r requirements.txt

# 2. 复制并编辑配置
copy config.yaml.example config.yaml    # Windows
cp config.yaml.example config.yaml      # Linux

# 3. 初始化数据库
python manage.py migrate

# 4. 一键启动 Django（9080）与媒体引擎（9081）
python start_all.py
```

启动后访问 `http://127.0.0.1:9080/`。

> 仅启动服务而不自动打开浏览器：`python start_all.py --no-browser`

---

## 模型下载

本项目所需模型统一放置在 ModelScope，可到以下地址下载：
https://modelscope.cn/organization/oddmeta?tab=model

- musetalkV15: https://modelscope.cn/models/oddmeta/musetalkV15
- whisper: https://modelscope.cn/models/oddmeta/whisper
- face-parse-bisent: https://modelscope.cn/models/oddmeta/face-parse-bisent
- s3fd（人脸检测，保存为 models/s3fd/s3fd.pth）: https://www.adrianbulat.com/downloads/python-fan/s3fd-619a316812.pth
- sd-vae: https://modelscope.cn/models/oddmeta/sd-vae
- dwpose: https://modelscope.cn/models/oddmeta/dwpose
- liveportrait（动作编排头部动作生成；源码与权重放 models/liveportrait，权重可用 `python -m engine.choreography download` 下载）: https://modelscope.cn/models/KwaiVGI/LivePortrait

---

## 代码目录结构说明

- 媒体引擎代码统一在 `engine/` 下：`engine/utils/`（日志、路径、注册表等公共工具）、`engine/audio_features/`（Whisper/HuBERT/Mel 音频特征）、`engine/face_detection/`（人脸检测）、`engine/face_parsing/`（人脸解析）、`engine/dwpose/`（姿态配置）、`engine/choreography.py`（动作编排素材生成与对话自动动作）、`engine/presentation/`（PPT 讲解画面合成）、`engine/avatars/`、`engine/streaming/`。
- 原根目录 `utils/` 已迁移至 `engine/utils/`，原 `engine/avatars/audio_features/` 已迁移至 `engine/audio_features/`。若外部脚本使用 `import utils.*`，请改为 `from engine.utils.* import ...`。
- Django 应用位于 `apps/`：
  - `apps/presentation/`：PPT 讲解（模型、视图、讲稿与文档转 PPT 服务）
  - `apps/digitalhumans/`：数字人、配置、聊天 / 开播页、系统设置
  - `apps/livestream/`：直播编排、弹幕平台接入、推流
  - `apps/knowledgebases/`：知识库解析与检索
  - `apps/skills/`：技能安装与驱动（含 PPT 生成 Skill）
  - `apps/media_proxy/`：预览代理等内部接口
- 讲解编排位于 `logic/presentation/`，引擎路由位于 `router/presentation_routes.py`，页面模板位于 `templates/presentation/`（`list.html` / `detail.html` / `console.html`）。
- 功能设计文档见 `docs/presentation/ppt-presenter-design.md`，界面截图见 `docs/presentation/step*.png`。

---

## 待办 / 待优化项

- [ ] **换脸后眨眼、呼吸等轻微动作丢失（待优化）**
  - 现象：视频素材换脸后，原有视频中的眨眼、面部微表情等轻微动作消失，生成的数字人表情偏僵硬。
  - 原因：`engine/avatars/faceswap/inswapper.py` 的贴回掩码覆盖整张人脸（含眼睛），inswapper_128 以 128 分辨率逐帧独立生成且偏向固定睁眼状态，gfpgan 修复还会进一步标准化为睁眼中性表情；wav2lip/musetalk 上半脸保留区依赖换脸后的 `full_imgs`，因此眨眼消失。
  - 待评估方案：先做诊断（无/有 GFPGAN 对比、眨眼看帧统计）；贴回时保留眼部区域动态（软掩码/闭眼帧回贴原帧）；接入 SimSwap 512 / UniFace 等更高保真换脸后端；或引入 LivePortrait 类表情驱动做动作迁移。
- [ ] PPT 讲解的 WebRTC / RTMP 推流输出（当前支持虚拟摄像头与离线导出）
- [ ] Q&A 环节接入 ASR，支持听众真实提问互动
