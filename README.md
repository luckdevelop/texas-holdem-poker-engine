# texas-holdem-poker-engine| 开源德州扑克现金桌游戏平台与多人实时对战引擎（支持房间管理、实时WebSocket通信、公平发牌算法与筹码结算）
> 一个德州扑克现金桌平台系统的后端引擎，支持多桌现金游戏、代理模式，可接入 Web / H5 / APP / 小程序等多端。 
A scalable real-time poker cash game platform designed for multiplayer systems and continuous gameplay.
# Texas Hold'em Cash Game Tables |Texas Cash Game Platform|德州扑克现金桌平台|德州扑克现金桌

> 本地平台、俱代理、Web / APP / 小程序的统一“现金桌 ”后端
> 

> Professional-grade Texas Hold'em cash game platform  
> 专业级德州扑克现金桌平台

[![Platform](https://img.shields.io/badge/Platform-Texas%20Hold'em%20Cash%20Tables-blue)]()
[![Languages](https://img.shields.io/badge/Languages-15%2B%20Languages-green)]()
[![Partnership](https://img.shields.io/badge/Partnership-Open-brightgreen)]()

---

## 🎯 What We Provide / 我们提供什么

| 中文 | English |
| :--- | :--- |
| 经典德州现金桌 | Classic cash game tables |
| 极速桌（快速折叠） | Fast-fold / Rush & Cash |
| 德州牛仔 | Texas Cowboy |
| MTT 多桌锦标赛 | MTT tournaments |
| 单座赛（SNG） | Sit & Go (SNG) |
| 赏金猎人赛 | Bounty Hunter |
| 完整现金桌后台管理系统 | Complete cash game backend |
| 代理分润系统 | Agent commission system |
| 防作弊系统 | Anti-cheat system |
| 24小时运维支持 | 24/7 technical support |

## 项目亮点（Highlights）

- ✅ **多桌现金游戏**  
  - 支持 6~9 人一桌现金桌，自动配桌、自动结算  
  - 支持多桌并行、多盲注、多底池结构  
- ✅ **俱乐部与代理解**   
  - 代理解/分润模型，支持多层级代理解结构  
- ✅ **安全与风控**  
  - 内置防作弊结构，可对接外部风控系统  
- ✅ **多端支持**  
  - 通过 HTTP / WebSocket 提供统一 API，可为多平台提供游戏服务  
- ✅ **可扩展性**  
  - 模块化设计，支持 SNG / MTT、短牌、AOF 等新玩法扩展
  - 
> **⚠️ 免责声明 / Disclaimer**：  
> 本项目严格用于 **游戏开发技术学习、状态机与比牌算法研究、以及本地单机/局域网娱乐测试**，不含任何真实货币支付通道、资金结算或商业运营模块，请勿用于任何违反当地法律法规的用途。  
> *This repository is strictly for educational, software architecture research, and non-commercial local testing purposes only. It contains no real-money payment gateways or gambling services.* 

## 一、项目定位（Project Positioning）

本仓库  是：  
- 德州平台的核心后端服务  
- 支持多桌现金游戏、代理模式  
- 适用于：  
  - 本地/区域德州平台  
  - 俱乐部运营方  
  - Web / APP / 小程序平台接入  

This repo is a **Texas Hold'em cash game backend engine** for:  
- Multi-table cash games  
-  agent systems  
- Integration with Web / APP / Mini‑apps.
## 技术架构（Tech Stack）

- 服务端：`C++ / 
- 通信协议：`WebSocket / TCP / HTTP API`  
- 依赖数据库：`MySQL 
- 适用端：Web（H5）、APP（Android / iOS）、小程序  

---

## 功能模块说明（Function Modules）

- `core/`：牌局引擎、手牌评估、规则校验  
- `cash-tables/`：现金桌、牌局状态机、底池管理、自动结算    
- `agent/`：代理解分润、代理解报表  
- `api/`：对外接口，可接入多端平台

### 🌍 Multi-Language / 多语言支持

简体中文 · English · ไทย · Tiếng Việt · Bahasa Indonesia · 日本語 · 한국어 · Bahasa Melayu · Русский · Français · Deutsch · العربية · Español · Português

*(15+ languages supported / 支持15种以上语言)*

---

---

## 📞 Contact / 联系方式

- **Telegram**: @zengyue94



## 🎮 Platform Preview /产品截图

- Game lobby UI  
- Cash table interface  
- Player interaction  
- Admin panel
<img width="632" height="1068" alt="53bc86343070a0b0997731be95505f0f" src="https://github.com/user-attachments/assets/b2b5f4bf-59e3-484f-a0c0-043edfbc0fda" />
<img width="618" height="1057" alt="c427c766defea1fb5ebf7fa2991418ed" src="https://github.com/user-attachments/assets/a3eaf9b6-52ab-44bd-a212-87f5f1027f4f" />
<img width="625" height="1091" alt="a6fb5dd4440f66ca8ea6152e890aae6c" src="https://github.com/user-attachments/assets/5622100b-0126-410f-bdc6-24056ff47ae1" />



<img width="616" height="1071" alt="QQ_1776682693032" src="https://github.com/user-attachments/assets/624967c2-4336-4655-ae1b-e56661deff1d" />
<img width="615" height="1059" alt="QQ_1776682679531" src="https://github.com/user-attachments/assets/31818f75-4627-4cb6-91fe-791d9eccefb3" />
<img width="603" height="1059" alt="QQ_1776682665449" src="https://github.com/user-attachments/assets/6e84697c-aa31-4c0a-8df2-5372137acd0f" />
<img width="621" height="1047" alt="QQ_1776682652566" src="https://github.com/user-attachments/assets/3434263a-842a-4d13-b5b3-c810aa71fdd1" />
<img width="613" height="1065" alt="QQ_1776682824602" src="https://github.com/user-attachments/assets/ef387434-c4b3-4dbd-a5d9-b2e36ed05c50" />
<img width="610" height="1063" alt="QQ_1776682810176" src="https://github.com/user-attachments/assets/83afed71-ea38-4f39-9644-4021598eb428" />
<img width="590" height="1062" alt="QQ_1776682720658" src="https://github.com/user-attachments/assets/ab265b19-fad1-4678-aa8a-e469d261dc29" />


## 📂 Repository Purpose / 仓库说明

> This repository is a cooperation entrance.  
> **Full source code, deployment guide, and demo access are provided after signing NDA.**  
>  

## 快速上手

1. 克隆仓库  

   ```bash
   git clone https://github.com/ttpoker/texas-cash-game-platform.git
   cd texas-cash-game-platform
   ```

2. 安装依赖（按技术栈）  

   ```bash
    sh build  
   ```
3. 配置文件  

   ```bash
   cp config/config.example.yml config/config.yml
   ```  
   编辑 `config.yml`，配置数据库、日志、端口。

4. 启动服务端  

   ```bash
   npm run start
   ```

5. 多端接入  
   - 配置服务端 URL 到 Web / APP / 小程序，通过 API / WebSocket 接入。  

## 测试用例说明

- test/core/  
  - 手牌评估测试：验证顺子、同花、葫芦、同花顺等组合是否正确评估  
  - 边池拆分测试：多 all‑in、多玩家，边池是否正确分配  

- test/cash-tables/  
  - 多桌测试：2~6 人一桌，多桌并行，结算是否正确  
  - 俱乐部房间测试：俱乐部专属房间，玩家是否只能俱乐部内进出  
## 💰 Cash Game System

- Real-time table join/leave  
- Blind & betting system  
- Player balance management  
- Continuous gameplay loop
## 🧠 Core Architecture

- State machine driven game flow  
- Server-authoritative logic  
- Real-time synchronization  
- Anti-cheat mechanisms
## ⚡ Platform Capabilities

- Multi-table support  
- High concurrency handling  
- Scalable backend architecture  
- Modular game system
scalable real-time poker cash game platform

## ❓ FAQ / 常见问题

**Q: 现金桌支持多少玩家同时在线？**  
A: 单桌最多9人，支持无限开桌，服务器架构支持横向扩展。

**Q: 抽水比例可以自定义吗？**  
A: 可以。所有现金桌参数（抽水%、封顶、时间银行等）均可在后台配置。

**Q: 源码是什么技术栈？**  
A: 【后端：C++，后台：Java ，数据库：MySQL，前端：Unity】




---

© poker – Professional Texas Hold'em Cash Game Platform  
© poker – 专业德州扑克现金桌平台

# Texas Cash Game Platform（精简版）

本仓库是 德州现金平台的后端引擎，可支持：  
- 多桌现金游戏  
- 代理模式  
- Web / H5 / APP / 小程序多端接入  

已支持：多桌现金、俱乐部、代理解、防作弊结构，可商用授权、区域代理、联合运营授权。  
LICENSE

本仓库代码仅供授权客户在签署 NDA 与商业协议后使用，严禁未经许可的商业使用、倒卖与再授权。
