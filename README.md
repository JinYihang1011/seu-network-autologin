# 东南大学校园网自动登录（SEU-ISP / SEU-WLAN）

东南大学校园网**开机自动认证**：不用再打开浏览器、输入账号密码、选择运营商/服务类型。

同时支持 **SEU-ISP**（运营商宽带）和 **SEU-WLAN**（校园网）——脚本会读当前连着的无线网络，
自动选用对应的一份配置（账号、密码、运营商后缀）。

Python 3 标准库实现，无第三方依赖，已在 Windows 11 + SEU-ISP 上实测通过。

## 特性

- **锁屏阶段就认证**：系统启动时由 SYSTEM 计划任务触发，不用等登录 Windows
- **同时支持 SEU-ISP 与 SEU-WLAN**：按当前 SSID 自动切换账号与「服务类型」后缀
- **登录后兜底 + 断线自愈**：用户登录时再触发一次，之后每 15 分钟检查一次
- **认证后复核**：查询校园网网关是否确认当前网卡在线，再检查外网
- **避免重复认证**：已在线且外网可达时跳过；切网后重新识别当前连接
- **认证入口发现**：ISP 首次读取学校门户声明的 HTTPS 端口；两种校园 Wi-Fi 遇到接口错误时都可重新发现
- **单实例锁**：两个任务同时被唤醒时只跑一个，不会重复提交
- **直连门户**：从物理 Wi-Fi 网卡连接校内网关，保留学校域名的 HTTPS 证书校验；配好代理放行规则后，**Clash 等 TUN 模式常开也能正常认证**（见下文「和代理软件共存」）
- **顺手关掉「登录到网络」弹窗**：装任务时自动关掉 Windows 那个联网验证弹窗（可一键恢复，见下文）

## 支持的网络与服务类型

| 无线网络 | 实际提交的账号格式 | 说明 |
| --- | --- | --- |
| SEU-ISP（中国移动） | `一卡通号@cmcc` | 电信 `@telecom`、联通 `@unicom` |
| SEU-WLAN（校园用户） | `,0,一卡通号` | 无感知认证前缀，**不带后缀**（实测） |

两个网络是同一个门户（`w.seu.edu.cn`），但账号写法不同，脚本按当前 SSID 自动选。

后缀来自门户自己下发的服务类型列表。`config.json` 的 `profiles` 里按 SSID 写好即可，
连上哪个网络就用哪一份，对应配置留空时继承顶层值。默认只在 SEU-ISP 或 SEU-WLAN 上认证。
默认认证流程会把旧配置中的电信 `@dx` 转成 `@telecom`、联通 `@lt` 转成 `@unicom`，配置文件可继续沿用。
两个网络**一般用同一个密码**；万一不一样，在对应 profile 里单独写 `password` 即可，
留空则用顶层那个 —— 详见下面的「配置文件怎么填」。

## 配置文件怎么填

`config.json` **支持 `//` 和 `/* */` 注释**：程序会先剥掉注释再解析，所以你可以直接在文件里写备注。
放哪儿：和 exe（或 `seu_isp_login.py`）放在同一个目录，`login.log` 也会生成在那里。

```jsonc
{
  "account": "一卡通号",     // ← 登录校园网时输的那个号
  "password": "密码",        // ← 校园网和宽带是同一个密码
  "profiles": [
    {
      "ssid": "SEU-WLAN",      // 校园网：平时连的多数是这个
      "account_prefix": ",0,", // 校园网实测要这个前缀
      "isp_suffix": "",        // 且不带后缀
      "account": "",           // 留空 = 用上面的 account
      "password": "",          // 留空 = 用上面的 password
      "note": "校园网"
    },
    {
      "ssid": "SEU-ISP",       // 运营商宽带（没有的话这条可删）
      "isp_suffix": "@cmcc",   // 移动 @cmcc、电信 @telecom、联通 @unicom
      "account": "",
      "password": "",          // 校园网和宽带密码不一样时填这里
      "note": "运营商宽带（中国移动）"
    }
  ]
}
```

几个要点：

- **`ssid` 必须和 Windows 里显示的无线网络名一致**（大小写无所谓）。确认 `wifi_interface` 是实际无线网卡名，中文 Windows 常见的是 `WLAN`，英文 Windows 常见的是 `Wi-Fi`。
- **`account_prefix`**：最终提交的账号 = `前缀 + 账号 + 后缀`。SEU-WLAN 实测要用 `,0,` 前缀、后缀留空。
- **`password` 留空就用顶层那个**，写 `""` 和删掉这一行等价。
- 门户明确拒绝账号或密码时，日志会记录 `门户拒绝认证`，脚本停止重试。
- 其余参数（接口地址、超时、重试节奏、日志大小、没网时催连 WiFi 等）示例文件里逐条都有注释，一般不用动。

## 原理

脚本按当前 SSID 选择账号格式和 HTTPS 认证路径。查询、提交和复核都从当前物理 Wi-Fi 网卡连接校内网关。

| 网络 | 查询在线状态 | 提交认证 |
| --- | --- | --- |
| SEU-WLAN（初始入口） | `w.seu.edu.cn:443/drcom/chkstatus` | `w.seu.edu.cn:802/eportal/` |
| SEU-ISP（默认端口 804） | `w.seu.edu.cn` 的 `/eportal/portal/online_list` | `w.seu.edu.cn` 的 `/eportal/portal/login` |

使用默认门户地址和 `login_mode: "auto"` 时走上表的流程。自定义 `portal_urls` / `portal_login_base`、显式选择 `portal` / `drcom`，或设置 `campus_wifi_only: false` 时，沿用旧版探测和认证逻辑。

ISP 在没有缓存时会从校内网关的 HTTPS 页面读取端口，并用该网络的页面配置确认认证方式。WLAN 优先使用初始入口。两张网分别把验证可用的入口保存到 `campus_portal_cache.json`，其中只有协议和端口。遇到端口、路径或响应格式错误，会重新发现一次；发现不同入口后先检查在线状态，再决定是否提交。脚本解析学校页面提供的配置，凭据只提交到已校验证书的学校入口。若门户要求未支持的认证方式，请使用浏览器。

## 为什么还要做外网校验

未认证时，外网 HTTP 请求可能被重定向到认证页。默认流程要求校园网网关确认当前网卡在线、微软联网探测返回 `Microsoft Connect Test`，并核对当前 SSID 和网卡。已在线时无需重复提交；状态与外网结果不一致时重新复核。

## 安装

### 方式一：下载打包好的 exe（不用装 Python，推荐）

1. 到 [Releases](https://github.com/JinYihang1011/seu-network-autologin/releases/latest) 下载
   `seu-autologin-windows-x64.zip`，解压到**一个固定目录**（例如 `D:\seu-autologin`）——
   `config.json` 和 `login.log` 都放在 exe 旁边，别放会被清理的临时目录
2. **双击 `1-首次配置并测试.cmd`**：第一次运行会问三个问题 —— 一卡通、密码（校园网和宽带是同一个）、
   有没有运营商宽带（没有就直接回车）；它会自动生成 `config.json` 并立刻试一次认证，
   看到「门户确认该网卡在线，外网探测通过」就说明当前连接可用
3. **双击 `2-安装开机自启.cmd`**（UAC 点「是」）：装好后开机、登录、**切换网络**都会自动认证
   顺带会把 Windows 的「登录到网络」弹窗关掉（原理、代价和恢复方法见
   [关掉「登录到网络」弹窗](#关掉登录到网络弹窗)）
4. 出问题就打开同目录的 `login.log`；包里的 `使用说明.txt` 是同样步骤（写给不用命令行的人）

两个 exe 的区别：`seu-autologin.exe` 带控制台（手动运行能看到输出），`seu-autologinw.exe` 无窗口
（计划任务用，不闪黑框）。命令行等价写法：`seu-autologin.exe --once`、`seu-autologin.exe --init`。
未签名的 exe 首次运行会弹 SmartScreen「未知发布者」，点「更多信息 → 仍要运行」即可。

### 方式二：直接用 Python 脚本

```powershell
git clone https://github.com/JinYihang1011/seu-network-autologin.git
cd seu-network-autologin
copy config.example.json config.json
notepad config.json                 # 填 account / password / isp_suffix
python seu_isp_login.py --once      # 先手动跑一次，确认能认证成功
```

然后同样双击 `install_tasks.cmd`（会弹 UAC，选「是」）注册计划任务：

| 任务名 | 触发条件 | 运行身份 |
| --- | --- | --- |
| `SEU-ISP-AutoLogin-Boot` | 系统启动时（锁屏阶段） | SYSTEM / 最高权限 |
| `SEU-ISP-AutoLogin` | 用户登录后立即 + 每 15 分钟 + **网络变化后约 5 秒** | 当前用户 / 普通权限 |

> Windows 的「快速启动」开启时，「关机再开机」其实是从休眠恢复，不会触发开机触发器，
> 这时由登录任务接上；真正的「重启」才走 Boot 任务。两个任务合起来覆盖各种情况。

## 让校园网自动连接（Windows 侧设置）

这个工具只负责「认证」，**前提是 Windows 先把 WiFi 连上**。很多人卡在这里：`SEU-WLAN`
的配置文件如果设成了「手动连接」，离开 `SEU-ISP` 覆盖范围后电脑不会自己连校园网，自然也就不会自动认证。

检查（管理员 PowerShell）：

```powershell
netsh wlan show profiles name="SEU-WLAN"    # 看 Connection mode
```

- `Connect automatically` = 会自动连，✅
- `Connect manually` = 要手动点，需要改 👇

改成自动连接（管理员 PowerShell）：

```powershell
netsh wlan set profileparameter name="SEU-WLAN" connectionmode=auto
netsh wlan set profileparameter name="SEU-ISP"  connectionmode=auto
```

图形界面等价操作：设置 → 网络和 Internet → WLAN → 管理已知网络 → 选中网络 → 勾上「在范围内时自动连接」。

另外两点值得顺手检查：

- **已知网络的优先级**：`netsh wlan show profiles` 列出的顺序就是优先级（越靠前越优先）。
  如果手机热点排在校园网前面，电脑在宿舍会优先连热点。调整：
  `netsh wlan set profileorder name="SEU-ISP" interface="WLAN" priority=1`
- **本工具的兜底**：`wifi_nudge`（默认开）会在「一个可用网络都没有」时主动执行
  `netsh wlan connect`，按 `profiles` 里的顺序催 Windows 连校园网。

设置好之后，完整链路是：Windows 自动连上 WiFi → 本工具自动认证 → 可以上网。
开机、登录、切换网络（约 5 秒后）都会走这条链路。

## 关掉「登录到网络」弹窗

**装任务时（`2-安装开机自启.cmd`）会自动帮你关掉**，这一节说明原理、代价和恢复方法。

**为什么会有这个弹窗**：每次连上 `SEU-ISP` / `SEU-WLAN`，Windows 自带的「网络连接状态指示器」
（NCSI）都会去请求一次 `http://www.msftconnecttest.com/connecttest.txt`，用它判断这个网络有没有外网。
校园门户把这个请求劫持到登录页，Windows 就认定「这是需要登录的热点」，于是弹通知并**自动打开浏览器**
到门户页面。本工具认证只要 1 秒左右，但弹窗在这一秒之前就已经弹出来了 —— 所以会出现
「脚本很快就登录好了，浏览器还是弹了一下」的现象。

**关掉之后**：Windows 不再做这项探测，即注册表

```
HKLM\SYSTEM\CurrentControlSet\Services\NlaSvc\Parameters\Internet
    EnableActiveProbing : 1（默认）→ 0
```

本工具自己的外网校验请求的是**同一个网址**，不受影响，认证正确性和速度都没有任何变化。

**代价**：Windows 不再知道「这个网络需要登录」。万一认证没成功（比如密码改了、开着 Clash 的 TUN 且未按「和代理软件共存」放行、
门户改版），托盘图标可能仍然显示已连接，也不会再弹窗提醒你 —— 记得看 `login.log`。
另外，如果以后做过「网络重置」或某些大版本更新，这个值可能被改回 `1`，弹窗就会回来，重跑一次即可。

**恢复弹窗**：双击 `4-恢复联网验证弹窗.cmd`（或管理员 PowerShell 跑 `signin_popup.ps1 -Restore`）。
想重新关掉：双击 `3-关闭联网验证弹窗.cmd`。
装任务时**不想要**这一步：管理员 PowerShell 跑 `install_tasks.ps1 -KeepSignInPopup`。

## 和代理软件共存（Clash 等 TUN 模式）

默认认证流程会**从物理 Wi-Fi 网卡直连校内网关的 IP**（如 `10.80.128.2`），不经过系统代理。
但 Clash 一类工具的 **TUN 模式**会接管默认路由和 DNS（fake-ip）：去门户的流量被送进代理隧道，
脚本可能报 `未发现校园网认证门户`，或把 `198.18.x.x`（fake-ip 段）当成自己的源地址，导致认证失败。

两种处理方式，任选其一。

**方式 A：认证期间不开 TUN**（最省事）

- 手动认证时先关 TUN；
- 或让 Clash 晚于开机认证启动（本工具开机时由 SYSTEM 任务先跑）。

**方式 B：给校园网加放行规则，TUN 常开也能认证**

2026-12-03 实测通过（Clash Verge 2.5.10 + 本仓库 v1.0.10）：在 Clash Verge 的「全局扩展脚本」
（`profiles/Script.js`，内容是 `function main(config, profileName) { ... }`）里加下面两段，保存后在 Verge 里重载配置：

```js
function main(config, profileName) {
  // 1) 校园网域名不要走 fake-ip
  config.dns = config.dns || {};
  var filter = Array.isArray(config.dns['fake-ip-filter']) ? config.dns['fake-ip-filter'].slice() : [];
  ['+.seu.edu.cn', '+.msftconnecttest.com', '+.msftncsi.com'].forEach(function (d) {
    if (filter.indexOf(d) === -1) filter.push(d);
  });
  config.dns['fake-ip-filter'] = filter;

  // 2) 校园网域名和校内网段全部 DIRECT
  var prepend = [
    'DOMAIN-SUFFIX,seu.edu.cn,DIRECT',
    'IP-CIDR,10.80.128.2/32,DIRECT,no-resolve',
    'IP-CIDR,10.9.10.100/32,DIRECT,no-resolve',
    'IP-CIDR,10.0.0.0/8,DIRECT,no-resolve'
  ];
  var rules = Array.isArray(config.rules) ? config.rules : [];
  var existing = {};
  rules.forEach(function (r) { existing[r] = true; });
  config.rules = prepend.filter(function (r) { return !existing[r]; }).concat(rules);

  return config;
}
```

几个要点：

- Clash Verge 会用自己的 TUN 设置覆盖脚本里改的 `tun.route-exclude-address`，所以**不用**去动 TUN 排除地址，靠上面的 `DIRECT` 规则就够了。
- 默认 `login_mode: "auto"` + 默认门户地址时，认证走物理网卡和门户 IP，加规则后即可。
- 自定义了 `portal_urls` / `portal_login_base`（旧版流程走域名 `w.seu.edu.cn`）时，TUN 下 DNS 可能仍解析不到，建议还是先关 TUN。
- 验证：`python seu_isp_login.py --once`，日志出现「门户确认该网卡已在线 … 外网探测通过」即正常；想测真实重登，可先 `python logout.py` 注销再跑。

## 验证（不用重启）

```powershell
python seu_isp_login.py --once   # 跑一次认证
```

成功时 `login.log` 会区分本次提交和已经在线的情况：

```
提交 SEU-ISP 认证后，门户确认该网卡在线，外网探测通过
SEU-ISP 门户确认该网卡已在线，外网探测通过，无需重复认证
```

## 配置项

| 键 | 默认值 | 说明 |
| --- | --- | --- |
| `account` | — | **一卡通号**（登录校园网时输的那个号） |
| `password` | — | 密码。**校园网和宽带用的是同一个账号和密码** |
| `isp_suffix` | `@cmcc` | 默认运营商后缀 |
| `profiles` | SEU-ISP→`@cmcc`、SEU-WLAN→`,0,` 前缀 + 无后缀 | 按 SSID 的配置，可各自写 `account` / `password` / `isp_suffix` / `account_prefix` |
| `campus_wifi_only` | `true` | 默认门户配置下按校园 Wi-Fi 使用上表的 HTTPS 接口；`false` 使用旧版流程 |
| `login_mode` | `auto` | 默认配置走新版流程；显式选择 `portal` / `drcom` 时使用对应旧协议 |
| `portal_login_base` | `https://w.seu.edu.cn:801/eportal/` | 旧版流程使用的登录 / 注销接口地址 |
| `max_wait_seconds` | `300` | 单次运行最多等多久（开机时网络可能起得慢） |
| `fast_retry_seconds` / `fast_retry_window_seconds` | `2` / `120` | 旧版流程的快速探测设置 |
| `retry_interval_seconds` | `10` | 默认流程的重试间隔 |
| `wifi_nudge` | `true` | 旧版流程可以主动请求 Windows 连接指定 Wi-Fi |
| `wifi_interface` | `WLAN` | Windows 无线网卡名 |
| `log_file` / `log_max_kb` | `login.log` / `512` | 日志文件，超限自动截断保留后半段 |

## 目录结构

```
seu_isp_login.py        主脚本（Python 3 标准库，无第三方依赖）
config.example.json     配置模板，复制成 config.json 后填自己的账号密码
1-首次配置并测试.cmd    首次运行向导 + 试认证（双击即可）
2-安装开机自启.cmd      注册计划任务（双击，会自动提权）
3-关闭联网验证弹窗.cmd  关掉 Windows 的「登录到网络」弹窗（重装/重跑用）
4-恢复联网验证弹窗.cmd  把上面那个弹窗恢复回来
使用说明.txt            给不用命令行的人看的三步说明
logout.py               旧版门户注销工具
install_tasks.ps1       注册两个计划任务（需管理员）
install_tasks.cmd       双击即可（自动提权）
signin_popup.ps1        关闭/恢复联网验证弹窗的实际逻辑（-Restore 恢复）
build_exe.ps1           用 PyInstaller 自己打包 exe
LICENSE                 MIT
```

## 排查

看 `login.log`：

| 日志 | 含义 |
| --- | --- |
| `门户确认该网卡已在线，外网探测通过` | 当前连接可用 |
| `当前未确认连接 SEU-WLAN 或 SEU-ISP` | 检查当前 Wi-Fi 和 `wifi_interface` |
| `查询在线状态未通过`、`提交认证未通过` 或 `复核在线状态未通过` | 查看失败阶段与 HTTP 状态或错误类型 |
| `重新发现 HTTPS … 入口` | 门户提供了不同的可识别入口，脚本会重新核对在线状态 |
| `门户需要新的认证方式` | 网页使用了当前版本不支持的方式，可用浏览器继续认证 |
| `门户拒绝认证` | 检查一卡通号、密码和运营商后缀 |
| `未发现校园网认证门户` | 请求到不了门户：确认连着校园网；Clash 等工具的 TUN 模式会劫持去门户的路由/DNS——关掉 TUN、让 Clash 晚于认证启动，或按「和代理软件共存」给校园网加 DIRECT 规则 |
| `已有另一个认证实例在运行，本次跳过` | 两个任务同时被唤醒，属正常 |
| 托盘不再弹「需要操作 / 登录到网络」 | 正常，弹窗已按上文关掉；想恢复双击 `4-恢复联网验证弹窗.cmd` |

## 关于速度

实测一次重启（系统事件日志 + `login.log` 对齐）：

| 阶段 | 耗时 |
| --- | --- |
| 内核启动 → 锁屏就绪 | 27 秒（Windows 开机本身） |
| 锁屏就绪 → WiFi 关联成功 | 20 秒（Windows WLAN 服务扫描 / 关联） |
| WiFi 关联 → 认证完成、外网通 | 9 秒（其中门户响应约 6 秒） |

脚本在锁屏就绪的同一秒就启动，一直在每 2 秒探测门户，网络一通就立刻认证——
也就是说等待时间基本都在 Windows 自己把 WiFi 拉起来，脚本不是瓶颈。
`wifi_nudge` 是能做的一点补救：完全没有网络时主动催一次 `netsh wlan connect`。

## 说明与免责

- `config.json` 里是**明文密码**，已加入 `.gitignore`，请勿提交或外传。
- 只在东南大学（SEU）网络环境下验证过；其他学校的 Drcom 门户接口可能不同，
  但接口地址、参数、运营商后缀都可以在 `config.json` 里改。
- 仅供学习和个人便利使用，请遵守学校的网络管理规定。
- 本项目以 MIT 协议开源，见 [LICENSE](LICENSE)。

## 相关项目

动手前后看过这些同类仓库（截至 2026-09 的 GitHub 搜索结果），各有侧重：

| 项目 | 说明 |
| --- | --- |
| [NN708/seu-wlan-login](https://github.com/NN708/seu-wlan-login) | 最流行的 SEU-WLAN 一键登录（Python + iOS 快捷指令），面向一次性登录 |
| [ChenYuWuAi/seu-autologin](https://github.com/ChenYuWuAi/seu-autologin) | Linux（Ubuntu + systemd）版自动登录 |
| [geniezi/SEU-WLAN-LOGIN](https://github.com/geniezi/SEU-WLAN-LOGIN) | OpenWrt 路由器版；用的是同一套 eportal `?c=Portal&a=login` 接口 |
| [PC-DOS/SEU-WLAN-AutoLogin](https://github.com/PC-DOS/SEU-WLAN-AutoLogin) | Windows GUI 工具（VB.NET），同样支持 SEU-WLAN / SEU-ISP |
| [Flynn-woo/seu-campus-autologin-windows](https://github.com/Flynn-woo/seu-campus-autologin-windows) | Windows 开机自启，工程化完整（安装器/CI/Release），但只适配 `10.9.10.100` 门户 |
| [YunfanGoForIt/SEU-OpenWrt-Gateway](https://github.com/YunfanGoForIt/SEU-OpenWrt-Gateway) | OpenWrt 网关方案，含 portal 自动登录与 OpenClash 共存经验 |

本仓库的定位：**Windows 原生 + 双网络按 SSID 自动切换 + Python 标准库零依赖 +
开机（SYSTEM）/登录/每 15 分钟三重触发 + 认证后真实外网校验**。
