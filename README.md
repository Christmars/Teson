# Teson 🧪

> 全面测试工程师技能包 — 覆盖前端、后端、AI大模型、性能、安全等多维度测试

**Teson** = **Te**st + Per**son**，寓意"测试人"——一个全方位的测试工程师助手。

## ✨ 特性

- **全流程覆盖**：需求理解 → 测试计划 → 用例设计 → 测试执行 → 缺陷管理 → 测试报告 → 发布上线
- **多领域支持**：前端测试、后端测试、AI大模型测试、性能测试、安全测试、移动端测试
- **30+ 测试工具**：Jest / Playwright / Cypress / Selenium / JMeter / Gatling / Locust / k6 / OWASP ZAP / RAGAS / DeepEval / PromptFoo …
- **实战代码示例**：每个测试类型均包含 Python / Java / JavaScript 可运行示例
- **开箱即用模板**：测试计划模板、测试报告模板、缺陷管理流程

## 📂 目录结构

```
Teson/
├── SKILL.md                              # 主技能文件（入口）
├── README.md                             # 本文件
├── references/
│   ├── test_plan_template.md             # 测试计划模板
│   ├── test_report_template.md           # 测试报告模板
│   ├── frontend_testing.md               # 前端测试详细指南
│   ├── backend_testing.md                # 后端测试详细指南
│   ├── ai_testing.md                     # AI大模型测试详细指南
│   └── performance_testing.md            # 性能测试详细指南
└── scripts/                              # 可扩展脚本目录
```

## 🚀 快速开始

### 安装

将本仓库克隆到 OpenClaw 的 skills 目录：

```bash
# 克隆仓库
git clone https://github.com/<your-username>/Teson.git ~/.qclaw/skills/Teson

# 或复制到 managed skills 目录
git clone https://github.com/<your-username>/Teson.git ~/.qclaw/skills/test-engineer
```

### 使用

安装后，在 OpenClaw 对话中提到以下关键词即可自动触发 Teson：

| 触发词 | 示例 |
|--------|------|
| 测试 / QA / 质量保障 | "帮我做一下质量保障方案" |
| 测试用例 / Bug | "为登录功能设计测试用例" |
| 性能测试 / 接口测试 | "测试这个接口的性能" |
| 自动化测试 | "搭建UI自动化测试框架" |
| AI测试 / 大模型测试 | "评估这个RAG系统的质量" |

### 示例对话

```
👤 "帮我为登录功能设计测试用例"

🤖 Teson 会引导你完成：
  1. 分析登录业务流程
  2. 应用等价类划分与边界值分析
  3. 设计正常场景与异常场景
  4. 生成完整测试用例（前置条件/步骤/预期结果）
```

```
👤 "评估这个客服机器人的回答质量"

🤖 Teson 会指导你：
  1. 准备测试数据集（常见问题/边界问题/恶意问题）
  2. 设计评估维度（准确性/完整性/相关性/安全性）
  3. 使用 RAGAS/DeepEval 执行评估
  4. 分析评估结果，识别改进方向
```

## 📖 核心内容

### 1. 需求理解与测试计划
- 需求分析方法论
- 测试计划制定（模板可直接使用）
- 需求可追溯性矩阵

### 2. 测试用例设计
- **黑盒方法**：等价类划分、边界值分析、决策表、状态转换、场景法
- **白盒方法**：语句覆盖、分支覆盖、条件覆盖、路径覆盖
- **专项设计**：前端UI用例、后端API用例、AI大模型评估用例

### 3. 前端测试
- 单元测试（Jest / Vitest）
- 组件测试（React Testing Library / Vue Test Utils）
- E2E测试（Playwright / Cypress）
- 视觉回归测试（Percy / BackstopJS）
- 可访问性测试（axe-core / Pa11y）

### 4. 后端测试
- 单元测试（JUnit 5 / pytest）
- 集成测试（TestContainers / WireMock）
- API测试（REST Assured / Postman）
- 数据库测试
- 契约测试（Pact）

### 5. AI大模型测试
- 模型能力评估（准确性 / 鲁棒性 / 安全性）
- RAG系统评估（RAGAS：忠实度 / 答案相关性 / 上下文相关性）
- Agent测试（任务完成度 / 工具调用 / 规划能力）
- 提示词测试（PromptFoo：A/B对比 / 回归测试）
- 安全测试（提示注入 / 越狱 / 数据泄露 / 偏见）

### 6. 性能测试
- 负载测试 / 压力测试 / 稳定性测试 / 峰值测试
- 关键指标：响应时间 / 吞吐量 / 错误率 / 资源利用率
- 工具：JMeter / Gatling / Locust / k6 / WRK
- 性能调优方法论

### 7. 安全测试
- OWASP Top 10 漏洞检测
- SAST / DAST / SCA
- 渗透测试流程

### 8. 持续集成与 DevOps
- 测试左移策略
- CI/CD 流水线集成
- 容器化测试环境

### 9. 质量保障与度量
- 测试覆盖率（代码/需求/风险）
- 缺陷指标（密度/移除率/泄露率）
- 自动化 ROI 计算

### 10. 职业发展
- 测试工程师成长路径（初级 → 中级 → 高级 → 架构师）
- 技术栈学习路线

## 🛠️ 工具速查表

| 领域 | 推荐工具 | 备选工具 |
|------|----------|----------|
| 前端单元测试 | Jest | Vitest, Mocha |
| 前端E2E测试 | Playwright | Cypress, Selenium |
| 后端单元测试 | pytest (Python) | JUnit 5 (Java), Jest (Node.js) |
| API测试 | REST Assured | Postman, Apifox |
| 性能测试 | k6 | JMeter, Gatling, Locust |
| 安全测试 | OWASP ZAP | Burp Suite, Nmap |
| RAG评估 | RAGAS | LangSmith, Arize Phoenix |
| LLM应用测试 | DeepEval | PromptFoo |
| LLM安全扫描 | Garak | PromptInject |
| 测试管理 | Jira | TestRail, ZenTao |

## 🤝 贡献

欢迎贡献！你可以：

1. **Fork** 本仓库
2. 创建特性分支（`git checkout -b feature/amazing-feature`）
3. 提交更改（`git commit -m 'Add amazing feature'`）
4. 推送分支（`git push origin feature/amazing-feature`）
5. 发起 **Pull Request**

### 贡献方向

- 📝 补充更多测试场景示例
- 🔧 添加实用测试脚本（scripts/）
- 📊 添加测试模板（assets/templates/）
- 🌐 多语言支持（英文文档）
- 🤖 新增 AI 测试框架集成

## 📄 许可证

MIT License

## 🙏 致谢

Teson 的内容参考了以下权威资源：

- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
- [Martin Fowler - Testing](https://martinfowler.com/testing/)
- [RAGAS Documentation](https://docs.ragas.io/)
- [Playwright Documentation](https://playwright.dev/)
- [k6 Documentation](https://k6.io/docs/)

---

**Teson** — 你的全方位测试工程师助手 🧪
