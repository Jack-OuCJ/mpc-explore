# MPC-Core-Kit 后端服务器可行性验证计划

## 项目概述

基于对Web3Auth mpc-core-kit的深度技术分析，本计划旨在验证其作为IM即时通讯软件后端核心组件的可行性。分析结果表明mpc-core-kit具备原生的Node.js支持、完整的TSS功能和丰富的MFA支持，完全满足项目需求。

### 核心目标
- 验证mpc-core-kit在服务器端的完整功能
- 构建基于TSS技术的后端服务原型
- 实现游客登录到正式用户的完整流程
- 验证MFA多重身份验证的后端集成
- 测试与Flutter前端的API对接

### 技术可行性评估结果
✅ **高度可行 - 强烈推荐**
- 原生服务器端支持 (`uxMode: "nodejs"`)
- 完整的TSS 2/3阈值签名方案
- 丰富的MFA支持(最多10个认证因子)
- 灵活的存储架构(支持自定义数据库集成)

---

## 第一阶段：技术验证 (1-2天)

### 1.1 环境搭建
**时间估算**: 0.5天

- [ ] 创建后端服务器目录结构
- [ ] 安装mpc-core-kit及相关依赖包
  ```bash
  npm install @web3auth/mpc-core-kit
  npm install @toruslabs/tss-dkls-lib @toruslabs/tss-frost-lib
  ```
- [ ] 配置Node.js + TypeScript开发环境
- [ ] 设置基础的Express/Fastify框架

### 1.2 核心功能验证
**时间估算**: 1-1.5天

- [ ] **Node.js模式初始化验证**
  ```typescript
  const mpcCoreKit = new Web3AuthMPCCoreKit({
    uxMode: "nodejs",
    // ... 其他配置
  });
  ```

- [ ] **TSS密钥生成和分片功能测试**
  - 验证2/3阈值方案的密钥生成
  - 测试设备份额、服务器份额、恢复份额的管理
  - 验证密钥重构和签名功能

- [ ] **自定义存储接口集成**
  ```typescript
  class CustomAsyncStorage implements IAsyncStorage {
    async getItem(key: string): Promise<string | null> { /*...*/ }
    async setItem(key: string, value: string): Promise<void> { /*...*/ }
  }
  ```

- [ ] **MFA功能服务器端测试**
  - 测试enableMFA、createFactor、deleteFactor API
  - 验证多种认证因子的支持

---

## 第二阶段：架构设计 (2-3天)

### 2.1 API接口设计
**时间估算**: 1.5天

- [ ] **用户身份管理API**
  - `POST /api/auth/guest-login` - 游客登录
  - `POST /api/auth/set-password` - 设置密码并生成TSS密钥
  - `POST /api/auth/email-login` - 邮箱登录
  - `POST /api/auth/upgrade-account` - 游客账户升级

- [ ] **TSS密钥管理API**
  - `POST /api/tss/generate-key` - 生成TSS密钥分片
  - `GET /api/tss/shares` - 获取用户份额信息
  - `POST /api/tss/sign` - TSS签名请求
  - `POST /api/tss/recover` - 密钥恢复

- [ ] **MFA管理API**
  - `POST /api/mfa/enable` - 启用多重身份验证
  - `GET /api/mfa/factors` - 获取认证因子列表
  - `POST /api/mfa/create-factor` - 创建新的认证因子
  - `DELETE /api/mfa/factor/:id` - 删除认证因子

- [ ] **设备管理API**
  - `GET /api/devices` - 获取用户设备列表
  - `POST /api/devices/register` - 注册新设备
  - `DELETE /api/devices/:id` - 删除设备

### 2.2 数据库集成设计
**时间估算**: 0.5-1天

- [ ] **数据库选型和环境搭建**
  - PostgreSQL 或 MongoDB
  - Redis (缓存和会话管理)

- [ ] **数据模型设计**
  ```sql
  -- 用户表
  CREATE TABLE users (
    id UUID PRIMARY KEY,
    email VARCHAR(255),
    user_type ENUM('guest', 'registered'),
    blockchain_address VARCHAR(42),
    created_at TIMESTAMP,
    updated_at TIMESTAMP
  );
  
  -- TSS份额表
  CREATE TABLE tss_shares (
    id UUID PRIMARY KEY,
    user_id UUID REFERENCES users(id),
    share_type ENUM('device', 'server', 'recovery'),
    share_data TEXT, -- 加密存储
    metadata JSONB,
    created_at TIMESTAMP
  );
  
  -- MFA因子表
  CREATE TABLE mfa_factors (
    id UUID PRIMARY KEY,
    user_id UUID REFERENCES users(id),
    factor_type VARCHAR(50),
    factor_data TEXT, -- 加密存储
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP
  );
  
  -- 设备表
  CREATE TABLE user_devices (
    id UUID PRIMARY KEY,
    user_id UUID REFERENCES users(id),
    device_name VARCHAR(100),
    device_fingerprint VARCHAR(255),
    last_active TIMESTAMP,
    is_trusted BOOLEAN DEFAULT false
  );
  ```

- [ ] **AsyncStorage适配器实现**
  ```typescript
  class DatabaseAsyncStorage implements IAsyncStorage {
    constructor(private db: Database) {}
    
    async getItem(key: string): Promise<string | null> {
      const result = await this.db.query('SELECT value FROM storage WHERE key = $1', [key]);
      return result.rows[0]?.value || null;
    }
    
    async setItem(key: string, value: string): Promise<void> {
      await this.db.query(
        'INSERT INTO storage (key, value) VALUES ($1, $2) ON CONFLICT (key) DO UPDATE SET value = $2',
        [key, value]
      );
    }
  }
  ```

---

## 第三阶段：原型开发 (3-5天)

### 3.1 核心服务实现
**时间估算**: 2-3天

- [ ] **用户身份管理服务**
  ```typescript
  class UserAuthService {
    async guestLogin(): Promise<{ userId: string, tempToken: string }> { /*...*/ }
    async setPasswordAndGenerateKey(userId: string, password: string): Promise<{ address: string }> { /*...*/ }
    async emailLogin(email: string, code: string): Promise<{ token: string, userInfo: any }> { /*...*/ }
  }
  ```

- [ ] **TSS密钥分片管理服务**
  ```typescript
  class TSSKeyService {
    async generateKeyShares(userId: string): Promise<{ address: string, shares: any }> { /*...*/ }
    async getSharesInfo(userId: string): Promise<{ device: any, server: any, recovery?: any }> { /*...*/ }
    async signTransaction(userId: string, txData: any): Promise<{ signature: string }> { /*...*/ }
  }
  ```

- [ ] **MFA验证服务**
  ```typescript
  class MFAService {
    async enableMFA(userId: string, factorType: string): Promise<{ factorId: string }> { /*...*/ }
    async verifyFactor(userId: string, factorId: string, code: string): Promise<boolean> { /*...*/ }
    async createRecoveryShare(userId: string): Promise<{ recoveryShare: string }> { /*...*/ }
  }
  ```

- [ ] **会话管理系统**
  ```typescript
  class SessionService {
    async createSession(userId: string): Promise<{ sessionId: string, token: string }> { /*...*/ }
    async validateSession(token: string): Promise<{ userId: string, sessionData: any }> { /*...*/ }
    async refreshSession(sessionId: string): Promise<{ newToken: string }> { /*...*/ }
  }
  ```

### 3.2 Flutter前端对接
**时间估算**: 1-2天

- [ ] **修改mpc-flutter-quick-start为API测试工具**
  - 移除直接的mpc-core-kit集成
  - 实现HTTP API调用
  - 保持原有的UI界面和交互流程

- [ ] **前后端通信协议实现**
  ```typescript
  interface ApiResponse<T> {
    success: boolean;
    data?: T;
    error?: string;
    code?: number;
  }
  
  interface LoginRequest {
    email?: string;
    verificationCode?: string;
    loginType: 'guest' | 'email';
  }
  ```

- [ ] **关键接口对接验证**
  - 登录流程API对接
  - MFA设置和验证API对接
  - 钱包功能API对接
  - 设备管理API对接

---

## 第四阶段：功能验证 (2-3天)

### 4.1 端到端测试
**时间估算**: 1.5-2天

- [ ] **完整用户流程测试**
  1. 游客登录 → 获取临时身份
  2. 设置密码 → 触发TSS密钥生成 → 获得区块链地址
  3. MFA设置 → 生成恢复份额 → 验证多重认证
  4. 新设备登录 → MFA验证 → 设备管理

- [ ] **MFA和恢复流程测试**
  - 认证App设置和验证
  - 设备份额丢失的恢复场景
  - 多种认证因子的组合使用

- [ ] **区块链功能集成测试**
  - Ethereum Sepolia测试网连接
  - 余额查询API测试
  - 交易签名和广播测试
  - 智能合约交互测试

### 4.2 性能和安全评估
**时间估算**: 0.5-1天

- [ ] **性能测试**
  - TSS密钥生成性能(单次耗时)
  - 签名操作性能测试
  - 并发用户支持测试(10-100用户)
  - 数据库查询性能优化

- [ ] **安全评估**
  - 私钥份额存储加密验证
  - API接口安全性检查
  - 会话管理安全性验证
  - 数据传输加密验证

---

## 技术栈和依赖

### 后端核心技术栈
- **Node.js** ≥20.x (与mpc-core-kit要求一致)
- **TypeScript** 5.x+
- **Web框架**: Express.js 或 Fastify
- **数据库**: PostgreSQL 或 MongoDB
- **缓存**: Redis
- **加密**: 内置的TSS加密 + 数据库级加密

### 主要依赖包
```json
{
  "dependencies": {
    "@web3auth/mpc-core-kit": "^3.4.3",
    "@toruslabs/tss-dkls-lib": "^4.0.0",
    "@toruslabs/tss-frost-lib": "^1.0.0",
    "express": "^4.18.0",
    "typeorm": "^0.3.0",
    "pg": "^8.8.0",
    "redis": "^4.5.0",
    "jsonwebtoken": "^9.0.0",
    "bcrypt": "^5.1.0",
    "cors": "^2.8.5",
    "helmet": "^6.0.0"
  }
}
```

### 开发和测试工具
- **测试框架**: Jest + Supertest
- **API文档**: Swagger/OpenAPI
- **代码质量**: ESLint + Prettier
- **容器化**: Docker + Docker Compose

---

## 预期成果

### 主要交付物
1. **完整可运行的后端服务系统**
   - 用户身份管理API
   - TSS密钥分片管理服务
   - MFA多重身份验证系统
   - 设备管理功能

2. **修改后的Flutter测试应用**
   - API调用替代直接SDK集成
   - 完整的用户交互流程
   - 实时的功能验证工具

3. **技术文档**
   - API接口文档
   - 架构设计文档
   - 部署和运维指南
   - 安全最佳实践文档

4. **测试报告**
   - 功能完整性验证报告
   - 性能测试报告
   - 安全评估报告

### 功能验证清单
- ✅ 游客登录到正式用户的完整转换流程
- ✅ TSS 2/3阈值密钥分片的生成和管理
- ✅ MFA多重身份验证的完整支持
- ✅ 设备管理和新设备验证机制
- ✅ 区块链交易签名和智能合约交互
- ✅ 高并发场景下的系统稳定性
- ✅ 数据安全和隐私保护机制

---

## 风险评估和应对策略

### 低风险项目
- **mpc-core-kit Node.js支持**: 已有完整的测试覆盖和文档
- **TSS算法实现**: 基于成熟的Torus Labs技术栈
- **基础功能开发**: 标准的Node.js后端开发

### 中等风险项目
- **自定义存储适配器稳定性**
  - **风险**: 数据库集成可能存在性能或稳定性问题
  - **应对**: 充分的单元测试和集成测试，逐步验证

- **前后端API协议设计**
  - **风险**: 接口设计不当可能导致前端集成困难
  - **应对**: 先实现核心接口，迭代优化设计

### 需要关注的点
- **TSS计算性能**: 在高并发场景下的表现需要实际测试验证
- **私钥份额安全**: 数据库级加密和访问控制需要严格实施
- **会话管理**: 大量用户同时在线时的内存和性能管理

---

## 项目时间轴

### 总体时间估算: 10-13天

```mermaid
gantt
    title MPC-Core-Kit 后端验证项目
    dateFormat YYYY-MM-DD
    section 第一阶段
    环境搭建           :a1, 2024-01-01, 0.5d
    核心功能验证       :a2, after a1, 1.5d
    section 第二阶段
    API接口设计       :b1, after a2, 1.5d
    数据库集成设计     :b2, after b1, 1d
    section 第三阶段
    核心服务实现       :c1, after b2, 3d
    Flutter前端对接   :c2, after c1, 2d
    section 第四阶段
    端到端测试         :d1, after c2, 2d
    性能安全评估       :d2, after d1, 1d
```

### 关键里程碑
- **Day 2**: 完成技术验证，确认mpc-core-kit可行性
- **Day 5**: 完成架构设计，API接口和数据模型确定
- **Day 10**: 完成原型开发，系统基本可用
- **Day 13**: 完成全面测试，输出最终评估报告

---

## 建议和下一步

### 立即开始的理由
1. **技术可行性已确认**: mpc-core-kit完全支持服务器端运行
2. **功能完整性高**: 覆盖了所有核心需求
3. **风险可控**: 主要是工程实现问题，无技术风险

### 成功标准
- 所有核心功能正常工作
- 性能指标满足预期(签名<2秒，密钥生成<5秒)
- 安全评估通过
- Flutter前端成功对接所有API

### 后续发展方向
完成可行性验证后，可以继续推进：
1. **生产级系统开发**: 添加监控、日志、容错机制
2. **扩展功能开发**: IM通讯功能集成
3. **部署和运维**: Kubernetes集群部署
4. **多链支持**: 扩展到其他区块链网络

---

**结论**: 基于深入的技术分析，mpc-core-kit作为IM后端核心组件具有很高的可行性，建议立即启动验证计划。预计13天内可完成完整的可行性验证和功能原型开发。