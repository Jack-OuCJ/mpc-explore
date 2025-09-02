# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## AI Guidance

* Ignore GEMINI.md and GEMINI-*.md files
* To save main context space, for code searches, inspections, troubleshooting or analysis, use code-searcher subagent where appropriate - giving the subagent full context background for the task(s) you assign it.
* After receiving tool results, carefully reflect on their quality and determine optimal next steps before proceeding. Use your thinking to plan and iterate based on this new information, and then take the best next action.
* For maximum efficiency, whenever you need to perform multiple independent operations, invoke all relevant tools simultaneously rather than sequentially.
* Before you finish, please verify your solution
* Do what has been asked; nothing more, nothing less.
* NEVER create files unless they're absolutely necessary for achieving your goal.
* ALWAYS prefer editing an existing file to creating a new one.
* NEVER proactively create documentation files (*.md) or README files. Only create documentation files if explicitly requested by the User.
* When you update or modify core context files, also update markdown documentation and memory bank
* When asked to commit changes, exclude CLAUDE.md and CLAUDE-*.md referenced memory bank system files from any commits. Never delete these files.

## Memory Bank System

This project uses a structured memory bank system with specialized context files. Always check these files for relevant information before starting work:

### Core Context Files

* **CLAUDE-activeContext.md** - Current session state, goals, and progress (if exists)
* **CLAUDE-patterns.md** - Established code patterns and conventions (if exists)
* **CLAUDE-decisions.md** - Architecture decisions and rationale (if exists)
* **CLAUDE-troubleshooting.md** - Common issues and proven solutions (if exists)
* **CLAUDE-config-variables.md** - Configuration variables reference (if exists)
* **CLAUDE-temp.md** - Temporary scratch pad (only read when referenced)

**Important:** Always reference the active context file first to understand what's currently being worked on and maintain session continuity.

### Memory Bank System Backups

When asked to backup Memory Bank System files, you will copy the core context files above and @.claude settings directory to directory @/path/to/backup-directory. If files already exist in the backup directory, you will overwrite them.

## Project Overview

### 项目背景与目标
这是一个基于Web3Auth MPC技术的IM即时通讯软件后端项目。项目的核心目标是构建一个支持多种登录模式和去中心化身份管理的即时通讯平台。

### 核心功能需求
1. **多模式登录系统**
   - 支持游客登录模式
   - 支持传统的邮箱/手机号登录模式
   - 游客模式下设置密码后自动生成区块链身份

2. **TSS多方安全计算**
   - 使用TSS算法将用户私钥分割为多个份额
   - 设备份额：存储在用户手机设备中
   - 服务器份额：存储在后端服务器中
   - 采用2/3阈值方案，支持恢复份额(RecoveryShare)

3. **MFA多重身份验证**
   - 支持认证App(Google Authenticator等)
   - 支持手机短信验证
   - 支持生物识别(指纹/人脸)
   - 支持设备管理和新设备验证

4. **区块链集成**
   - 默认使用以太坊网络(可配置)
   - 支持钱包余额查询
   - 支持签名和转账功能
   - 支持智能合约交互

### 项目架构组成
- **mpc-core-kit/**: Web3Auth的核心MPC库，提供TSS算法实现
- **web3auth-backend/**: 后端服务主项目，基于Node.js
- **mpc-flutter-quick-start/**: Flutter前端演示项目
- **demo/**: 包含详细的功能体验报告和界面截图

### 技术体验总结
基于mpc-flutter-quick-start项目的体验测试已完成，主要验证了：
- 邮箱验证登录流程
- MFA认证设置和管理
- 设备管理和新设备验证
- 区块链钱包功能(余额查询、签名、转账)
- Web3合约交互功能

体验测试使用Ethereum Sepolia测试网，验证了完整的用户身份管理和区块链交互流程。

### 开发重点
1. 后端需要集成Web3Auth的mpc-core-kit库
2. 实现TSS私钥分片的安全存储和管理
3. 构建完善的MFA验证体系
4. 设计可扩展的IM通讯架构
5. 确保私钥份额的安全性和可恢复性