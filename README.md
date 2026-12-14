<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:EEA5BD,45:C7A4D8,100:8FA8D8&height=205&section=header&text=songqi1207&fontSize=58&fontColor=ffffff&animation=fadeIn&desc=AI%20Application%20%7C%20Agent%20Engineering%20%7C%20Backend%20%26%20Testing&descSize=16&descAlignY=68" width="100%" />

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&pause=1200&color=CF91B1&center=true&vCenter=true&width=700&lines=Build+AI+applications+that+actually+work;Agent+%2F+RAG+%2F+Workflow+%2F+Python;From+engineering+to+testing%2C+make+systems+reliable)](https://github.com/songqi1207)

<a href="https://github.com/songqi1207?tab=repositories"><img src="https://img.shields.io/badge/All%20Repositories-48-BA8DB5?style=flat-square&logo=github&logoColor=white" /></a>
<a href="https://github.com/songqi1207?tab=stars"><img src="https://img.shields.io/badge/Interests-AI%20%26%20Engineering-9B91C8?style=flat-square" /></a>

</div>

## 👋 关于我

我关注 **AI应用工程、Agent系统、Python后端和软件质量保障**。有AI应用开发、RAG知识库、多智能体、RPA/OCR、接口测试和自动化测试相关实践，也持续做独立产品和工程实验。

- 🤖 **AI应用**：Agent、RAG、Tool Calling、Workflow、模型接入与效果评估
- 🐍 **后端工程**：Python、FastAPI、Java、Spring Boot、REST API
- 🔄 **自动化与数据处理**：Kafka、Playwright、RPA、OCR、异步任务、幂等与重试
- 🧪 **软件测试**：接口测试、自动化测试、回归测试、AI应用效果测试、安全与性能测试
- 🧱 **工程基础**：MySQL、PostgreSQL、MongoDB、Redis、Docker、Linux、Git

## 🧰 技术栈

**Languages & Backend**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)

**AI & Retrieval**

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=chainlink&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-526A6E?style=flat-square)
![RAG](https://img.shields.io/badge/RAG-9B83B8?style=flat-square)
![Agent](https://img.shields.io/badge/Agent-C58DB5?style=flat-square)
![BM25](https://img.shields.io/badge/BM25-8FA8D8?style=flat-square)

**Data, Messaging & DevOps**

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

**Testing & Quality**

![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)

---

# 🗂️ 项目经历与作品

这里把项目分成 **企业/实习项目、个人产品、工程实验和课程练习**。企业项目涉及内部代码的只展示技术方案与本人负责的工作，不公开业务数据和源码；公开仓库均提供真实仓库入口。

## 01 · 企业与实习项目

### 🤖 AutoAgent 智能体开发平台
<sub>企业项目 · 源码未公开</sub>

参与智能体创建、配置、发布和调用链路开发，围绕模型、工具和知识库构建可运行的Agent应用。

- 实现工具调用链路：意图理解 → 任务规划 → 工具执行 → 结果整合。
- 参与RAG知识库处理：文档清洗、去重、切块、结构化、Query改写和上下文拼接。
- 参与BM25 + 向量混合召回及BGE Reranker重排优化。
- 参与Workflow保存、运行和执行记录查看，并使用pytest、Postman进行接口联调。

**技术：** Python · FastAPI · LLM API · RAG · LangChain · BM25 · BGE Reranker · Pytest

### 🔄 个贷多智能体立案与RPA自动化平台
<sub>企业项目 · 源码未公开</sub>

围绕个贷案件资料处理和立案流程，串联消息任务、文档识别、RPA执行和人工确认。

- 使用Kafka承接异步任务，结合OCR完成资料识别与字段提取。
- 使用Playwright实现多账号RPA操作，处理案件页面、材料上传和任务执行。
- 使用MongoDB记录批次、案件和执行日志，结合MinIO存储文件。
- 通过Neo4j、OpenMetadata处理关系与元数据管理。
- 通过案件ID + 子任务ID实现幂等，配合指数退避、错误分类、熔断、死信队列和执行监控提升任务可靠性。

**技术：** Python · Kafka · Playwright · OCR · MongoDB · MinIO · Neo4j · OpenMetadata

### 📄 合同智能审查系统
<sub>个人/项目实践 · 源码未公开</sub>

面向合同文档审查，结合知识库检索和多模态模型辅助识别风险，保留人工复核与修订确认流程。

- 基于Dify和RAG组织合同审查流程。
- 使用Qwen2.5-VL处理文档视觉内容。
- 使用Celery、Redis承接异步审查任务，PostgreSQL存储业务数据。
- 通过OnlyOffice集成文档查看与修订，审查页面采用原文定位、预期修订和人工确认的三栏布局。

**技术：** Dify · RAG · Qwen2.5-VL · Celery · Redis · PostgreSQL · OnlyOffice

### 🏦 银行贷款文件OCR与字段提取系统
<sub><a href="https://github.com/songqi1207/OCR-main">OCR-main</a> · 私有仓库</sub>

基于Kafka的异步文档处理服务，支持Zip批量任务、OCR识别、文档分类和指定字段提取。

- 支持PDF、图片、Word等文件处理。
- 通过Kafka生产者/消费者拆分异步处理任务。
- 使用MongoDB管理任务和结果，MinIO存储文档。
- 提供任务状态、结果、重试、丢弃和日志查询接口。
- 仓库包含Docker部署、测试代码和CI/CD配置。

**技术：** FastAPI · Kafka · MongoDB · MinIO · OCR · Docker · Kubernetes · Pytest

### ⚖️ SupaAI 超级法助 / 法律案件工作台
<sub><a href="https://github.com/songqi1207/legal-mvp-trae">legal-mvp-trae</a> · 私有仓库</sub>

面向批量法律案件处理，覆盖项目配置、自动组卷、RPA网上立案、法院反馈跟踪和案件生命周期管理。

- 通过项目、任务、案件和材料组织批量案件。
- 支持文书变量映射、文件名标准化、材料校验和组卷输出。
- 提供立案准备、单案/批量提交、RPA执行轨迹和失败补偿。
- 通过案件事件、反馈和统计快照跟踪案件后续状态。

### 🔎 SCI期刊官网采集与语义检索
<sub><a href="https://github.com/songqi1207/sci">sci</a> · 私有仓库</sub>

针对指定期刊最近一期目录，完成官网文章采集、字段证据校验和语义检索。

- 采集题名、关键词、摘要及对应官网来源。
- 通过完整性审计避免缺失字段或非官网数据进入检索库。
- 采用多语言Embedding、BM25辅助召回和CrossEncoder精排。
- 结合背景分布、分数断层和反馈校准确定检索边界。

**技术：** Python · Playwright · SQLite · BM25 · Embedding · CrossEncoder

## 02 · AI应用与个人产品

### 🧠 AgentForge Local
<sub><a href="https://github.com/songqi1207/agentforge-app">agentforge-app</a> · 私有仓库</sub>

本地运行的Agent与LLM工程教学平台，包含Agent应用工程和MiniMind模型训练两条学习路线。

- 18个Agent工程模块、170余节LLM训练课程。
- 支持课程练习、测验、学习档案和进度管理。
- 使用LangGraph.js作为默认图运行时，支持模型、工具、路由、审批和结构化执行轨迹。
- 使用SQLite持久化学习数据，RAG支持FTS5 BM25及可选向量召回。
- 使用Pyodide Web Worker运行浏览器端Python练习。

**技术：** Node.js · JavaScript · LangGraph.js · SQLite · Pyodide · RAG

### 🎵 AI Music Platform
<sub><a href="https://github.com/songqi1207/music">music</a> · 私有仓库</sub>

毕业设计项目：基于AI推荐的音乐平台，包含用户、艺人、歌曲、歌单、MV和推荐模块。

- 前后端分离：FastAPI + React。
- 支持用户与艺人角色、艺人申请审核、歌曲上传和媒体管理。
- 推荐模块拆分特征处理、候选召回、重排序和用户反馈。
- 使用Cloudflare R2管理音频资源，并通过数据库维护用户交互和内容信息。

**技术：** Python · FastAPI · React · MySQL · Recommendation · Cloudflare R2

### 🤖 <a href="https://github.com/songqi1207/agent-platform">Mini Agent Platform</a>

轻量级Mini Dify风格智能体平台，提供Agent从配置到运行的基础闭环。

- Agent创建、编辑、发布和多轮对话。
- Tool Calling与知识库RAG问答。
- 运行日志、执行轨迹和基础评估流程。
- 前后端分离，包含API文档和开发说明。

**技术：** FastAPI · MySQL · React · Vite · Ant Design

### 🎬 <a href="https://github.com/songqi1207/douyinmain">AIVideoCreator Workflow Center</a>

AI视频创作工作流中心，提供工作流配置、任务调度和本地剪映导出辅助能力。

- FastAPI服务与React前端。
- 工作流目录、任务队列、草稿Key生成和辅助文件下载。
- 包含爬虫、桌面桥接、本地渲染Worker和Docker部署相关模块。

**技术：** Python · FastAPI · React · Docker · Workflow · Playwright/自动化组件

### 💎 <a href="https://github.com/songqi1207/crystal">Astraya · 星脉水晶电商</a>

水晶电商与咨询服务平台，采用Monorepo组织Web应用、数据库和共享模块。

- 商品浏览、下单、咨询和个人订单管理。
- 使用NFC标识与HMAC签名生成数字证书，支持扫码验真。
- 预留后续链上凭证扩展接口。

**技术：** Next.js · TypeScript · Prisma · SQLite · pnpm · Solidity/Hardhat预留模块

### 🎁 <a href="https://github.com/songqi1207/box-wrapping">Box Wrapping · 照片包装纸工具</a>

把人物或宠物照片排版到主题包装纸中，生成可打印的包装图。

- 支持多种包装主题、祝福语和排版页面。
- 图片在浏览器本地处理。
- 提供适合A4打印的高清图输出。

**技术：** HTML · CSS · JavaScript · Browser Image Processing

## 03 · 后端工程、测试工具与技术实验

### 📷 <a href="https://github.com/songqi1207/sunset-album">Sunset Album · 相册管理系统</a>

Java多模块相册项目，采用Maven聚合工程，拆分POJO、公共模块和Web模块。

**技术：** Java 17 · Spring Boot 2.7 · MyBatis · MySQL · Aliyun OSS · JWT

### 📊 <a href="https://github.com/songqi1207/goleta">Logreport · 访问日志分析工具</a>

仅使用Python标准库实现的命令行日志分析工具。

- 按客户端IP、HTTP状态码和小时维度聚合。
- 统计请求量、平均耗时和错误率。
- 支持table、CSV、JSON输出、时间范围过滤和异常行处理。
- 使用unittest验证解析和统计逻辑。

**技术：** Python · argparse · unittest · CSV · JSON

### 🧩 <a href="https://github.com/songqi1207/self-attention">Self-Attention 实战与可视化</a>

从原理到实验实现Self-Attention，包含单头、多头、Mask和复杂度分析。

- 手写单头与多头Self-Attention。
- 生成Attention热力图。
- 对比Causal Mask和Padding Mask。
- 通过序列长度实验观察Attention的O(n²)复杂度。

**技术：** Python · NumPy · Attention · Visualization

### 💬 <a href="https://github.com/songqi1207/chatbot-api">Chatbot API</a>

大模型智能问答API接入与后端接口实践。

### ☕ <a href="https://github.com/songqi1207/ddd-x">DDD工程脚手架</a>

领域驱动设计、分层结构与后端工程组织实践。

### 🎰 <a href="https://github.com/songqi1207/Lottery-sq">Lottery-sq</a>

Java抽奖系统练习项目。

### 📚 <a href="https://songqi1207.github.io/java-baguwen/">Java八股文面试速查</a>

整理Java集合、并发、JVM、Spring、MySQL、Redis等知识点，支持在线浏览。

## 04 · 其他公开作品与课程练习

- **<a href="https://github.com/songqi1207/jaehyun-birthday">Jaehyun Birthday</a>**：韩文生日祝福互动网页，支持响应式布局、照片展示和互动祝福。
- **<a href="https://github.com/songqi1207/dify-docs-mintlify">Dify Docs Mintlify</a>**：基于Mintlify的Dify文档站工程实践。
- **Java / Web练习仓库**：<a href="https://github.com/songqi1207/infect">infect</a> · <a href="https://github.com/songqi1207/system-java">system-java</a> · <a href="https://github.com/songqi1207/teacher-java">teacher-java</a> · <a href="https://github.com/songqi1207/java-demo">java-demo</a> · <a href="https://github.com/songqi1207/java-test">java-test</a>
- **JSP课程练习**：<a href="https://github.com/songqi1207/jsp-project1">jsp-project1</a> · <a href="https://github.com/songqi1207/jsp-project2">jsp-project2</a> · <a href="https://github.com/songqi1207/jsp-project3">jsp-project3</a> · <a href="https://github.com/songqi1207/jsp-project4">jsp-project4</a> · <a href="https://github.com/songqi1207/jsp-project5">jsp-project5</a>
- **其他工作流与部署实验**：<a href="https://github.com/songqi1207/dy-tt">dy-tt</a>（私有仓库）。

> 说明：公开仓库可直接查看源码；私有仓库仅展示项目方向与技术实践，不代表招聘方可以访问源码。空仓库、临时测试仓库和重复实验仓库不作为独立作品展示。完整仓库列表见 <a href="https://github.com/songqi1207?tab=repositories">Repositories</a>。

---

## 📊 GitHub Statistics

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=songqi1207&show_icons=true&hide_border=true&theme=default&title_color=C58DB5&icon_color=9B91C8&text_color=596273" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=songqi1207&layout=compact&hide_border=true&theme=default&title_color=C58DB5&text_color=596273" />

<img height="165" src="https://streak-stats.demolab.com?user=songqi1207&hide_border=true&background=FFFFFF&ring=C58DB5&fire=E9A5BD&currStreakLabel=9B91C8" />

</div>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:EEA5BD,45:C7A4D8,100:8FA8D8&height=110&section=footer" width="100%" />

**Thanks for visiting!** ✨

</div>
