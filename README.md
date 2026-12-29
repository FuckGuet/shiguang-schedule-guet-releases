<div align="center">

# 拾光课程表 · GUET 专版

[![Latest Release](https://img.shields.io/github/v/release/FuckGuet/shiguang-schedule-guet-releases?label=Latest%20Release&style=flat-square)](https://github.com/FuckGuet/shiguang-schedule-guet-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/FuckGuet/shiguang-schedule-guet-releases/total?label=Total%20Downloads&style=flat-square)](https://github.com/FuckGuet/shiguang-schedule-guet-releases/releases)
[![License](https://img.shields.io/badge/License-Apache--2.0-blue?style=flat-square)](./LICENSE)

**桂林电子科技大学（GUET）专属定制版** · 基于开源项目 [ShiGuangSchedule/shiguangschedule](https://github.com/ShiGuangSchedule/shiguangschedule) 二次开发

[下载最新版 APK](https://github.com/FuckGuet/shiguang-schedule-guet-releases/releases/latest) · [历史版本](https://github.com/FuckGuet/shiguang-schedule-guet-releases/releases) · [反馈问题](https://github.com/FuckGuet/shiguang-schedule-guet-releases/issues)

</div>

---

## 简介

本仓库为 **拾光课程表 · GUET 专版**（包名：`com.guet.shiguangschedule`）的官方公开发布与更新检查仓库，专门提供正式签名版 Android 安装包（APK）、版本更新日志以及国内加速更新清单（`latest.json`）。

应用采用 **Soft Mist Bento** 柔雾卡片视觉体系与纯净中性单色深浅主题，在完整保留拾光课程表原生课表体验的基础上，深度整合桂电本科生高频校园服务与教务只读查询。

---

## 核心功能一览

### 课表与日常管理
- **周课表与今日课表**：默认展示周末与一屏自适应课表；今日课表支持跟手左右滑动切换前/后一天（带非今日醒目提示）；
- **原生自动同步**：支持桂电统一身份认证导入课表与校园作息，支持 `WorkManager` 后台周期同步与密码失效熔断保护；
- **多形态桌面小组件与日历同步**：提供迷你/紧凑/双日/竖向列表小组件及本地日历 / CalDAV 同步；
- **自由定制**：支持自定义应用启动首页（今日课表 / 周课表 / 桂电 / 我的），支持跟随系统 / 浅色 / 深色一键切换与主题配色定制。

### 桂电校园服务（原生界面 + 统一认证复用）
| 功能模块 | 主要特性 |
|---|---|
| **智慧体育** | 实时查询（阳光跑点位）、历史记录（里程与合格次数总览）、体测成绩三级视图 + 运动处方/演示视频底部抽屉、本地加密人脸照片预览与上传；校内直连 / 校外 WebVPN 自动切换 |
| **智慧课堂** | 我的课程、全校今日与历史回放；B 站风格渐变横屏播放器（无缝续播、左右滑调进度、长按 3x 快进、0.5x~3.0x 七档倍速、内嵌 CC 字幕）、多机位切换、AI 语音全文搜索/点句跳转/导出 TXT、课件 PPT 灯箱 |
| **校园卡余额** | 一卡通实时余额与消费明细查询，**校内直连 + 校外 5G WebVPN 全自动双通道** |
| **后勤报修** | 原生报修单列表、新建报修与相册选图上传 |
| **宿舍电费** | 记住上次宿舍楼栋与房间，独立进程校验后查询电费余额与记录 |
| **空教室查询** | 原生只读查询，支持校区、教学楼、类型、日期与节次（兼容中午偏移）筛选及关键字过滤 |
| **图书馆与地图** | OPAC 馆藏检索、花江校区离线地图缩放检索与楼栋导航、学校常用 HTTPS 网站直达 |

### 本科教务只读查询
- 支持成绩查询、考试安排、已选课程、培养方案、全校开课查询与个人学籍信息只读查询（严格同源校验，不提交任何修改类操作）。

---

## 下载安装与国内加速更新

1. **首次安装**：
   - 前往 [Releases 最新版本](https://github.com/FuckGuet/shiguang-schedule-guet-releases/releases/latest) 下载 `shiguangschedule-v*-android-universal-release.apk`；
   - 若直连 GitHub 较慢，可在下载地址前加上 `https://gh-proxy.org/` 进行国内加速下载。
2. **应用内一键加速更新（推荐）**：
   - 应用启动时自动静默检查新版本，或前往 **「我的 → 更多选项 → 检查更新」** 手动检查；
   - 内置**多节点国内加速镜像池并发测速选优**、**前台服务后台保活**、**断流自动换源 `Range` 断点续传**与实时网速显示；
   - 下载完成后自动执行 **APK SHA-256 完整性强制校验**，通过后直接拉起系统覆盖安装（保留全部课表与本地设置）。

---

## 官方发布签名指纹

所有自 `v2.2.0-guet.48` 起的正式 Release APK 均使用同一套官方签名证书签发，支持直接覆盖升级。下载后可通过以下指纹核验安装包来源真伪：

- **证书 DN**：`CN=ShiguangSchedule GUET, OU=Release, O=FuckGuet, C=CN`
- **证书 SHA-256**：`f5d84460ed2ecc09f94d3f5d58d70c9895baf51bcb979463ab57387fd6f9fb55`
- **证书 SHA-1**：`7a8f97cfe45e373caaac090799f11e33cc3b500f`

同时每个 Release 说明均附带该版本 APK 文件的 64 位 `APK SHA-256` 校验值。

---

## 常见问题（FAQ）

- **Q：校外使用 5G / 移动数据时，智慧体育或校园卡能用吗？**
  - 可以。两者均已适配校内直连与校外 WebVPN（`v.guet.edu.cn`）自动双通道，无需手动配置代理。
- **Q：如何切换浅色 / 深色模式或恢复彩色主题？**
  - 在 **「我的」** 页面顶部可直接一键切换 **跟随系统 / 浅色 / 深色**；默认采用纯净中性单色按钮风格，若需开启壁纸动态取色（Material You）或自定义主题色，可点击右上角 **「主题配色」** 自由调整。
- **Q：覆盖安装时提示「允许安装未知应用」怎么办？**
  - 这是 Android 应用内更新的正常系统授权，在弹窗点击「去授权」打开开关后返回点击「立即安装」即可。

---

## 隐私、安全与合规声明

- **纯本地客户端**：无任何第三方业务后端服务器，所有校园与教务请求均由设备端直连学校官方站点。
- **本地强加密存储**：用户主动保存的统一认证凭据、信任设备票据、服务令牌与人脸照片均使用 **Android Keystore（AES-256-GCM）** 本地加密存储，并已从系统云备份与设备迁移中排除；退出登录时一键清除全部凭据与子服务会话。
- **开源许可与致谢**：本项目基于上游开源项目 [ShiGuangSchedule/shiguangschedule](https://github.com/ShiGuangSchedule/shiguangschedule)（Apache License 2.0）进行二次开发，上游基础代码及版权归原作者所有，遵循 [Apache License 2.0](./LICENSE)。
- **免责声明**：
  - 本软件仅供个人学习、技术交流与日常课表辅助使用，严禁用于任何商业或违规用途；
  - 本软件为独立第三方个人作品，与桂林电子科技大学及任何高校或官方机构无隶属、合作或授权关系；
  - 使用本软件所产生的一切操作后果与相关责任均由使用者本人自行承担。