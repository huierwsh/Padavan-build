# Padavan-build

小米路由器青春版（MI-NANO / MT7628 / 16MB NOR / 64MB RAM）的 Padavan 固件自动编译仓库，**AP（无线接入点）专用精简版**。

仓库里只有 `.github/workflows/build-padavan.yml` 一个文件，源码和工具链都在运行时拉取，不存副本。

> 本仓库是 2026-12-04 新建的**独立仓库**，与旧仓库 `huierwsh/Padavan-old`（fork 自 `chongshengB/Padavan-build`）无 fork 关系。历史发布已全部搬至本仓库 Releases。

## 怎么出固件

1. Actions → `Build MI-NANO (padavan-ng)` → 右上角 **Run workflow**，分支 `main`
2. 等 10~20 分钟（首次拉容器和工具链慢）
3. 产物两份：
   - **Releases**：tag `mi-nano-<日期>-<run号>`，直接下 `.trx`
   - **Artifacts**：固件 + `build-log-*` 完整编译日志

只挂了 `workflow_dispatch`，不点按钮不编、不发版。

## 历史版本

| tag | 体积 | 说明 |
| --- | --- | --- |
| `mi-nano-20261202-19` | 7.06MB | 旧仓库时代的纯上网版，插件全关 |
| `mi-nano-20261204-20` | 5.74MB | AP 精简版首版（本仓库口径的来源） |

两条已在 2026-12-05 从旧仓库连同二进制资产迁移过来。完整的提交演进史与当时构建日志在 `huierwsh/Padavan-old` 里。

## 固件口径

- 源码上游：`TW641/padavan-ng` 的 `master`（3.4 树）
- 编译环境：预构建容器 `registry.gitlab.com/hadzhioglu/padavan-ng`，跑在 `ubuntu-24.04`
- 交叉工具链：从 GitLab packages 拉 `toolchain.tzst` 解到 `padavan-ng/toolchain/`
- 机型模板：`trunk/configs/templates/xiaomi/mi-nano.config`

### 相对模板的改动

剔除 17 项（AP 场景用不上）：

`CIFS`、`TCPDUMP`、`OPENVPN`、`EOIP`、`EAP_PEAP`、`DNSCRYPT`、`DOH`、`STUBBY`、`QUIC`、`DDNS_SSL`、`XUPNPD`、`WPAD`、`SHORTCUT_FE`、`SFTP`、`OPENSSL_EXE`、`IMQ`、`IFB`。

保留：`OPENSSH`（SSH）、`HTTPS` + `OPENSSL`（加密后台）、`CURL`、`LUA`、`IPSET`、`ZRAM`（64MB 内存很需要）、`LANG_CN`、IPv6。

实测 trx 体积 **5.74MB**（剔除前 7.06MB）。

## 刷机与使用

- 后台「系统管理 → 固件升级」传 `.trx`，或 U-Boot 恢复模式
- 从其他固件（含官方、老 Padavan、hiboyhiboy 版）过来时不要保留配置
- 刷完当 **AP** 用：关 DHCP、LAN 口接到主路由，管理 IP 改到主路由同网段或固定一个空闲地址

## 想改就改这里

| 需求 | 改哪里 |
| --- | --- |
| 加回某个插件 | `Select MI-NANO config` 步骤里把对应项从 `for k in ...` 列表删掉 |
| 换机型 | `cp configs/templates/xiaomi/mi-nano.config` 路径与 job 名 |
| 换上游分支 | `env.SOURCE_REPO` / `env.SOURCE_BRANCH` |
| 改 Release 命名 | `Publish release` 步骤的 `tag` / `name` |

## 关于 4.4 内核

MT7628 的无线驱动是 MTK 闭源二进制，按 3.4 内核 ABI 编译，无法直接搬到 4.4；`TW641/padavan-4.4` 也完全没有 7628 板子（全为 MT7621）。想要新内核 + 开源驱动只能整机换 OpenWrt（`mt76` + CAKE）。

## 相关仓库

- `huierwsh/Padavan-old`：本仓库的前身（fork 自 `chongshengB/Padavan-build`），只读归档，保留旧提交演进史与 Actions 日志；今后不再发布
- `huierwsh/padavan`：小睿 M1（RT-N56UB1-M1 / MT7621 / 4.4 内核）流水线，另一个独立项目
- `TW641/padavan-ng`：本仓库固件源码上游
