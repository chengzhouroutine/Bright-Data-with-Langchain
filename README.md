# Bright-Data-with-Langchain
本仓库核心为**基于Langchain框架结合亮数据（BrightData）爬取API搭建智能体（Agent）**，实现对GitHub仓库数据的自动化爬取、结构化处理与智能解析，让LLM能够借助工具能力高效获取并分析GitHub上的目标仓库信息，解决纯语言模型无法直接获取实时/指定GitHub数据的问题。

## 📌 仓库核心能力
- 整合Langchain的Agent、Tools、LLMs等核心组件，构建可自主决策的智能体
- 对接亮数据Web Scraper API，实现对GitHub仓库的稳定、合规爬取
- 智能区分用户问题类型：普通问题由LLM直接回答，GitHub仓库URL相关需求自动调用爬取工具
- 对爬取的GitHub数据进行结构化处理，最终由LLM生成简洁、精准的分析/总结结果

## 🛠 技术栈
- 核心框架：Langchain
- 爬取能力：BrightData Web Scraper API
- 大语言模型：OpenAI LLM（可适配其他兼容Langchain的LLM）
- 开发语言：Python

## 📋 核心流程
<img width="340" height="550" alt="image" src="https://github.com/user-attachments/assets/1703b1bd-830c-40e4-813c-b7a21c09a8e5" />



## 🔑 关键知识点
本仓库同时包含Langchain核心组件的基础使用示例，快速上手Langchain开发：
1. **LLMs**：语言模型基础调用，实现文本生成/总结/问答
2. **Chains**：组合组件形成有序执行流程，处理标准化任务
3. **Agents**：智能体自主选择工具，完成复杂决策型任务
4. **Memory**：保持对话上下文，实现多轮交互
5. **Tools**：自定义/调用第三方工具，扩展LLM能力
6. **Document Loaders**：加载外部文档，为LLM提供上下文支持

## 🚀 快速开始
### 环境准备
1. 安装依赖
2. 配置密钥
3. 配置 OpenAI API Key：your-api-key
4. 配置 BrightData API 相关信息，确保爬取工具可正常调用

## 核心使用
导入 Langchain 相关组件，初始化 LLM 与智能体
定义 github_repo_scraper 工具，对接 BrightData 爬取 API
启动智能体，输入问题（普通问题 / 含 GitHub 仓库 URL 的问题）
智能体自动决策并执行，输出最终结果

## 📁 仓库内容说明
包含 Langchain 各核心组件的基础示例代码，快速理解框架使用
包含 PDF 问答系统综合案例，掌握 Langchain 组件组合使用方法
包含 GitHub 数据爬取智能体核心实现逻辑，对接 BrightData API 完成实战开发

## 💡 扩展方向
适配更多大语言模型（如国内开源 LLM），替换 OpenAI LLM
丰富爬取工具能力，支持批量爬取多个 GitHub 仓库
增加数据存储功能，将爬取的 GitHub 数据持久化（如 MySQL/Redis）
扩展智能体能力，支持对 GitHub 数据的多维度分析（如仓库星数 / 贡献者 / 提交记录分析）
