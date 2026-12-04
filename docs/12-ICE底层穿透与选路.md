# 12 ICE 底层穿透与选路：配置怎么下传、候选怎么上报、地址怎么选

> 状态：🟢 已填充（2026-12-04） ｜ 难度：★★★☆☆
> 本章要解决的问题：**前几章讲了 iceServers 要配、候选要交换、DTLS 要握手；但"配置从 Dart 怎么传到原生""候选产生后怎么通知对端""几对候选同时可用时到底选哪条路、何时开始发数据"这三件事没讲透。本章补这座桥。**
> 前置阅读：`01` §1.6（网络穿越）、`04` §4.3（ICE 与候选交换）、`10` §10.5（ICE 在 SDP 中的落点）。**本章不重复 STUN/TURN 报文格式与 SDP 字段**，只补跨层实现与决策机制。

---

## 12.0 三个常见困惑（本章回答的问题）

学完前几章后，小白通常卡在这三个点上：

1. **"我在 Dart 里写了 `iceServers`，它到底怎么变成 native 的配置？"** → §12.1
2. **"候选是异步产生的，谁在什么时候把它发给对方？"** → §12.2
3. **"host/srflx/relay 都通了，最终用哪条？什么时候开始真正传视频？"** → §12.3~§12.5

这三个问题的共同答案是：**Dart 层只负责"配置入口"和"事件出口"，中间的决策全在 libwebrtc（C++）内部按状态机和优先级自动完成。**

---

## 12.1 iceServers 的跨层穿透：Dart Map → 原生 SDK 对象

### 12.1.1 Dart 层：原样透传，不解析

`flutter_webrtc` 的 `createPeerConnection()` 只是把 Map 塞进 MethodChannel：

```dart
// flutter_webrtc-1.6.0/lib/src/native/factory_impl.dart:32-52
Future<RTCPeerConnection> createPeerConnection(
    Map<String, dynamic> configuration,
    [Map<String, dynamic> constraints = const {}]) async {
  var defaultConstraints = <String, dynamic>{
    'mandatory': {},
    'optional': [{'DtlsSrtpKeyAgreement': true}],
  };
  final response = await WebRTC.invokeMethod(
    'createPeerConnection',
    <String, dynamic>{
      'configuration': configuration,
      'constraints': constraints.isEmpty ? defaultConstraints : constraints
    },
  );
  String peerConnectionId = response['peerConnectionId'];
  return RTCPeerConnectionNative(peerConnectionId, configuration);
}
```

注意两个细节：

- **第二个参数是媒体约束，不传也有默认值**：`constraints` 里放的是 `DtlsSrtpKeyAgreement` 这类建链选项；不传时 Dart 层会补上默认约束再下传。
- **`configuration` 原样透传**：Dart 不会去读 `iceServers` 里的任何字段，解析完全在原生侧。

### 12.1.2 Android：`ConstraintsMap` → `IceServer` → `RTCConfiguration`

原生收到 MethodChannel 调用后：

```java
// MethodCallHandlerImpl.java:466-475
case "createPeerConnection": {
  Map<String, Object> constraints = call.argument("constraints");
  Map<String, Object> configuration = call.argument("configuration");
  String peerConnectionId = peerConnectionInit(
      new ConstraintsMap(configuration), new ConstraintsMap(constraints));
  ...
}
```

`parseRTCConfiguration()` 从 Map 里取 `iceServers` 数组，`createIceServers()` 逐项解析：

```java
// MethodCallHandlerImpl.java:1241-1290（节选）
private List<IceServer> createIceServers(ConstraintsArray iceServersArray) {
  int size = (iceServersArray == null) ? 0 : iceServersArray.size();
  List<IceServer> iceServers = new ArrayList<>(size);
  for (int i = 0; i < size; i++) {
    ConstraintsMap iceServerMap = iceServersArray.getMap(i);
    boolean hasUsernameAndCredential =
        iceServerMap.hasKey("username") && iceServerMap.hasKey("credential");
    if (iceServerMap.hasKey("url")) {                 // 非标准单 URL
      ...
    } else if (iceServerMap.hasKey("urls")) {         // 标准：字符串或数组
      switch (iceServerMap.getType("urls")) {
        case String: ...
        case Array:
          ConstraintsArray urls = iceServerMap.getArray("urls");
          List<String> urlsList = new ArrayList<>();
          for (int j = 0; j < urls.size(); j++) urlsList.add(urls.getString(j));
          Builder builder = IceServer.builder(urlsList);
          if (hasUsernameAndCredential) {
            builder.setUsername(iceServerMap.getString("username"))
                   .setPassword(iceServerMap.getString("credential"));
          }
          iceServers.add(builder.createIceServer());
          break;
      }
    }
  }
  return iceServers;
}
```

产出 `new RTCConfiguration(iceServers)`（`:1300`），再叠加 `iceTransportPolicy`、`sdpSemantics` 等键，最终交给 `mFactory.createPeerConnection(conf, ..., observer)`（`:1533-1537`），进入 `org.webrtc.PeerConnectionFactory` 的 JNI，由 libwebrtc 的 `PortAllocator` 决定是否为其分配 STUN/TURN 端口。

**关键**：`IceServer` 只 carry `urls` / `username` / `credential`，**没有任何本地 IP 字段**。LAN 地址不是从这里解析出来的。

### 12.1.3 iOS：等价的 `RTCIceServer` 解析

```objc
// FlutterWebRTCPlugin.m:2023-2051
- (RTCIceServer*)RTCIceServer:(id)json {
  if (![json isKindOfClass:[NSDictionary class]]) return nil;
  NSArray<NSString*>* urls;
  if ([json[@"url"] isKindOfClass:[NSString class]]) {
    urls = @[ json[@"url"] ];                 // 非标准 url 兼容
  } else if ([json[@"urls"] isKindOfClass:[NSString class]]) {
    urls = @[ json[@"urls"] ];
  } else {
    urls = (NSArray*)json[@"urls"];
  }
  if (json[@"username"] != nil || json[@"credential"] != nil) {
    return [[RTCIceServer alloc] initWithURLStrings:urls
                                           username:json[@"username"]
                                         credential:json[@"credential"]];
  }
  return [[RTCIceServer alloc] initWithURLStrings:urls];
}
```

`RTCConfiguration:`（`:2053` 起）遍历 `json[@"iceServers"]` 数组逐个转换，赋给 `config.iceServers`。两平台语义一致。

### 12.1.4 `iceServers` 为空时发生了什么

**什么都不会少**——host candidate 照常产生。因为 host 候选来自枚举本机网卡（`getifaddrs()` / `NetworkInterface`），与 iceServers 无关；iceServers 只控制额外的 srflx（STUN）和 relay（TURN）探测是否启动。这正是 `11` 章 T41 LAN 直连"空配置也能通"的原因。

---

## 12.2 候选上报：Trickle ICE 的回调桥接

`04` §4.3.7 讲了 trickle ICE 的概念与乱序缓冲；这里补的是**事件从 native 跑到 Dart 再到业务代码的那段路**。

### 12.2.1 触发时机：`setLocalDescription()` 后

ICE gathering 由 `setLocalDescription()` 触发（不是 `createOffer/createAnswer`）。三类候选并行产生：

| 类型 | 探测方式 | 相对于 iceServers |
| --- | --- | --- |
| host | 直接读本机网卡 IP | 无关，**总是产生** |
| srflx | 向 STUN 发 `Binding Request` → 从 `XOR-MAPPED-ADDRESS` 拿公网地址 | 需配置 STUN |
| relay | 向 TURN 发 `Allocate` → 从 `XOR-RELAYED-ADDRESS` 拿中继地址 | 需配置 TURN + 凭据 |

报文格式见 `04` §4.3.4/§4.3.5，此处不重复。

### 12.2.2 每产生一个候选就回调一次（原生 → Dart → 业务）

```java
// PeerConnectionObserver.java:320-327
@Override
public void onIceCandidate(final IceCandidate candidate) {
  Log.d(TAG, "onIceCandidate");
  ConstraintsMap params = new ConstraintsMap();
  params.putString("event", "onCandidate");
  params.putMap("candidate", candidateToMap(candidate));
  sendEvent(params);                       // EventChannel 发给 Dart
}
```

```dart
// rtc_peerconnection_impl.dart:158-163
case 'onCandidate':
  Map<dynamic, dynamic> cand = map['candidate'];
  var candidate = RTCIceCandidate(
      cand['candidate'], cand['sdpMid'], cand['sdpMLineIndex']);
  onIceCandidate?.call(candidate);         // 业务层回调
  break;
```

业务层两条链路各自处理：

- 云端：`signaling.dart` 的 `onIceCandidate` → `_send('candidate', {...})` → WS 经服务器转发给对端（服务端路由见 `04` §4.3.9）
- T41：`t41_camera_client.dart` 的 `onIceCandidate` → `POST /candidates` 给设备（见 `11` §11.3.2）

**不等 gathering 完成**——这就是 trickle。对应的状态回调 `onIceGatheringState`（`PeerConnectionObserver.java:366-372`）有 `new → gathering → complete` 三态，但两条链路都不依赖 `complete` 才发候选。

### 12.2.3 对端收到候选后

`addCandidate()` 把候选加入 check list，与本地候选配对，开始连通性检查（下节）。

---

## 12.3 连通性检查：从候选到"可用路径"

### 12.3.1 check list 的动态构建

Trickle 下双方候选陆续到达，libwebrtc 维护一张**检查表**：

- 本地每产生一个候选 → 与已知远端候选配对，加入检查表
- 每收到一个远端候选 → 与已知本地候选配对，加入检查表

所以**只要有候选就开始检查**，不需要等任何一方 gathering 完成。这是"边探测、边检查"的核心。

### 12.3.2 候选对优先级（决定先检查谁）

单个候选的优先级由 RFC 8445 给出：

```text
priority = 2^24 × type_pref + 2^8 × local_pref + (256 - component_id)
```

`type_pref` 推荐值（`04` §4.3.9 已列，此处对齐 RFC 8445）：

| 类型 | type_pref | 直观含义 |
| --- | --- | --- |
| host | 126 | 最高，直连最快 |
| prflx | 110 | 对端反射地址（检查阶段副产物） |
| srflx | 100 | 经 NAT 反射 |
| relay | 0 | 最低，经 TURN 中转，有带宽成本 |

候选对（pair）的优先级再由双方的候选优先级组合算出。默认倾向：`host↔host` > `host↔srflx` > 任何含 `relay` 的 pair。所以**T41 LAN 内即使配了 TURN，只要 host pair 通就不会走 relay**。

### 12.3.3 检查动作：STUN Binding Request

对检查表里的每个 pair，libwebrtc 发 **ICE 专用的 STUN Binding Request**（注意：是端到端的连通性探测，不是 12.2.1 里向 STUN 服务器问地址的那次），期望对方在同一 pair 上回 Success Response：

- 通 → 标记为 **valid pair**
- 不通（超时/无响应）→ 放弃，检查下一个

这一步是**双向的**：双方各自发起检查，一个 pair 要被双方确认可用才算数。

---

## 12.4 Nomination（提名）：最终选定哪对地址

valid pairs 可能有多个，必须选一个作为最终通信路径。ICE 双方有角色：

- **controlling（掌控方）**：负责从 valid pairs 里**提名（nominate）**
- **controlled（被控方）**：被动接受提名

角色由 offer/answer 交换时的 `ice-lite` / tie-breaker 规则决定（两端都 full 实现时 winner 为 controlling）。注意这与 `10` §10.6.1 讲的 **DTLS `a=setup` 角色**是两回事——一个是选路，一个是握手谁先发 Hello。

提名动作：controlling 方对选中的 pair 再发一次带 **`USE-CANDIDATE`** 属性的 Binding Request；对方确认后，这对候选成为 **nominated pair**，即最终数据通道。

原生层在选定/切换 pair 时触发：

```java
// PeerConnectionObserver.java:329-341
@Override
public void onSelectedCandidatePairChanged(CandidatePairChangeEvent event) {
  params.putString("event", "onSelectedCandidatePairChanged");
  params.putMap("candidate", ...event.local...);
  params.putMap("candidate", ...event.remote...);
  params.putString("reason", event.reason);
  sendEvent(params);
}
```

Dart 侧对应 `onSelectedCandidatePairChanged` 回调——这是"最终选中了哪对地址"的权威通知，本项目两条链路都未订阅，排查疑难选路问题时可以临时加上。

---

## 12.5 媒体何时开始发送：nominated pair + DTLS 完成

**选定地址 ≠ 立刻能发视频**。SRTP 媒体要等两个条件同时满足：

1. nominated pair 确定（ICE 通路已选）
2. **DTLS 握手在该 pair 上完成**，派生出 SRTP 密钥（机制见 `10` §10.6）

之后编码后的 H.264 才封装成 SRTP 包开始传输，`onTrack` 拿到轨并绑定 renderer，画面出现。

### 12.5.1 可观测的状态映射

`05` §5.3 列了 `iceConnectionState` 各值，这里补上它对应的 ICE/DTLS 里程碑：

| 状态 | ICE 内部发生了什么 | 画面? |
| --- | --- | --- |
| `new` | 候选已收集，尚未开始检查 | 否 |
| `checking` | check list 正在互发 Binding 检查 | 否 |
| `connected` | 至少一个 nominated pair 可用 + DTLS 握手完成 | **是（首帧即将出现）** |
| `completed` | 所有检查结束，候选集稳定（另一端 gathering 完成） | 是 |
| `disconnected` | 当前 pair 失效（WiFi 切换/网络中断） | 暂停/黑屏 |
| `failed` | 全部候选对检查失败 | 否 |
| `closed` | PC 已关闭 | 否 |

```dart
// rtc_peerconnection_impl.dart:154-157
case 'iceConnectionState':
  _iceConnectionState = iceConnectionStateForString(map['state']);
  onIceConnectionState?.call(_iceConnectionState!);
  break;
```

`T41CameraClient` 把收到 `RTCIceConnectionStateConnected` 作为 `T41ConnectionState.connected` 的判定点——与真实出流时刻一致。

### 12.5.2 异步候选到达导致的后续切换

`connected` 之后若又有更高优先级的 valid pair 出现（例如 relay 后才拿到 srflx），controlling 方可以**重新提名**，`onSelectedCandidatePairChanged` 触发，媒体无感切换（可能瞬时抖动），DTLS 会话延续，不需要重新协商 SDP。网络断开则进入 `disconnected`，上层（如 T41 客户端的退避重连）重建会话。

---

## 12.6 一次建链的完整时间线（把本章串起来）

以 T41 LAN 直连为例（无 STUN/TURN，只有 host，1~2 秒出画面）：

```text
t0  App  createPeerConnection({'sdpSemantics':'unified-plan'})   → Dart Map 透传到原生（§12.1）
t1  App  setLocalDescription(answer)                            → 触发 ICE gathering（§12.2.1）
t2  App  onIceCandidate(host) → POST /candidates               → 原生回调穿透到设备（§12.2.2）
t3  设备 gather host candidate → App 轮询 /candidates 拿到      → addCandidate()（§12.2.3）
t4  双方 ICE connectivity checks（host↔host STUN Binding）      → valid pair（§12.3）
t5  controlling 方 USE-CANDIDATE 提名                          → nominated pair（§12.4）
t6  DTLS 握手 → SRTP 密钥派生                                   → iceConnectionState=connected（§12.5）
t7  H.264 RTP/SRTP 开始传输 → onTrack mid=stream-0/1 → 双画面显示（11 章 §11.4）
```

云端链路（手机↔手机）多了 STUN/TURN 分支，t2/t3 的候选经 WS 三跳转发（`04` §4.3.9），t4 的 pair 可能是 host↔srflx 或 relay↔relay，但 t5~t7 的机制完全相同。

---

## 对应本项目（索引）

- 配置入口：`rephone-security/lib/services/signaling.dart` §4.0.3 的 `_iceServers`（Google STUN → TURN REST 凭据覆盖），`createPeerConnection({..._iceServers, ...{'sdpSemantics': sdpSemantics}}, _config)`（:641-644）
- T41 空配置：`rephone-security/lib/services/t41_camera_client.dart` 的 `createPeerConnection({'sdpSemantics': 'unified-plan'})`（:95-97）
- 候选出口：`signaling.dart:717-737`（WS `_send('candidate')`）、`t41_camera_client.dart` 的 `_postLocalCandidate()`（POST /candidates）
- 候选入口：`t41_camera_client.dart` 的 `/candidates` 轮询 + `addCandidate()`；`signaling.dart` 的 `onCandidate` 消息处理
- SDK 源码：`flutter_webrtc-1.6.0/lib/src/native/factory_impl.dart:32-52`、`rtc_peerconnection_impl.dart:154-163`
- 原生桥接：`android/.../MethodCallHandlerImpl.java:466-475, 1241-1300, 1529-1541`、`PeerConnectionObserver.java:320-341, 366-372`；`ios/.../FlutterWebRTCPlugin.m:2023-2101`
- 规范：RFC 8445（ICE：优先级 / check list / nomination / 角色）、RFC 5389（STUN Binding）、RFC 5766（TURN Allocate）、RFC 5764（DTLS-SRTP）
- 关联章节：`01` §1.6（网络穿越）、`04` §4.3（ICE 与候选交换全貌）、`05` §5.3（状态机）、`10` §10.5-10.7（SDP 落点 / DTLS / SRTP）、`11`（T41 实践）

## 待填充清单
- [x] 12.1 iceServers 跨层解析（Dart → Android/iOS → libwebrtc）
- [x] 12.2 Trickle ICE 回调桥接（native `onIceCandidate` → Dart → 业务层）
- [x] 12.3 连通性检查与候选对优先级
- [x] 12.4 nomination 与 controlling/controlled 角色
- [x] 12.5 媒体开始发送时机与状态映射
- [x] 12.6 完整时间线
- [ ] 补一次真实 `onSelectedCandidatePairChanged` 日志样例（host→srflx 切换）
