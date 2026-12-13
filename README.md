# Hi there 👋

计算机专业研究生（2028 届）｜AI4SE：检索增强评测 · 遗留系统工程化

主攻函数调用路径分析、不可行路径检测、路径覆盖测试，并搭建流数据系统与代码 RAG 工具链支撑实验验证。

三个可复现公开项目：[docs-rag](https://github.com/William-Practice/docs-rag) · [taxi-realtime-warehouse](https://github.com/William-Practice/taxi-realtime-warehouse) · [StudentManagementSystem](https://github.com/William-Practice/StudentManagementSystem)


**当前（2026-12）**：第二篇论文理论初稿写作中（ISOOA 路径覆盖测试数据生成）；docs-rag 检索评测已收口；PathKG 投稿在审。

📮 联系：[GitHub](https://github.com/William-Practice) ｜ 通过 Issue 或 PR


## 🔬 研究

| 项目 | 状态 | 简介 |
|---|---|---|
| **PathKG** | 论文在审 | 函数调用路径生成与可行性分析（方法细节待录用后公开） |

> 代码在审稿期内暂不公开，录用后补链接。

## 📦 工程原型

| 项目 | 简介 |
|---|---|
| [docs-rag](https://github.com/William-Practice/docs-rag) | 技术文档检索 RAG：向量 / BM25 / hybrid 召回 + rerank 精排；60 题评测集，对照不同召回策略与候选池参数做消融，记录跨语言检索负收益等可复现结论 |
| [taxi-realtime-warehouse](https://github.com/William-Practice/taxi-realtime-warehouse) | 出租车 GPS 实时数仓：Flink CDC → Paimon（ODS/DWD/DIM）→ 1 分钟事件时间窗口 → MySQL ADS → WebSocket 大屏；`docker compose up -d` 可复现，指标附实测脚本与原始 JSON |
| [StudentManagementSystem](https://github.com/William-Practice/StudentManagementSystem) | 修复并工程化一个无法启动的遗留 Spring Boot 系统：schema 约束改造、365 条演示数据、21 项端到端自检、3 条单元测试 |

## 🛠 技术栈

- 程序分析：Python · C · Z3 · 图算法 · 覆盖率采集
- 湖仓流处理：Flink CDC · Apache Paimon · Kafka · Redis
- LLM 应用：FastAPI

🎯 求职方向：2027 暑期实习｜程序分析、软件工程、数据平台
