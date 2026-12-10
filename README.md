<div align="center">

# ♠️ H5 德州扑克常规桌与德州现金桌源码|德州源码 | H5 Texas Hold'em Ring Game Engine

** H5 德州扑克常规桌（现金桌）与实时联机对战引擎**  
*An open-source, mobile-first H5 Texas Hold'em ring-game engine featuring real-time WebSocket synchronization, dynamic seat management, and multi-way side-pot calculation.*

[![GitHub Stars](https://img.shields.io/github/stars/luckdevelop/texas-holdem-poker-engine?style=for-the-badge&color=gold)](https://github.com/luckdevelop/texas-holdem-poker-engine/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/luckdevelop/texas-holdem-poker-engine?style=for-the-badge&color=blue)](https://github.com/luckdevelop/texas-holdem-poker-engine/network/members)
[![GitHub Issues](https://img.shields.io/github/issues/luckdevelop/texas-holdem-poker-engine?style=for-the-badge&color=green)](https://github.com/luckdevelop/texas-holdem-poker-engine/issues)
[![License](https://img.shields.io/github/license/luckdevelop/texas-holdem-poker-engine?style=for-the-badge)](LICENSE)

[核心特性](#-核心特性--key-features) • [界面预览](#-界面预览--ui-preview) • [目录结构](#-目录结构--project-structure) • [快速启动](#-快速启动--quick-start)

</div>

---

> **⚠️ 免责声明 / Disclaimer**：  
> 本项目严格用于 **游戏开发技术学习、状态机与比牌算法研究、以及本地单机/局域网娱乐测试**，不含任何真实货币支付通道、资金结算或商业运营模块，请勿用于任何违反当地法律法规的用途。  
> *This repository is strictly for educational, software architecture research, and non-commercial local testing purposes only. It contains no real-money payment gateways or gambling services.*

---

## 📖 项目概述 / Overview

**Texas Hold'em Poker Engine** 是一套专为 **移动端 H5（HTML5 / Web）** 打造的德州扑克常规盲注桌（Ring Game / Blind Table）完整对战引擎。前端采用主流移动端竖屏交互布局，手机浏览器与 WebView 免安装即可流畅运行。

项目完整实现了标准常规桌的工程闭环，涵盖**任意时刻动态入座与离座（Drop-in / Drop-out）、盲注轮转与补码管理、多人全下（All-in）主边池精准拆分、弱网断线重连状态恢复以及完整牌谱回放**，可直接用于 H5 棋牌架构学习、规则引擎测试或二次开发。

---

## ✨ 核心特性 / Key Features

- **📱 纯正 H5 移动端竖屏交互 (Mobile-First H5 UI)**：
  深度适配 iOS / Android 手机浏览器与内嵌 WebView，支持单手快捷加注滑块、筹码动态飞行、行动倒计时提示与自适应屏幕缩放。
- **🪑 常规桌动态入座与盲注流转 (Ring Game & Blind Management)**：
  支持 2–9 人标准常规桌，玩家可随时加入空位、自动补码（Auto-Rebuy）、留座离桌（Sit Out）或随时结算离场，精准处理大小盲注（SB/BB）轮转与补盲规则。
- **⚡ 毫秒级 7 选 5 牌型评估与多边池算法 (Hand Evaluator & Side-Pot Engine)**：
  内置高性能牌力评估器，完美处理多人不同筹码量 All-in 时的主池（Main Pot）与多级边池（Side Pots）拆分及平局分池（Split Pot）。
- **🔌 低延迟 WebSocket 实时同步与断线重连 (Realtime Sync & Snapshot)**：
  基于严谨的有限状态机（`Waiting` → `Pre-Flop` → `Flop` → `Turn` → `River` → `Showdown`），支持客户端断线重连后秒级恢复当前牌桌快照。
- **📊 完整牌谱回放与防伙牌基础校验 (Hand History & Fair Play)**：
  自动记录每手牌完整行动轨迹与虚拟积分流水，内置同桌 IP / 设备特征检测示例逻辑。
- **🌍 繁简中英多语言支持 (i18n Ready)**：
  默认内置**简体中文、繁體中文、English**语言配置，方便面向不同地区用户直接切换。

---

## 📸 界面预览 / UI Preview

<img width="568" height="964" alt="005" src="https://github.com/user-attachments/assets/aa812166-0b4e-41dc-9483-08a22107698d" />
<img width="576" height="972" alt="003" src="https://github.com/user-attachments/assets/e0e1deb2-027d-4f22-ac74-9bd7632b1b46" />
<img width="592" height="958" alt="001" src="https://github.com/user-attachments/assets/e8ec5db5-8c83-4054-adce-57f6818257e1" />
<img width="1216" height="2048" alt="图片信息 (9)" src="https://github.com/user-attachments/assets/a7f71e5d-991b-48d8-8a71-531d25691979" />
<img width="613" height="1065" alt="QQ_1776682824602" src="https://github.com/user-attachments/assets/4fc7f855-0756-4d26-b871-8c2c477bc9bf" />

---
## 🤝 沟通


Telegram: @zengyue94 

邮箱：zengyu072309@gmail.com


## 📂 目录结构 / Project Structure

```text
texas-holdem-poker-engine/
├── client-h5/               # H5 移动端竖屏前端工程 (大厅 / 牌桌 / 动画组件)
├── server/                  # 游戏核心服务端
│   ├── engine/              # 德州扑克状态机、比牌算法与主边池拆分引擎
│   ├── room/                # 常规桌管理、动态入座/离座与盲注轮转模块
│   └── gateway/             # WebSocket 通信网关与断线重连快照服务
├── shared/                  # 前后端通用协议定义与常量配置
├── docs/                    # 架构说明文档与预览截图
└── docker-compose.yml       # 一键容器化部署配置


## 🛠️ 技术栈 / Tech Stack
H5 客户端 / Frontend：[unity]

游戏服务端 / Backend：[c++]

通信协议 / Protocol：WebSocket / JSON（或 Protobuf）

数据与缓存 / Storage：[e.g., Redis + MySQL / SQLite]

容器部署 / DevOps：Docker & Docker Compose

## 🚀 快速启动 / Quick Start
本地源码运行 (Local Setup)
# 1. 克隆仓库到本地
git clone [https://github.com/luckdevelop/texas-holdem-poker-engine.git](https://github.com/luckdevelop/texas-holdem-poker-engine.git)

# 2. 进入项目目录
cd texas-holdem-poker-engine

# 3. 安装依赖
npm install

# 4. 复制环境变量配置并启动服务
cp .env.example .env
npm run dev
启动成功后，使用手机浏览器或桌面浏览器开启手机竖屏调试模式，访问 http://localhost:3000 即可进入 H5 大厅体验。

## 🏗️ 系统架构 / Architecture
┌─────────────────────────┐    WebSocket / WSS    ┌───────────────────────────┐
│   H5 Mobile Client      │ ◄───────────────────► │  Gateway & Room Router    │
│ (iOS / Android / Web)   │                       └─────────────┬─────────────┘
└─────────────────────────┘                                     │
                                        ┌───────────────────────┼───────────────────────┐
                                        ▼                       ▼                       ▼
                             ┌─────────────────────┐ ┌─────────────────────┐ ┌─────────────────────┐
                             │  Ring Table Manager │ │  Poker State Engine │ │  Stats & Replay Log │
                             │ - Dynamic Seat/Rebuy│ │ - 7-Card Evaluator  │ │ - Hand History      │
                             │ - Blind Rotation    │ │ - Multi-Side-Pot    │ │ - Virtual Points    │
                             └──────────┬──────────┘ └──────────┬──────────┘ └──────────┬──────────┘
                                        │                       │                       │
                                        └───────────────────────┼───────────────────────┘
                                                                ▼
                                                   ┌─────────────────────────┐
                                                   │    Redis  &  Database   │
                                                   └─────────────────────────┘


## 📄 开源协议 / License
本项目基于 MIT License 开源，欢迎 Star ⭐、Fork 与技术交流。

