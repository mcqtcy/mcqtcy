<div align="center">
  <img src="https://mcqtcy.github.io/mcqtcy/assets/banner.svg" width="100%" alt="姜鸿鑫 · Java 后端 · AI 应用 · 测试开发">
</div>

<div align="center">

[![Email](https://img.shields.io/badge/Email-asdmdlbjn21%40163.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:asdmdlbjn21@163.com)
[![Phone](https://img.shields.io/badge/Phone-19845290798-25D366?style=for-the-badge&logo=phone&logoColor=white)](tel:19845290798)
[![GitHub](https://img.shields.io/badge/GitHub-mcqtcy-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/mcqtcy)

</div>

---

## 关于我

2028 届计算机科学与技术本科在读，坐标黑龙江大庆，可到外地坐班。方向是 **AI 应用落地与解决方案（RAG / Agent / 评测 / 自动化工具）**、**Java 后端开发** 与 **测试开发**。做项目习惯先把流程跑通，再把每个环节的边界、取舍和数字写清楚：测试能复现、指标能核对、结论不夸大。

| 学校 | 专业 | 坐标 | 求职方向 | 到岗 |
|:---:|:---:|:---:|:---:|:---:|
| 黑龙江八一农垦大学 | 计算机科学与技术（2028 届） | 黑龙江 · 大庆 | AI 应用与解决方案 / Java 后端 / 测试开发 | 可到外地坐班，连续 4 个月，每周 5–6 天 |

教育背景：2024.09 – 2028.06 ｜ 中国大学生计算机设计大赛国家级二等奖、省级二等奖 ｜ 参与省级大学生创新创业训练计划项目立项 ｜ 担任学习委员

## 亮点速览

| 项目交付 | 检索与评测 | 数据质检 | 测试与 CI |
|:---:|:---:|:---:|:---:|
| **4** 个完整项目<br>51 个业务 Java 类 · 9 张表 | **Ans@3 100%**<br>RAG 检索 · MRR 0.858 | **0.84s / 104 张**<br>质检 CLI · 误报 23.1%→7.7% | **4 仓库 CI 全绿**<br>24 JUnit · 42 pytest · 32 用例 |

## 技术栈

| | |
|:---|:---|
| **后端与数据库** | ![Java](https://img.shields.io/badge/Java-17%2F21-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![MyBatis](https://img.shields.io/badge/MyBatis-3.0-000000?style=flat-square) ![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Shiro](https://img.shields.io/badge/Shiro-2.0-FF6D00?style=flat-square) ![Thymeleaf](https://img.shields.io/badge/Thymeleaf-3.1-005F0F?style=flat-square&logo=thymeleaf&logoColor=white) ![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white) |
| **Python 与 AI 应用** | ![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![ONNX Runtime](https://img.shields.io/badge/ONNX%20Runtime-005CED?style=flat-square&logo=onnx&logoColor=white) ![YOLOv8](https://img.shields.io/badge/YOLOv8-ultralytics-111F68?style=flat-square) ![RAG](https://img.shields.io/badge/RAG-TF--IDF%20%2F%20BM25-4B8BBE?style=flat-square) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) |
| **测试与工程化** | ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![JUnit 5](https://img.shields.io/badge/JUnit%205-25A162?style=flat-square&logo=junit5&logoColor=white) ![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white) |
| **AI 工具** | WorkBuddy · TRAE · opencode · ZCode · MiniMax Code（日常改项目）· Claude Code / Codex（配过智谱 GLM 与 OpenRouter 免费端点） |

---

## 精选项目

<a href="https://github.com/mcqtcy/CourseHub">
  <img src="https://mcqtcy.github.io/mcqtcy/assets/coursehub.svg" width="100%" alt="CourseHub · 教务选课管理系统">
</a>

[![CI](https://github.com/mcqtcy/CourseHub/actions/workflows/ci.yml/badge.svg)](https://github.com/mcqtcy/CourseHub/actions/workflows/ci.yml) [**CourseHub · 教务选课管理系统**](https://github.com/mcqtcy/CourseHub) — Spring Boot 3 + MyBatis + MySQL + Shiro 的服务端渲染管理系统，覆盖课程、教师、学生、成绩、选课五块业务。

- **三层权限与数据隔离**：菜单 URL 前缀 / 角色 / `t_user.ref_id` 数据级三层控制；学生自助选课退课，sid 从会话解析，不信任前端参数。
- **业务与工程**：加权 GPA 与年级排名、选课冲突 409、登录失败锁定、AOP + Filter 双通道日志、POI 导入导出、ECharts、协同过滤推荐；账号体系支持学号 / 教工号登录、独立盐、自助改密与启动幂等迁移。
- **质量与实验**：24 条 JUnit 5 单测 + GitHub Actions CI；手写 RESP 缓存实验（回源 139ms → 命中 1ms）与 5 组 JDK 并发对照实验。

`Java` `Spring Boot 3` `MyBatis` `MySQL` `Shiro` `Thymeleaf` `ECharts`

<br>

<a href="https://github.com/mcqtcy/BananaVision_Lab">
  <img src="https://mcqtcy.github.io/mcqtcy/assets/bananavision.svg" width="100%" alt="BananaVision_Lab · 数据标注质检与模型部署">
</a>

[![CI](https://github.com/mcqtcy/BananaVision_Lab/actions/workflows/ci.yml/badge.svg)](https://github.com/mcqtcy/BananaVision_Lab/actions/workflows/ci.yml) [**BananaVision_Lab · 数据标注质检与模型部署**](https://github.com/mcqtcy/BananaVision_Lab) — 以 104 张香蕉图像（四类各 26 张）为样本，打通「半自动标注 → 质检 → 训练评估 → 接口部署 → 数据分析」的完整流程。

- **标注与质检**：半自动标注工具（YOLOv8 预标注 + 人工复核）、6 条纯标准库质检规则；阈值 0.80 → 0.92，误报 23.1% → 7.7%；缺陷注入盲区评估（96 张干净图 × 9 类缺陷注入：5 类硬错误 100% 检出，4 类位置/类别语义错 0% 检出）；大模型按接口契约生成 12 条测试用例，脚本自动验收并抓出 3 条预期状态码与人工用例冲突；104 张图 md5 全唯一、跨子集重复 0 张。
- **训练与部署**：YOLOv8n 训练与评估、ONNX 导出与一致性校验（IoU > 0.95）；FastAPI + ONNX Runtime 推理服务 + 同接口契约的 JDK 21 版本，6 个错误码实测。
- **数据与测试**：合规爬虫、SQLite 三层数仓、pandas 复算与 SQL 8 项统计结果全等、端到端流水线 49 个数字逐个回查；20 条用例、6 条缺陷单修 5 留 1、42 条 pytest + CI。

`Python` `YOLOv8` `PyTorch` `ONNX Runtime` `FastAPI` `SQLite` `Java` `pytest`

<br>

<a href="https://github.com/mcqtcy/ProjectQA_RAG">
  <img src="https://mcqtcy.github.io/mcqtcy/assets/projectqa-rag.svg" width="100%" alt="ProjectQA_RAG · 零依赖文档检索问答">
</a>

[![CI](https://github.com/mcqtcy/ProjectQA_RAG/actions/workflows/ci.yml/badge.svg)](https://github.com/mcqtcy/ProjectQA_RAG/actions/workflows/ci.yml) [**ProjectQA_RAG · 零依赖文档检索问答**](https://github.com/mcqtcy/ProjectQA_RAG) — 把三个项目的 13 份 Markdown 文档（128 条切片）做成可检索的知识库，回答始终带出处（文件 > 小节）。

- **检索层手写**：纯 Python 标准库实现中文 bigram 分词、按标题结构化切片（表格整块不切）、倒排索引，以及 TF-IDF / BM25 双路召回与归一化融合，不依赖 LangChain 或向量库。
- **实测结果**：六种检索策略对照，结构重排后 20 条检索评测 Ans@3 100%、MRR 0.858；仅向量检索 Doc@1 反降到 70%，因此默认保留词法检索，对照数据留在仓库。
- **评测与工程化**：26 条答案级评测要点覆盖 92.5%、加权 Kappa 0.790；数字出处核验、Mini Agent 工具调用 24/24、7 条异常检查单测；六步离线复跑、`/health` 与 `/metrics`、`ops/` 运维脚本。
- **流式接口**：`POST /ask/stream`（SSE）逐段推送检索问答答案，无 key 或上游失败自动降级为原文片段；智谱 GLM 实测首段 1.29 秒到达，7 条离线单测覆盖协议/降级/参数校验。

`Python` `RAG` `BM25` `TF-IDF` `SSE` `FastAPI` `Agent` `评测`

<br>

<a href="https://github.com/mcqtcy/BloodBullet_Game">
  <img src="https://mcqtcy.github.io/mcqtcy/assets/bloodbullet.svg" width="100%" alt="BloodBullet_Game · 血弹 Roguelike 射击">
</a>

[![CI](https://github.com/mcqtcy/BloodBullet_Game/actions/workflows/ci.yml/badge.svg)](https://github.com/mcqtcy/BloodBullet_Game/actions/workflows/ci.yml) [**BloodBullet_Game · 血弹 Roguelike 射击**](https://github.com/mcqtcy/BloodBullet_Game) — Python + pygame-ce 的俯视角 Roguelike 射击游戏：**开枪消耗生命，击杀才能回血**，生命值同时是弹药池。

- **核心机制**：生命值同时是弹药池，开枪扣血、击杀按实际耗血 ×1.35 返还；全部数值外置 `config.py`，14 个词条 + 3 种互斥子弹形态 + 三屏死亡复盘。
- **测试与平衡**：32 条用例、12 条缺陷单、22 条自动化用例（游戏回归 12 + 接口 10）、无头平衡测试与配表一致性校验 7 项全过，CI 自动运行；数值平衡报告可离线打开。

`Python` `pygame-ce` `Roguelike` `自动化测试`

---

## 工程习惯

| 数字可核验 | 测试与 CI | 记录取舍 |
|:---:|:---:|:---:|
| 指标、评测与报告尽量由脚本生成，能一键复现；查不到出处的数字不写进结论。 | 四个项目均配置 GitHub Actions，核心逻辑有单元测试或回归用例覆盖。 | 文档不只写「做了什么」，也写「为什么没选另一个方案」以及当前方案的边界。 |

---

<div align="center">

**欢迎交流 Java 后端、AI 应用与测试开发方向的机会**

[![Email](https://img.shields.io/badge/asdmdlbjn21%40163.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:asdmdlbjn21@163.com)
[![GitHub](https://img.shields.io/badge/@mcqtcy-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/mcqtcy)

<sub>所有数字均可回查到对应仓库的文档、测试或报告</sub>

</div>
