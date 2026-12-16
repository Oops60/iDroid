# iDroid + Apple Music：网络/登录问题的完整研究与修复现状

**状态**：研究报告（2026-12-17，自主研究约 3 小时）
**分支**：`Oops60/iDroid` @ `apple-services`（commit `69afb80`，本地 `D:\rom\iDroid-fork`）
**诚实声明**：以下所有"事实"来自可查证的代码/日志/issue；所有"[待验证]"标注的项未被真机确认。**登录成功我无法承诺，也没有任何项目能做到**（见"诚实边界"）。

---

## 1. 摘要（TL;DR）

- 你要的"Apple Music 网络问题 / 登录不了 Apple Account"在 iDroid 里的**根因不是网络层**，而是**设备身份链**：guest 呈现的 iOS 设备身份不完整 → `adid` 的 **ADI/Anisette provisioning** 设备本地端失败（`ADIProvisioningEnd -43004`）→ 账户服务起不来 → Apple Music 表现为"无网络/登录失败"。
- **连参考项目 OneiOS 自己（真机 S24 Ultra + Gunyah hypervisor + Rust ikernel + 完整固件 prep）都没能实现 Apple Account 登录**。它做到的是**目录/商店内容加载**（靠 `sapd` storefront 签名 + FairPlay 通道 + 设备身份），登录仍失败。
- **诚实边界**：
  - ✅ **可达成**：Apple Music/App Store 目录浏览（不再"无网络"）——需要 `sapd` + FairPlay 通道 + 设备身份。OneiOS 已做到。
  - ❌ **无人做到**：真实 Apple Account 登录（`ADIProvisioningEnd -43004`；需要真实 Apple 硬件身份 / 未证实的设备侧 provisioning 修复）。
  - ❌ **设计上不做**：受保护内容播放（内容密钥需 Apple 服务端为已认证设备签发；无 SEP → 拒绝 `0xe00002c7`）。`sapd` "签名，不解密不绕过"。
- **fork 现状**：已合入上游 PR #2294（"Apple Services + FairPlay"），kernel 编译通过（NDK 29，48/48）。这是 iDroid 侧**最新最完整**的 Apple Services 集成。缺的是 `sapd` 二进制、注入 shim dylib、容器映射 —— 这些在本机（Windows，无 Go/无 Apple SDK/无固件）无法构建，需在你的构建机 + 真机完成。

---

## 2. 我做了什么

1. **Fork**：`github.com/Oops60/iDroid`（从 `tiann/iDroid`，default branch `main`，用你已存凭据）。
2. **合入 PR #2294**（`meow18838:apple-services`，+1400/-10，14 文件）到分支 `apple-services`（commit `69afb80`），已推送。
3. **kernel 编译验证**：NDK 29 + cmake + ninja（android-33），**48/48 目标成功**，产物 `build/android/ikernel`（13.7 MB）。含新加的 `fairplay.cpp`、改动的 `proc.cpp`/`iokit.cpp`/`codesign.cpp`/`pidfd.h`。
4. **深审 PR 各部分**（见 §5）并交叉验证与 OneiOS 的机制一致性。
5. **系统性调研** OneiOS 生态（`akshaynexus/OneiOS`，最新 commit `8e4f942` 2026-12-16）的 Apple Music / Apple Account 实现与真实测试记录，作为**根因与边界的事实来源**。

> 完整 APK 未构建：全链路需 Go（fwprep，本机未装）+ zip + GPU/guest/相机多组件 + 约 11GB 固件；kernel 已验证，其余不硬推（避免无验证的长失败路径）。

---

## 3. 真正的问题：Apple Music 的需求链

iOS 的 Apple Music 要"看起来有网/能登录"，需要一整条 Apple Services 链全部工作：

```
设备身份 (MobileGestalt)          ← serial/mlb/model/ECID/udid-version
   → ADI/Anisette provisioning     ← adid + FairPlayIOKit selector 100（Anisette 一次性口令）
   → 账户守护进程                  ← akd / accountsd / amsaccountsd / appleaccountd / authd
   → AMS bag + storefront          ← AMSBagNetworkTask（需要 Anisette 头 + storefront）
   → 目录内容                      ← sapd 的 X-Apple-ActionSignature 签名（无 Apple ID 可浏览）
   → 受保护流播放                  ← FairPlay 内容密钥（需 Apple 服务端签发，硬件绑定）
```

任何一环断，Apple Music 都会表现为"无网络 / 登录失败 / 加载不出"。你的症状"登录不了 Apple Account"指向 **账户守护进程 + ADI provisioning** 这一带。

---

## 4. 根因：ADI/Anisette provisioning 设备本地失败（-43004）

**事实来源**：OneiOS 自己的 S24 Ultra 真机日志（`docs/userland.md` "The device identity"，2026-12-04~12-16 多轮 boot）。OneiOS 是 iDroid 的参考生态（其 Rust ikernel 源自 iDroid），机制可类比。

### 4.1 流程与失败点（56/56 次失败）

| 步骤 | iOS 日志 | 归属 |
|---|---|---|
| adid 无 provisioning 文件 | `adid Error A6/A7/A4 (-45052)` | 首次 provisioning 前预期 |
| akd 发起 Anisette provisioning | `ADIGetIDMSRouting failed -45059` | 预期 |
| **Apple 服务器接受 start** | `Start provisioning response code: 200`, `ADIProvisioningStart succeeded!` | Apple：接受 |
| **设备本地 end 每次失败** | `ADIProvisioningEnd failed -43004`（56/56），`AKAnisetteError -8004` | **我们的设备侧** |
| 重试风暴 → Apple 限流 | 85 次 provisioning，13 次/分 → `503` | 后果 |

**关键**：Apple 服务器**接受了 start**（200），失败发生在**设备本地**的 `ADIProvisioningEnd`，检查在 CoreADI 内部（未映射 [U]）。所以这不是"连不上 Apple"，是"设备端身份推导失败"。

### 4.2 根因（OneiOS 定位的、我们设备缺的）

1. **MobileGestalt 身份不完整**：无 `/product udid-version`（→ `missing value for property udid-version`，UDID 建不出）、`unique-chip-id` 随机 48 位、无 `serial-number`/`mlb-serial-number`/`/baseband device-imei`。
2. **系统容器未映射进沙箱**：`Sandbox: no system container path found for ID "com.apple.adid"`（同 `akd`/`appstored`/`itunesstored`/`apsd`/`mobileactivationd`，26 个 ID）→ `containermanagerd` 的 `container_map` 缺失。
3. **FairPlay 设备根是常量回退**（非每设备唯一）——OneiOS 已修（hosted 0118）。
4. 后续（v21+）登录仍失败，逐项补了 `ctkd`/`amsengagementd`/`jetpackassetd`/`apsd`/`followupd`/`identityservicesd`/`transparencyd`/`devicecheckd`/`cloudd`/`syncdefaultsd`/`homed`/`familycircled`/`gamed` 等 18 个 stock job —— 每个都只解决"缺服务查找"，**不解决"缺 Apple 硬件密钥/认证"**。

### 4.3 OneiOS 自己的结论（引原文）

- *"The job changes do not supply Apple hardware keys or establish successful authentication."*
- *"No successful Apple Account verification, Store download or protected Music playback was observed."*
- v26（最新）：App Store **目录能加载**了（`catalog load` + 12 completed URL tasks + SAPD 8 成功），但 *"Purchases, sign-in and protected playback remain unverified."*
- v0.1.72：`adid` 从未打开 FairPlay user client（无 selector-100 行），`oneios-container-fix=1` 也**未解释** `-43004`；`AKAnisetteError -8007` 全仓库无解释。

### 4.4 我额外验证的一点

**没有任何项目在 iOS-on-Android 仿真里实现过 Apple Account 登录**（GitHub/网络检索）。官方 Android 版 Apple Music 能登录，是因为它是**原生 Android app**，用真实 Android 设备身份（Play Services、设备 attestation）；iOS 仿真无法复制这条链。iDroid 生态唯一走通的是"无 Apple ID 浏览目录"（sapd）。

---

## 5. fork 已有什么（已验证）

| 组件 | 位置 | 验证 |
|---|---|---|
| FairPlay IOKit 通道（软件） | `kernel/fairplay.cpp`(+648) | ✅ 类名正确：`com_apple_driver_FairPlayIOKit` + `AvpFairPlayDriver`（**无** OneiOS README 说的只注册 `FairPlayIOKit` 的 bug）；selector 21/22/23/26/40/100（100=adid provisioning）+ 用户态 relay |
| `udid-version` 修复 | `kernel/iokit.cpp` configure_platform | ✅ `/product udid-version=2`（在已存在 /product 节点上；与 OneiOS 的 `identity-udid-version=2` 一致） |
| 设备身份基础 | `tools/fwprep/registry.go`（来自 main） | ✅ `serial-number`/`mlb-serial-number`/`model-number`/`regulatory-model-number`/`unique-chip-id`(0x001A2B3C4D5E6F70)/`chip-id`/`board-id` |
| 账户守护进程恢复 | `app/.../AppleServicesEnabler.java`(+562) | ✅ 恢复 fairplayd.H2/A2、adid、akd、appleaccountd、appleidsetupd、cdpd、apsd、cloudd、amsengagementd、devicecheckd、ind、syncdefaultsd、followupd + `org.idroid.sapd` job；bplist00 读写实现扎实（trailer/offset 正确） |
| DYLD 注入框架 | `kernel/proc.cpp`(+58) | ✅ 覆盖 Music/AppStore/Weather/Stocks/akd 等，注入 `libhakios-*`/`liboneios-*`（当 dylib 在 guest 时） |
| 内核编译 | `build/android/ikernel` | ✅ 48/48（NDK 29，android-33） |

**顺带核实**：meow18838 的 `apple-services` 分支头 = 我已合的 `76165dcf`；iDroid 上游**没有**比 PR #2294 更新的 Apple Services 方案。即 **PR #2294 就是当前 iDroid 侧最新最完整**。

---

## 6. 还缺什么（要真正看到内容/登录）

| 缺口 | 作用 | 能否本机构建 | 来源 |
|---|---|---|---|
| **`sapd`（storefront 签名服务）** | 生成 `X-Apple-ActionSignature`，让目录/Today/Weather 内容**无需 Apple ID 可浏览**（`/usr/libexec/sapd-ios serve`） | ❌ 需 Rust 交叉 + Unicorn + Apple 的 CoreFP（`libCoreFP.so`，来自 Apple Music Android APK，git-ignored 不随仓库） | OneiOS `tools/sapd/`（ipatool v2.7.0 SAP 引擎移植）+ `scripts/sapd/build.sh` |
| **注入 shim dylib** | hook AMS Mescal 类 / 提供假 keychain / storefront 处理（`liboneios-appleid/activation/location.dylib`、`libhakios-mescal.dylib`） | ❌ 需 Apple SDK/ld64/ldid | OneiOS `tools/sapd/compat/`（`OneiOSAppleID.mm` 104KB）+ hakios `inject_mescal.m`/`inject_store.c` |
| **系统容器映射** | 修 `no system container path found`（containermanagerd→sandbox） | ❌ guest 运行时行为，iDroid 有沙箱 syscall 实现但映射依赖 guest 的 containermanagerd | OneiOS `oneios-container-fix`（hosted 0129）+ `oneios-sysfail=containermanagerd_system,akd,adid` 诊断 |
| **每设备身份配置** | serial/MLB/ECID 目前固定（所有设备同值）；理想按设备配置 | ⚠️ 可改 `registry.go`（需 Go） | OneiOS `identity-*` profile（`phone identity generate`） |

---

## 7. 诚实边界（务必读）

1. **Apple Account 登录**：fork 提供的是 FairPlay 通道 + 守护进程恢复 + 注入框架 + 设备身份基础。**真正的"假登录/本地账号"逻辑在外部 shim dylib**（liboneios/libhakios，来自 OneiOS/hakios 生态），**不在此仓库**。且**即使补齐全部，OneiOS 真机也没能登录**（`-43004`，需真实 Apple 硬件身份/未证实的 provisioning 修复）。→ 若装了这个分支后登录仍失败，**下一步是补 shim + 按 §8 排查 `-43004`**，而不是期待开箱即登。
2. **受保护流播放**：FairPlay 内容密钥需 Apple 服务端为**已认证设备**签发，无 SEP 无法伪造 → `0xe00002c7` 拒绝。`sapd` 的边界是"签名，不解密不绕过"。**播放订阅内容 = 硬边界**。
3. **真机验证没做**：需自定义签名 APK（⛔ 不用官方 `dev.idroid.panel` 包名/私钥）+ 约 11GB 固件 + Apple Music IPA。**"登录成功"必须由你在真机上判定**，我在此无法验证。

---

## 8. 下一步（有序）

1. **构建 sapd**：`oneios-tool build guest sapd --component ios`（Rust + Unicorn + CoreFP，从 Apple Music Android 7.1.0-beta 的 `libCoreFP.so`），stage `/usr/libexec/sapd-ios` + 四个 Apple 文件到 `SAPD_HOME=/private/var/tmp/sapd-home`。
2. **构建 + stage 注入 shim**：`tools/sapd/compat/`（`OneiOSAppleID.mm` 等）+ hakios `inject_mescal.m`/`inject_store.c`，用 Apple SDK/ld64/ldid 出 dylib，放 `/System/Library/Extensions/`。
3. **设备身份 profile**：按设备配置 serial/MLB/ECID（OneiOS `identity-*`：serial、mlb、imei、model、ecid、udid-version=2、production-fuses）。
4. **排查容器映射**：boot 加 `oneios-sysfail=containermanagerd_system,akd,adid`，读日志的 `no system container path found` 行。
5. **完整 APK 构建**（装 Go + zip + NDK）→ 自定义签名 → 装机。
6. **验收代理**（boot 后读日志）：`oneios-fairplay: selector 100 (provisioning (adid)) from adid: 0x0` + `ADIProvisioningEnd` **无** `failed`；`AMSBagNetworkTask ... === Finished ===`。若 `-43004` 仍在 → 日志 `no system container path found` 行即为下一步。

---

## 9. 参考

- PR #2294 `meow18838:apple-services`（本 fork 已合）：FairPlay IOKit 模拟 + Apple Services 守护编排 + DYLD 注入框架。
- `akshaynexus/OneiOS`（本机 `D:\rom\OneiOS-study`）：`docs/userland.md`（§4 device identity、§"Native App Store and Music service audit"）、`kernel/patches/oneios-hosted/fairplay/README.md`、`docs/sapd.md`、`tools/sapd/compat/OneiOSAppleID.mm`、`tools/sapd/fairplay_serve.c`、`runtime/loader/src/machine.rs`。
- `oosexgang/hakios-xnu-kernel`（`inject_mescal.m`/`inject_store.c`）、`oosexgang/hackios-xnu-userland`（空壳，无内容）。
- iDroid：`tools/fwprep/registry.go`（设备身份）、`kernel/iokit.cpp`（FairPlay 注册 + 设备树）、`kernel/bsd.cpp`（沙箱/容器 syscall）、`app/.../AppleServicesEnabler.java`。

---

*本文件记录研究事实与现状；"登录成功"不在此承诺。真机判定在你。*
