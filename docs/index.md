# WebRTC 伴随手册

> 在做 **Rephone Security**（相机端 App + flutter-webrtc-server 信令服务）过程中，边做边写的 WebRTC 学习笔记与踩坑记录。
> 读者定位：**WebRTC 小白**，从零开始建立心智模型，再把每个知识点对齐到本项目的真实代码。

---

## 〇、如何使用这本手册

1. **按顺序读**：从 `01` 基础概念开始 → `02` 术语（遇到不懂的词随时回来查）→ `03~05` 概念深化。
   - 进 `03` 前**先读 3.0「分层总纲」**：把"编码 / 封装 / 传输 / 控制"四层分开，后面所有概念才不会串味（RTMP、RTSP、RTP、H.264 常被误当作同一类东西）。
2. **对齐代码**：每章末尾都有「对应本项目」小节，指到 `rephone-security` / `flutter-webrtc-server` 的具体文件，边读边看代码最有效。
3. **深入底层**：想弄清"画面到底怎么从 native 跑到屏幕"、"数据怎么被采出来"、"媒体二进制到底能不能拿到 Dart 里"——直接翻 `08` / `09` 两章（可独立查阅，含大量源码行号；09.10 讲 `addTrack` 是怎么把 track 挂进传输管道的，09.11 讲三条二进制通路的区别）。
   想弄清"**建链时双方到底互发了什么字节、怎么解析、协商不一致会怎样**"——翻 `10` 章（SDP 逐行精读、ICE×SDP、DTLS/SRTP、设备端 libdatachannel 与手机端 flutter_webrtc 双实现对照、12 类协商故障）。
4. **记录问题**：遇到 bug / 疑问，按 `07-问题与坑位记录.md` 的模板追加一条，并在本文「完善进度表」登记。
5. **配套资料**：`04`、`06` 章提到的 `docs/监控端WebRTC信令连通逻辑.md`（连通全链路时序，私有项目文档）——其核心知识已于 2026-11-17 **按主题并入本书**：消息协议→`04` 章 4.1/4.5/4.6，生命周期/心跳/异常路径→`05` 章；原文档保留作一手完整时序参考。

## 一、章节总目录

```text
webrtc-handbook/                      ← 本仓库根目录（电子书站点工程）
├── README.md                 ← 仓库门面：简介 + 电子书链接 + 本地预览方法
├── docs/                     ← 电子书正文源码（Markdown，唯一真源）
│   ├── index.md              ← 首页：总目录 + 使用说明 + 完善进度表
│   ├── 01-WebRTC-基础概念.md  ← 【已填充】是什么、为什么、五大阶段、四大 API
│   ├── 02-WebRTC-术语速查表.md  ← 【基础已填充】遇到不认识的词来这查（含 H.264/265、VP8/9、Annex-B/AVCC、RTSP/RTMP）
│   ├── 03-音视频与媒体基础.md  ← 【已填充 3.0~3.4 / 3.6】分层总纲、编解码、裸码流三种摆放、SDP 协商、RTP 与 RTSP/RTMP 对比、录制链路
│   ├── 04-信令与连接建立.md    ← 【大部分填充】HTTPS/WSS、TURN、ICE、信令协议 9 消息、服务端剖析、报文时间线
│   ├── 05-状态机与生命周期.md  ← 【大部分填充】状态定位方法论、生命周期、心跳重连、bye/leave 异常路径、总图
│   ├── 06-项目代码地图.md      ← 【骨架】两端文件索引 / 调用链 / 关键配置与硬约定
│   ├── 07-问题与坑位记录.md    ← 【骨架+5条】踩坑仓库，随遇随记（P4 编码/发热待实测）
│   ├── 08-媒体流与渲染链路.md  ← 【已填充】穿透 Native：stream/textureId/Surface/音视频消费/释放/截图链路
│   ├── 09-采集端与数据格式约定.md ← 【已填充】采集→编码→RTP/SRTP、格式分层、addTrack 穿透、自研 VideoSink、两端约定清单
│   ├── 10-建链协议精读.md      ← 【已填充】SDP 逐字节/协商算法/ICE×SDP/DTLS/SRTP·FU-A、双端(libdatachannel×flutter_webrtc)对照、12 类协商故障
│   ├── 11-T41摄像头LAN直连实践.md ← 【已填充】设备 HTTP :8080 五端点、双 track 分流、空 iceServers、wtest V11 串口部署/启动、阶段演进
│   └── 12-ICE底层穿透与选路.md  ← 【已填充】iceServers 跨层解析、Trickle ICE 回调桥接、连通性检查/优先级/nomination、媒体发送时机
├── mkdocs.yml                ← 电子书站点配置（MkDocs Material）
├── requirements.txt
└── .github/workflows/pages.yml   ← 推 main 自动构建发布到 GitHub Pages
```

## 二、推荐阅读路线（新手 3 步走）

```mermaid
flowchart LR
    A[01 基础概念] --> B[02 术语速查]
    B --> C[06 项目代码地图]
    C --> D[04 信令与连接建立<br/>+ 配套：连通逻辑全文]
    D --> E[03 媒体基础]
    E --> F[05 状态机与生命周期]
    F --> G[07 边做边记问题]
    G -.问题触发概念补课.-> B
    E -.想看底层实现.-> H[08 媒体流与渲染链路]
    H --> I[09 采集端与数据格式约定]
    D -.想看协议字节与故障.-> J[10 建链协议精读]
    J -.SDP/RTP 基础回炉.-> E
    J -.想知道配置/候选/选路的跨层实现.-> K[12 ICE底层穿透与选路]
    D -.实操：设备不走云端.-> L[11 T41摄像头LAN直连实践]
    L -.空 iceServers 的原因.-> K
```

- 第 1 步：`01` → `02` → `06`，先"知道是什么 + 代码在哪"。
- 第 2 步：`04` → `03`，搞懂"消息怎么传、媒体怎么流"。
- 第 3 步：一直做下去，`07` 是长期生长的仓库。
- **进阶（可随时跳读）**：`08` / `09` 是把 `03` 的"媒体基础"下沉到 Flutter/原生实现的一手记录，排查黑屏、花屏、无声、延迟时最有用。

## 三、完善进度表（每补充一章内容就更新这里）

| 章节 | 状态 | 最近更新 | 下次要补的内容（TODO） |
| --- | --- | --- | --- |
| 01 WebRTC 基础概念 | 🟢 已填充 | 2026-12-13 | 1.7.1 补常见误解问答（iceServers/内网地址/onTrack/渲染/SDP 五大认知坑）|
| 02 术语速查表 | 🟡 基础已填充 | 2026-10-14 | 已补 H.264/AVC、H.265/HEVC、VP8/9/AV1、裸码流、NALU、Annex-B/AVCC、Payload Type、RTSP/RTMP/HLS；随学习追加 |
| 03 音视频与媒体基础 | 🟡 已填充 3.0~3.4 / 3.6 | 2026-11-19 | 3.4 已补齐：3.4.1.1 RTP 定界两层套娃、3.4.2 SR/RR 报文（NTP↔RTP 配对）、3.4.4.1 RTSP 协议本身（地址/OPTIONS+Digest/SETUP→PLAY 发流时机/SDP 里的 H264）、3.4.4.2 RTSP 过云穿透、3.4.6 两路打包器、3.4.7 NetEq、3.4.8 音画同步；3.3.1 补 SDP 通用性与标准格式；3.3.2 补完整真实 SDP 样例指引（指向 10 章 T41 offer）；**待补 3.5.8 音频路由** |
| 04 信令与连接建立 | 🟢 大部分填充 | 2026-11-17 | 已并入信令连通逻辑：4.1 九类消息协议、4.2 Offer/Answer+重协商、4.5 服务端剖析、4.6 报文时间线；待补 glare(4.2)/DTLS-SRTP(4.4) |
| 05 状态机与生命周期 | 🟢 大部分填充 | 2026-11-17 | 已并入：5.1 定位方法论、5.2 生命周期、5.3 心跳重连、5.4 bye/leave 异常路径、5.5 总图；待补 iceConnectionState 实测样例 |
| 06 项目代码地图 | 🟡 骨架+初步索引 | 2026-12-13 | 6.6 补「LogUtils 调试日志定位」（Release 只落盘 w/e、看 logcat、三处日志分工）；其余见文内「待填充清单」 |
| 07 问题与坑位记录 | 🟡 骨架+5 条 | 2026-11-17 | 新增 3.5「信令层四条硬约定」排查套路；P5 已补相机抢占+释放顺序；P4 编码/发热待实测 |
| 08 媒体流与渲染链路 | 🟢 已填充 | 2026-12-13 | 8.3 补「srcObject 如何接帧到 Surface：addSink 订阅 + onFrame 主动绘制/swapBuffers」，澄清 Surface 非自动渲染；可补自建纹理的实践样例 |
| 09 采集端与数据格式约定 | 🟢 已填充 | 2026-12-13 | 9.1.4 补「设备→Source→Track→Stream 三级关系」与视频帧流动链（零拷贝纹理→VideoFrame→VideoSource 分发）；可补 simulcast/BWE 实测数据 |
| 10 建链协议精读 | 🟢 主体已填充 | 2026-12-09 | 10.1.4 补 SDP→onTrack 因果链、msid 多归属正确写法（RFC 8830）、多轨回调单位与 renderer 取轨规则；待补 DTLS 失败日志样例与抓包 |
| 11 T41摄像头LAN直连实践 | 🟢 已填充 | 2026-12-04 | 新章：设备 HTTP :8080 五端点、双 track/msid 分流、空 iceServers、wtest V11 串口部署/启动（已实测）；待补开机自启与阶段二 b1 |
| 12 ICE底层穿透与选路 | 🟢 已填充 | 2026-12-04 | 新章：iceServers 跨层解析、Trickle ICE 回调桥接、checks/pair 优先级/nomination/角色、媒体发送时机与状态映射；待补 `onSelectedCandidatePairChanged` 日志样例 |

图例：🟢 已填充 ｜ 🟡 部分填充 ｜ ⚪ 仅骨架

## 四、写作约定（让后续每个人都能接上）

1. **面向小白**：先比喻、后术语；每讲一个概念尽量给"生活化例子 → 标准定义 → 本项目代码"三段。
2. **来源可溯**：涉及本项目代码一律标注文件路径与行号（若方便），涉及规范标注 RFC。
3. **状态可视**：章节文件顶部放一行状态徽标（参考 README 图例），写完内容记得同步更新上表。
4. **宁缺毋滥**：不懂的先留占位 `TODO:`，不硬写。
5. **问题统一入库**：任何 Bug/疑问一律记到 `07`，不要散落在各处。
6. **第三方库路径简写**：`flutter_webrtc-1.6.x/` 指 `~/.pub-cache/hosted/pub.flutter-io.cn/flutter_webrtc-<版本>/`（08/09 章大量引用，版本升级后需重新核对行号）。
   - pubspec 声明 `flutter_webrtc: ^1.6.0`，**实际解析版本以 `.dart_tool/package_config.json` 为准**（2026-10-15 核对：`flutter_webrtc-1.6.2+hotfix.4`、`dart_webrtc-1.8.1`、`webrtc_interface-1.5.1`）；
   - ⚠️ 1.6.2 起 **iOS/macOS 源码目录已从 `common/darwin/Classes/` 迁到 `ios/flutter_webrtc/Sources/flutter_webrtc/`**，文中 `common/darwin/` 开头的行号在新版本上会失效；
   - 原生 libwebrtc：`io.github.webrtc-sdk:android:150.7871.01`（`android/app/build.gradle:122`），**升级插件时必须同步改**，否则 APK 打进两份 `libwebrtc.so`。

## 五、相关外部资料（常用）

- flutter_webrtc 官方示例：`https://github.com/flutter-webrtc/flutter-webrtc-server`（本项目服务端即源自此）
- Google WebRTC 官方文档：`https://webrtc.org/getting-started/overview`
- MDN WebRTC API：`https://developer.mozilla.org/zh-CN/docs/Web/API/WebRTC_API`
- 信令/TURN 规范背景：RFC 3264 (SDP offer/answer)、RFC 4566 (SDP)、RFC 8445 (ICE)、RFC 5766 (TURN)
- 媒体与编码：RFC 3550 (RTP/RTCP)、RFC 6184 (H.264 over RTP)、RFC 7741 (VP8 over RTP)、RFC 7742 (WebRTC 强制实现的编解码器)、RFC 7874 (音频：Opus/G.711)

## 六、本地预览 / 发布说明（维护者）

本书用 [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) 渲染成电子书网站。**唯一真源仍是本目录的 Markdown 文件**，`site/` 为构建产物、不入库。

```bash
# 首次：建虚拟环境并装依赖
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt

# 本地预览：http://127.0.0.1:8000
.venv/bin/mkdocs serve

# 构建静态站点到 site/
.venv/bin/mkdocs build
```

推送到 GitHub `main` 分支后，`.github/workflows/pages.yml` 会自动构建并发布到 GitHub Pages。注意：章节里提到的 `rephone-security` / `flutter-webrtc-server` 属私有项目代码，仅以"代码位置提示"形式出现，方便对齐自己项目时检索。
