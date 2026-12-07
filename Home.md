<div align="center">
  <img src="https://raw.githubusercontent.com/austonyan/ZCFE-Union/master/docs/img/readme/banner.svg" alt="郑财校园 Union" width="100%" />
</div>

# 郑财校园 · ZCFE-Union Wiki

**课表、成绩、学习通作业、洗浴、电费 —— 一个 App 装下校园生活。**

原生 Android · 非官方客户端 · 数据只读同步、本地优先

[![Release](https://img.shields.io/github/v/release/austonyan/ZCFE-Union?style=flat-square&color=F82850&label=release)](https://github.com/austonyan/ZCFE-Union/releases/latest)
[![CI](https://github.com/austonyan/ZCFE-Union/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/austonyan/ZCFE-Union/actions/workflows/ci.yml)

当前版本 **v0.3.12** · [下载最新 APK](https://github.com/austonyan/ZCFE-Union/releases/latest)

---

## 从这里开始

| 页面 | 你会看到 |
| --- | --- |
| **[项目简介](项目简介)** | 这个 App 是什么、解决什么问题、设计原则与免责声明 |
| **[功能模块](功能模块)** | 五个 Tab、30 余个页面各自能做什么 |
| **[架构与技术栈](架构与技术栈)** | 分层架构、目录结构、协议客户端与技术选型 |
| **[设计系统](设计系统)** | prism 设计层与 Material 3 Expressive 的落地规则 |
| **[本地构建与开发](本地构建与开发)** | 环境准备、Gradle 命令、本地常量与提交约定 |
| **[发版流程](发版流程)** | 版本号、CHANGELOG、打 tag 与 CI 发布流水线 |
| **[质量与测试](质量与测试)** | 单元测试、设备端测试、lint 门槛与 Baseline Profile |
| **[隐私与安全](隐私与安全)** | 凭证、缓存、只读同步与写操作的边界 |
| **[常见问题](常见问题)** | 安装、空态、通知、构建失败等排查 |

## 功能速览

| 模块 | 能做什么 |
| --- | --- |
| 🏠 **今天** | 今日课程与「正在上课」倒计时；电费、洗浴、空闲教室生活卡；待办聚合 |
| 📅 **课表** | 周视图网格、左右滑动切周、当前时间线；课程地点与教师；上课提醒 |
| 🎓 **教务** | 成绩与 GPA、考试安排、教务通知、学籍档案、教学评价、选课、空闲教室 |
| 📚 **学习通** | 只读同步课程与未交作业；24 / 6 / 1 小时分档提醒；通知中心 |
| 🚿 **洗浴** | 楼栋 / 区域 / 设备四级选择；空闲、排队进度、预约倒计时；本月账本 |
| ⚡ **电费** | 余额、今日 / 近 7 天 / 本月用量；低余额提醒（低于 20 度时每日 20:00） |
| 👤 **我的** | 四套账号独立绑定与体检；凭证中心；提醒中心；设置与关于 |
| 🧩 **桌面组件** | 今天课表、电费余额、今日待办；缓存渲染，点击深链直达 |

五个 Tab：**今天 · 课表 · 教务 · 生活 · 我的**。

## 官方仓库

- 源码：https://github.com/austonyan/ZCFE-Union
- 发布：https://github.com/austonyan/ZCFE-Union/releases
- 问题反馈：https://github.com/austonyan/ZCFE-Union/issues

> 本项目是**非官方**校园生活客户端，与郑州财经学院及任何第三方平台无隶属关系。详见 [隐私与安全](隐私与安全) 与 [项目简介](项目简介)。