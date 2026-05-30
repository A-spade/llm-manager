# LLM API 管理器

一个纯原生前端应用，用于管理和测试多个 LLM API 提供商。

## ✨ 特性

- 🔌 **多提供商管理** - 支持 OpenAI、Anthropic、Google AI、DeepSeek、Mistral 等多个提供商
- 💬 **对话测试** - 实时流式响应，支持多轮对话
- 📊 **仪表盘** - 直观的统计信息展示
- 💰 **成本追踪** - 自动计算 Token 使用量和 API 成本
- 🔗 **连接测试** - 一键测试 API 连接状态
- 📋 **模型管理** - 自动获取模型列表或手动添加
- 📜 **请求历史** - 完整的请求历史记录
- 💾 **数据本地存储** - 所有数据保存在浏览器本地
- 📥📤 **导入导出** - 支持配置数据的导入导出

## 🚀 快速开始

1. 直接用浏览器打开 `index.html` 文件即可使用
2. 或者使用本地服务器启动：
   ```bash
   # 使用 Python
   python -m http.server 8000
   
   # 使用 Node.js
   npx http-server
   ```
3. 访问 `http://localhost:8000`

## 📦 支持的 API

### OpenAI 兼容 API
- OpenAI
- DeepSeek
- Google AI (OpenAI 兼容端点)
- Mistral AI
- Azure OpenAI
- Ollama (本地)
- SiliconFlow
- 其他兼容 OpenAI API 的服务

### Anthropic API
- Claude Sonnet 4/3.5
- Claude Haiku 3.5
- 其他 Claude 模型

## 💰 定价配置

内置了常见模型的定价配置（美元/1000 tokens）：

- **OpenAI**: gpt-4o, gpt-4o-mini, gpt-4-turbo, gpt-3.5-turbo
- **Anthropic**: Claude Sonnet, Haiku 系列
- **DeepSeek**: chat, reasoner
- **Google**: Gemini 2.0/1.5 系列
- **Mistral**: large, medium, small
- **本地模型**: 免费

## 🔧 技术栈

- 纯 HTML/CSS/JavaScript
- 无需后端服务
- 浏览器本地存储 (localStorage)
- 流式响应 (SSE)

## 📝 使用说明

### 添加提供商

1. 点击侧边栏的"➕ 添加提供商"按钮
2. 选择预设或手动填写配置：
   - 提供商名称
   - API Base URL
   - API Key（可选）
   - API 类型（OpenAI 兼容或 Anthropic）
   - 模型列表
3. 保存配置

### 测试对话

1. 进入"对话测试"页面
2. 选择提供商和模型
3. 输入消息并发送
4. 查看流式响应结果

### 查看统计

在"仪表盘"页面可以查看：
- 提供商连接状态
- 请求总数和成功率
- Token 使用量统计
- API 成本统计

## 🌐 部署

### 静态文件托管
- GitHub Pages
- Vercel
- Netlify
- 任何静态文件托管服务

### 本地部署
直接将 `index.html` 部署到任何 Web 服务器即可。

## 📄 许可证

MIT License

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## ⚠️ 安全提示

- API Key 保存在浏览器本地存储中
- 请勿在公共设备上使用
- 建议使用有权限限制的 API Key