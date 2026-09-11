# RootMyS24 Wiki

S24 系列免解锁 Root（CVE-2026-43499）——**不解锁 bootloader、不刷 BL、不熔断 KNOX**。

## 从这里开始

| 页面 | 内容 |
| --- | --- |
| **[必读指南](必读指南)** | 临时 root 的原理，以及**必须先知道的警告**（建议第一次用之前看完） |
| **[载荷与固件](载荷与固件)** | 该选哪个条目？构建号规则：国行 / 外版，同构建可跨机型 |
| **[使用与故障排查](使用与故障排查)** | 完整流程、概率性失败怎么办、Shizuku 掉线、常见问题 |
| **[日志与隐私](日志与隐私)** | 运行日志包含什么、共享方式、如何导出与取回 |

## 下载

最新版本见 [Releases](https://github.com/NanoTurtle1145/root-my-s24/releases/latest)。

## 三句话版本

1. **临时 root**：靠内核漏洞在内存里取得 root，不动 bootloader、不熔断 KNOX，**重启就恢复原样**。
2. **别做永久安装**：不要用 KernelSU 的「安装到系统 / LKM」，不要刷改过的 boot 镜像——锁定 bootloader 上这么做重启可能变砖。
3. **选对构建**：载荷按**内核构建**定标，S24 全系通用、外版之间可互串；构建号不符时 App 会先提示你。

## 相关链接

- 源码与问题反馈：[root-my-s24](https://github.com/NanoTurtle1145/root-my-s24)
- 载荷库（社区共建）：[Root-My-Galaxy-Payloads](https://github.com/BuSung-dev/Root-My-Galaxy-Payloads)
