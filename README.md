# NFL Free Agent Tracker

> NFL 自由球员追踪平台 - 一站式签约动态、球员数据、合同信息查询工具

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)

## 🏈 项目简介

NFL Free Agent Tracker 是一个专为 NFL 球迷打造的自由球员追踪平台。实时展示联盟32支球队的签约动态，提供球员资料、数据统计、合同详情等全面信息。

**在线演示：** http://43.156.218.110:18080/nfl-free-agent-tracker/

## ✨ 功能特性

### 核心功能
- 📊 **数据看板** - 签约总数、总金额、剩余自由球员、平均合同
- 🔍 **智能筛选** - 按位置、状态、球队筛选 + 关键词搜索
- 🏈 **球员卡片** - 资料简介 + 数据统计 + 合同详情
- 👤 **详情弹窗** - 完整合同信息、保障金额、年均薪资
- 🏟️ **球队视图** - 32支球队签约情况一览
- 🌐 **多语言支持** - 中英文切换

### 球员数据
- 30+ 真实球员样本数据
- 32 支 NFL 球队完整信息
- 合同金额、年限、保障金
- 位置专属数据统计（QB/RB/WR/DE/CB等）

### 用户体验
- 暗色主题，护眼舒适
- 响应式设计，适配多端
- 流畅动画效果
- 实时 LIVE 状态指示

## 🛠️ 技术栈

| 技术 | 说明 |
|------|------|
| HTML5 | 页面结构 |
| CSS3 | 样式与动画 |
| Vanilla JS | 交互逻辑 |
| 无框架 | 纯原生实现，轻量高效 |

## 📁 项目结构

```
nfl-free-agent-tracker/
├── index.html          # 主页面（单页应用）
├── README.md           # 项目说明
├── DEVELOPMENT.md      # 开发手册
└── MVP.md              # MVP需求文档
```

## 🚀 快速开始

### 本地运行

```bash
# 进入项目目录
cd nfl-free-agent-tracker

# 方式1: 直接打开浏览器
open index.html

# 方式2: 使用本地服务器
python3 -m http.server 8080
# 访问 http://localhost:8080
```

### 部署

项目为纯静态单页应用，可直接部署到：
- Nginx / Apache
- Vercel / Netlify
- GitHub Pages
- 任何静态文件服务器

## 📊 数据说明

当前版本使用模拟数据，包含：
- 30+ 球员信息
- 32 支球队数据
- 合同信息与统计数据

**数据来源规划：**
- Spotrac - 薪资合同数据
- OverTheCap - 薪资空间
- NFL Official - 球员资料
- ESPN - 新闻动态

## 🗺️ 路线图

### v1.1 计划
- [ ] 接入真实数据 API
- [ ] 添加新闻动态模块
- [ ] 球员对比功能
- [ ] 薪资空间可视化

### v2.0 计划
- [ ] 用户系统
- [ ] 关注/收藏功能
- [ ] 邮件/推送通知
- [ ] 移动端 App

## 📄 许可证

MIT License

## 👥 贡献

欢迎提交 Issue 和 Pull Request！

---

**Made with ❤️ by AO Studio**