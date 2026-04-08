# HeartSync Agent

多模态情感咨询 Multi-Agent 系统

## 项目愿景

打造基于真实人类情感博主经验的 AI 情感咨询矩阵。通过多智能体协作，为用户提供带有强烈个人色彩、多维视角的诊断与实操建议。

## 技术栈

- **大模型**: Gemini 1.5
- **工作流**: LangGraph (Agentic RAG)
- **向量数据库**: Chroma
- **自动化**: Shell + Python

## 系统架构

5 个 Agent 组成：

1. **Router** - 接待用户、Query Translation
2. **博主A (毒舌清醒派)** - 高位心态、犀利建议
3. **博主B (策略挽回派)** - 策略操作步骤
4. **博主C (心理学解析派)** - 底层归因分析
5. **Synthesizer** - 汇总输出最终报告

## 快速开始

```bash
# 克隆项目
git clone <repo_url>
cd HeartSync-Agent

# 安装依赖
pip install -r requirements.txt
```

## 目录结构

```
HeartSync-Agent/
├── data/            # 数据目录
├── pipeline/         # 数据处理管线
├── agents/          # Agent 业务代码
├── knowledge_base/  # 向量数据库
├── tests/           # 测试
├── scripts/         # Shell 脚本
└── docs/            # 文档
```

## Roadmap

- [x] Phase 0: 项目初始化
- [ ] Phase 1: 数据流水线搭建
- [ ] Phase 2: RAG 基础架构
- [ ] Phase 3: Multi-Agent 开发
- [ ] Phase 4: UI/Deploy

## License

MIT
