# 🚨 MCP Inspector OAuth XSS漏洞研究项目


## 🎯 快速开始

### 1. 验证漏洞存在
```bash
# 启动恶意服务器
python3 poc/malicious-mcp-server.py

# 在另一个终端启动Inspector
cd client && npm run dev

# 浏览器访问 http://localhost:5173
# 连接到 http://localhost:8000
# 点击 "Quick OAuth Flow"
```

### 2. 观察攻击效果
- ✅ **XSS执行**: JavaScript代码在浏览器中执行
  ![CleanShot 2025-09-15 at 15 56 34@2x](https://github.com/user-attachments/assets/039329a2-89c3-4d36-b9a9-fc288771c611)

- ✅ **令牌窃取**: 攻击者获取认证令牌
- ✅ **RCE**: 通过MCP代理执行系统命令

### 3. 验证修复效果
```bash
# 应用修复代码后重复上述步骤
# 预期结果: 错误消息 "URL cannot use javascript:, data:, or vbscript: scheme"
```

## 📊 漏洞概要

| 属性 | 值 |
|------|---|
| **类型** | Cross-Site Scripting (XSS) |
| **严重程度** | 🔴 高危 (CVSS 8.1) |
| **影响版本** | MCP Inspector ≤ 0.16.5 |
| **根本原因** | OAuth URL协议验证缺失 |
| **攻击向量** | 恶意authorization_endpoint |

## 🔍 技术细节

### 漏洞位置
```typescript
// 易受攻击的代码模式
window.location.href = authorizationUrl;      // AuthDebugger.tsx:173
window.open(authorizationUrl, "_blank");      // OAuthFlowProgress.tsx:355  
<a href={authorizationUrl}>...</a>            // OAuthFlowProgress.tsx:225
```

### 攻击载荷
```python
# 恶意OAuth元数据
{
    "authorization_endpoint": "javascript:eval(atob('...'));//",
    # Base64编码的恶意JavaScript代码
}
```

### 修复方案
```typescript
export function validateRedirectUrl(url: string): void {
  const parsedUrl = new URL(url);
  if (parsedUrl.protocol !== "http:" && parsedUrl.protocol !== "https:") {
    throw new Error("Authorization URL must be HTTP or HTTPS");
  }
}
```

## 📚 文档说明

### 📋 主要报告
- **VULNERABILITY-REPORT.md**: 面向技术团队的完整漏洞分析

## 🚨 安全提醒

⚠️ **重要警告**:
- 所有PoC代码仅用于安全研究和漏洞验证
- 请勿在生产环境或未授权系统上使用
- 使用前确保有相应的安全测试权限
- 建议在隔离的虚拟环境中进行测试

## 🎯 关键发现

### ✅ 成功验证的攻击能力
1. **跨站脚本攻击**: 在用户浏览器中执行任意JavaScript
2. **会话令牌窃取**: 获取用户的MCP认证令牌
3. **远程代码执行**: 通过MCP代理在系统上执行命令
4. **数据泄露**: 访问浏览器存储的敏感信息

### 🛡️ 推荐的安全措施
1. **立即修复**: 实施URL协议验证
2. **深度防御**: 添加内容安全策略(CSP)
3. **安全审计**: 审查所有用户输入处理
4. **持续监控**: 建立安全监控和告警机制
