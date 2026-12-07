# iOS 27 侧载实录：把 LiveContainer 从 401 跑到能用

> A field report on sideloading LiveContainer + SideStore on iOS 27 with a free Apple ID,
> and the ten errors you will hit along the way.

2026 年 10 月苹果调整了 anisette 相关策略，iOS 27 又改了 Lockdown 配对协议，9 月 20 日之后的
SideStore 夜版改成只接受单协议配对文件。三件事叠在一起，让「免费账号 + 二合一包」这套原本教程
满天飞的方案，几乎全部失效。

这份记录是一台 iPhone 11（iOS 27.0）从完全跑不起来，到能正常打开 App 的完整路径。**按顺序读，
能省掉一晚上的瞎试。**

---

## 一、先说清这套方案到底怎么分工

| 组件 | 干什么 | 关键限制 |
|---|---|---|
| **LiveContainer** | 应用启动器。把访客 App 的 Mach-O 从 `MH_EXECUTE` 改成 `MH_DYLIB`，注入 TweakLoader 后 `dlopen` 进来直接跳入口点。不是模拟器，性能等于原生。 | 一个 App ID 装无限个 App；访客 App 数据只在它的沙盒里 |
| **SideStore** | 用免费 Apple ID 签名、安装、每 7 天续签 | 免费账号：证书 1 年，**描述文件 7 天** |
| **iLoader / Impactor** | 电脑端首次安装 + 放置配对文件 | iLoader 的 Place 按独立 SideStore 路径写，容器版会错位 |

**二合一包 `LiveContainer+SideStore.ipa`** 把 SideStore 塞进容器里当访客，好处是只占 1 个侧载名额，
SideStore 还能反过来给宿主续签。代价是：SideStore 需要「判断这台设备和它的配对文件」这件事，
被搬进了容器这个更不稳定的环境里。

---

## 二、十个坑，按你会遇到的顺序

### 坑 1 · SideStore 说找不到配对文件

iLoader 显示「配对文件放置成功」，手机上还是让你 Select Pairing File。

**原因**：iLoader 按独立 SideStore 的沙盒路径写入，容器里的 SideStore 读的是 LiveContainer 虚拟出来的目录，
两边不是同一个地方。「放置成功」只代表文件写进去了，不代表 App 找得到。

**处理**：先彻底退出 SideStore 再重开（这一屏只在启动时检查一次）。不行就在 iLoader 的配对面板里
`Delete Stored Pairing` 后重建；再不行改用手机端的 StikPair 生成，或把导出文件传到「文件」App 手动选。
**别点 Set Up Later**，跳过配对等于放弃自签能力。

### 坑 2 · The pairing file format is ambiguous

> The pairing file contains credentials for both Remote Pairing and Lockdown protocols.

**原因**：文件里同时塞了两套凭证。2026-09-20 之后的 SideStore 夜版改成按协议分开读取，遇到双记录直接判为歧义。

**处理**：iOS 27 的 `lockdownd` 已经不再接受设备内发起的 Pair，**只有 Remote Pairing 那份真正可用**。
用 `idevice_pair` 重新生成时，协议只勾 **Remote pairing**。勾 Lockdown 也能勉强导进去，
但之后每次刷新必报 `Broken Pipe`，等于白装。

> 配对文件长期有效。只要不点「还原位置与隐私」或「重置网络设置」，重装 SideStore 它都还在。

### 坑 3 · HTTP error (401): Apple PTM/TK endpoint returned HTTP 401

PTM/TK 是苹果的 anisette 凭证接口。401 = 苹果拒绝了当前服务器给出的设备身份数据。**不是密码错。**

```
Settings → User Customizations → On-Device Anisette      关掉（重启）
Settings 主页 → Advanced settings → Anisette Servers     选 SideStore (New) / jkcoxson
                                        → Enable Auto Rotation 关掉
User Customizations → Anisette Client Configuration → Remote Server Sync → Fetch
                                        → Save as Overrides
同一页 → Reset adi.pb → Reset & Sign Out
彻底划掉 SideStore → 重开 → 登录
```

⚠️ **`Anisette Servers` 不在 `User Customizations` 里，也不在 `Anisette Client Configuration` 里**，
它在 Settings 主页往下划的 Advanced settings 分区。这个位置坑过很多人。

### 坑 4 · 503 Service Temporarily Unavailable（一坨没解析的 HTML）

**这不是失败。** 从 401 变成 503 说明 anisette 那关已经过了，请求真的打到了苹果的登录服务器，
只是它在限流。SideStore 没做错误页处理，就把 HTML 原样吐出来了。

**处理**：停 30–60 分钟，回来**只点一次** Sign in。连续点会加重风控。

### 坑 5 · ADI native error (-45063): ADIProvisioningStart failed (Pending ADI session)

设备端 anisette 在向苹果注册一个新的 ADI 身份时卡住了。请求在密码验证之前就死了，
**所以重输密码、等一会儿、换 Wi-Fi 全都没用**。

```
On-Device Anisette → OFF → 强制退出 → 重开
Anisette Servers → https://mac-ani.jkcoxson.com
                → Enable Auto Rotation → OFF
Anisette Client Configuration → Remote Server Sync → Fetch → Save as Overrides
Client Info → 改成 <MacBookPro13,3> <com.apple.AuthKit/1 (com.apple.akd/1.0)>
             （只改后面那段版本描述，前面的平台标记和 User Agent 不要动）
             → Save Overrides
Reset adi.pb → 保留 "keep headers" 勾选 → Reset & Sign Out
强制退出 → 重开 → 登录
```

核心原则一句话：**headers 自称是什么身份，anisette 数据就必须是什么身份。** 两边错位，ADI 就注册不上。

### 坑 6 · HTTP error (404): Apple lookup endpoint returned HTTP 404

**不是账号不存在**（这是最容易误判的一条）。多半是上一步手改 `Client Info` 改坏了——
括号、空格、分段错一个字符，请求就打到错误的位置。

**处理**：
```
Anisette Client Configuration → Raw JSON → 清空旧覆盖（不清空会挡住 Fetch）
切回 Interactive → Fetch → 直接 Save as Overrides（先别手改）
Reset adi.pb → Reset & Sign Out → 重开 → 登录
```
先验证「不手改能不能过」，过了就说明是手改搞坏的。

### 坑 7 · 登录失败 / Auth error -20970 / HTTP 434

- `-20970`：凭据错误。密码或账号格式不对。
- `434`：苹果的非标准拒绝码，用在请求「看起来不对劲」时——典型是短时间换了多个账号反复登录。

**处理**：停。先去浏览器 `appleid.apple.com` 确认这个号本身能不能登（这一步能把「账号问题」和
「配置问题」彻底分开）。连错多次会临时锁号，那时候正确密码也进不去，得走 `iforgot.apple.com`。

### 坑 8 · 重签 SideStore 弹 Bundle ID Mismatch

> app you are installing has `com.kdt.livecontainer.<TeamA>` that does not match the active app `com.kdt.livecontainer.<TeamB>`

LiveContainer 故意把**签名团队 ID 拼在 bundle id 后面**，让不同证书签的多个 LC 能共存。
团队变了，bundle id 就变，系统当成另一个 App。

**处理**：用一个账号重签全部，别在两个号之间来回换。点 Proceed 会装出第二个 LC（空的，旧数据在旧的那个里）。
如果不需要 SideStore 给 LC 续命，直接 Cancel → Resign Later。

### 坑 9 · 诊断页「证书团队名」是红的

```
预期团队 ID    <TeamA>
证书团队名     <TeamB>   ← 红
```

其他全是绿的（证书有效、有效期到明年）也没用。**LC 给访客 App 签名时，必须用和它自己签名同团队的证书。**

**处理**：`Remove Certificate` → 改走 **Import Certificate from SideStore**（让它导出当前登录账号的证书），
不要手动导入别的 p12。两个都出自同一个账号，天然对得上。

### 坑 10 · dlopen Tweaks 失败

```
tried: '.../Documents/Tweaks/xxx.dylib' (mapped file has no cdhash, completely unsigned?
Code has to be at least ad-hoc signed.)
```

**原因**：你用「文件」App 直接把 dylib 拖进 `Documents/Tweaks`，它能放进去但签不上。
iOS 要求进程里映射的任何代码至少有 ad-hoc 签名，JIT-less 模式下没有绕过办法。

**处理**：走 LC 自己的 tweak 导入入口（内置签名管理，导入即自动签名），或者用同一张证书 zsign 重签。
排查主问题时最省事的做法是**先把 Tweaks 目录清空**，减少变量。

---

## 三、五条铁律

1. **一台设备只用一个签名账号。** 换算就等于换团队，LC 会变成另一个 App，数据看不见，还会弹 Bundle ID Mismatch。
2. **每换一台 anisette 服务器，必须先 Reset adi.pb。** 不重置，旧 Trust Key 还在，换了照样报错（会变成 `-45003 invalid Trust Key`）。
3. **别点 Anisette Client Configuration 里的 Reset to Defaults。** 它会退回 `<macOS;...`，503 立刻回来。
4. **登录失败后如果问 Revoke Certificates，选拒绝。** 撤销会废掉该账号名下所有签名证书。
5. **每重装一次 LC，前面配好的 anisette 全部清零。** 重装是最大的时间黑洞，能不重装就别重装。

---

## 四、错误速查

| 现象 | 病因 | 一句话处理 |
|---|---|---|
| 找不到配对文件 | 放错路径 | 彻底退出重开 → 重新放置 → 手动导入 |
| format is ambiguous | 双协议文件 | 只生成 Remote Pairing |
| 401 PTM/TK | anisette 身份被拒 | 关 ODA → 换服务器 → Fetch/Save → Reset adi.pb |
| 503 + HTML | 苹果限流 | 等 30–60 分钟，只点一次 |
| -45063 Pending ADI | ODA 注册 ADI 失败 | jkcoxson + 改 Client Info + Reset adi.pb（保留 headers） |
| 404 lookup | Client Info 改坏 / 服务器差 | 清空覆盖 → 重新 Fetch（先别手改） |
| -20970 / 434 | 凭据错 / 风控 | 停手，浏览器验证账号状态 |
| Bundle ID Mismatch | 团队不一致 | 一个账号重签全部 |
| 诊断 Team 红 | 证书团队 ≠ LC 签名团队 | Remove → 从 SideStore 导入 |
| Tweaks 加载失败 | dylib 没签名 | 走 LC 内导入入口，或清空 Tweaks |

---

## 五、跑通之后要接受的现实

- **7 天。** 描述文件到期，LC 里的 App 会**一起**打不开。每周固定动作：连 LocalDevVPN → SideStore → Refresh All。
- **数据只在 LC 沙盒里。** 删 LC = 全没；换团队 = 新 LC = 看不见旧数据。重要的东西定期拷出来。
- **强校验 App 大概率跑不动。** 银行、支付宝、微信、部分游戏会检测「父进程名字不对」然后白屏或闪退，这不是配置问题。
- **微信双开有账号风险。** 有实测案例在容器里折腾双开，账号被限制三天。处罚打在账号上，不是设备上。
- **官方明确不支持**用 Sideloadly、i4/3u 助手等第三方签名工具安装 LiveContainer。可以跑，但永远在走非主路。

---

## 六、版本与致谢

实测环境：iPhone 11 / iOS 27.0 / LiveContainer 3.8.15 / SideStore 0.7.0 nightly / iLoader 2.4.3 (Windows)。

结论与解法来自官方文档、SideStore 与 LiveContainer 的 issue 区，以及若干中文实测记录
（感谢 [@2Broear](https://github.com/SideStore/SideStore/issues/1765) 给出的 -45063 完整处理链）。
验证条件不同，结果可能不同——遇到新问题以官方 issue 区为准。

## 七、相关

- [nyxian-procursus-jailed-notes](https://github.com/2151649856sjs-create/nyxian-procursus-jailed-notes) —— 同一作者的另一份 iOS 实测记录：未越狱 iPhone 上跑 Nyxian + Procursus Jailed，侧载与证书、Recovery、`.nxt2c` 格式与 bootstrap 的逆向笔记。
- [workbuddy-video-skin](https://github.com/2151649856sjs-create/workbuddy-video-skin) —— 和侧载无关，是 WorkBuddy 桌面端的首页视频壁纸皮肤，纯 CSS。

License: MIT
