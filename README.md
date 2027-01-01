# CLX-S20L ImmortalWrt 25.12（闭源 mt_wifi）

本仓库用于构建 **CLX-S20L**（MT7986A / 2G RAM / 128G eMMC / 5×千兆口 / Wi-Fi 6）的 ImmortalWrt 25.12 固件，基于 `chasey-dev/immortalwrt-mt798x-rebase` 的 25.12 分支快照，设备配置为 `clx_s20l`，设备树使用 `target/linux/mediatek/dts-ext/mt7986a-clx-s20l.dts`（及 `mt7986a-clx-s20-common.dtsi`）。

## 构建说明

- Release 标签：`clx-s20l-immortalwrt-r<N>`
- 内核：Linux 6.12
- 无线：闭源 MTK `mt_wifi 7.6.7.3` + `mtwifi-cfg`（不使用开源 mt76）
- 分区：沿用 S20L 原厂 GPT 的 p1–p4，p5 扩为 4096 MiB，p6 后移；适用于 `last_usable_lba = 239682559` 的 S20L eMMC 几何
- 默认 LAN：`192.168.8.1/24`，默认密码 `password`
- LuCI 主题：Pulse（默认）/ Cream / Rose
- 预装插件：block-mount、luci-app-diskman、ttyd（菜单在“系统→终端”）、luci-mod-system 及常用 kmod
- 仅适用于 **CLX-S20L**，不能与 S20P / S20M 固件混刷

---

# ImmortalWrt - MT798x

```
This repository is worked on ImmortalWrt with MTK OpenWrt Feeds patches imported.
```

## Commit Cutoff Revisions

### ImmortalWrt: [8ad73ba](https://github.com/immortalwrt/immortalwrt/commit/8ad73ba681cad9344e94cd4ca2093d681fe28471)

```
projectsmirrors: drop dead kernel mirror

Signed-off-by: Tianling Shen <cnsztl@immortalwrt.org>
(cherry picked from commit 6e4641e185d08dc48298c32157fbcb12aa831d08)
```

### MTK OpenWrt Feeds: [dc15e8a](https://github.com/mediatek/mtk-openwrt-feeds/commit/dc15e8aadeace4d739cade5d11907559b9bb1bcc)

```
[kernel-6.12][common][eth/ppe][Fix build warnings and errors for 32-bit and config compatibility]

[Description]
Fix build warnings and errors for 32-bit and config compatibility.
 - Fix build error without CONFIG_XFRM.
 - Fix 64-bit division by using div64_u64().
 - Fix printf format warning by casting addr to unsigned long long.
 - Guard usxgmii debugfs entry with CONFIG_PCS_MTK_USXGMII.

[Root Cause]
N/A

[Solution]
N/A

[How to Verify]
N/A

[Info to Customer]
N/A


Change-Id: I97a527f70bd320612c211206602e622fc6cf6fff
```

### l1parser: [081bb31](https://github.com/chasey-dev/l1parser/commit/081bb31211efc74594d25bfd1bb5811f3408a205)

```
feat(ucode): add get all device map support
```
## About External Devices HNAT
> [!WARNING]
> Current HNAT support for external devices is basic and lack of complete test for various types. Please use with caution.

> [!IMPORTANT]
> Please keep interface `rxppd` in your bridge device (e.g. `br-lan`) while using external device HNAT.

### Support Matrix:
|               |  Ext as WAN   | Ext as LAN                |
|   :----:      |   :----:      | :----:                    |
|  **Ethernet** |      ✔️       |   ❌                     |
| **AP/ApCli**  |      ✔️       |   ⚠️(**Untested**)       |

## Acknowledgements
HNAT support for external devices is adapted from [Padavanonly's repo](https://github.com/padavanonly/immortalwrt-mt798x-6.6). 