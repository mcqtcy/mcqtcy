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

2028 届计算机科学与技术本科在读，坐标黑龙江大庆，可到外地坐班。求职方向为 **Java 后端开发**、**AI 应用**与**测试开发**。做事偏工程化：先把功能完整跑通，再补齐测试、文档和部署，让结果可复现、可核对。

| 学校 | 专业 | 坐标 | 求职方向 | 到岗 |
|:---:|:---:|:---:|:---:|:---:|
| 黑龙江八一农垦大学 | 计算机科学与技术 | 黑龙江 · 大庆 | Java 后端 / AI 应用 / 测试开发 | 可到外地坐班，连续 5 个月，每周 5–6 天 |

教育背景：2024.09 – 2028.06 ｜ 中国大学生计算机设计大赛国家级二等奖、省级二等奖 ｜ 参与省级大学生创新创业训练计划项目立项 ｜ 担任学习委员

## 亮点速览

| 项目经验 | 检索效果 | 数据质检 | 测试与 CI |
|:---:|:---:|:---:|:---:|
| **4** 个完整项目<br>后端 / AI 应用 / 数据 / 游戏 | **Ans@3 92.4%**<br>92 条检索评测 | **923 张图**<br>质检问题 0 条 | **4 个仓库均通过 CI**<br>JUnit 78 · pytest 49 · 接口 38 |

## 技术栈

| | |
|:---|:---|
| **后端与数据库** | ![Java](https://img.shields.io/badge/Java-17%2F21-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![MyBatis](https://img.shields.io/badge/MyBatis-3.0-000000?style=flat-square) ![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Shiro](https://img.shields.io/badge/Shiro-2.0-FF6D00?style=flat-square) ![Thymeleaf](https://img.shields.io/badge/Thymeleaf-3.1-005F0F?style=flat-square&logo=thymeleaf&logoColor=white) ![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white) |
| **Python 与 AI 应用** | ![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![ONNX Runtime](https://img.shields.io/badge/ONNX%20Runtime-005CED?style=flat-square&logo=onnx&logoColor=white) ![YOLOv8](https://img.shields.io/badge/YOLOv8-ultralytics-111F68?style=flat-square) ![RAG](https://img.shields.io/badge/RAG-TF--IDF%20%2F%20BM25-4B8BBE?style=flat-square) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) |
| **测试与工程化** | ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![JUnit 5](https://img.shields.io/badge/JUnit%205-25A162?style=flat-square&logo=junit5&logoColor=white) ![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white) |
| **AI 工具** | WorkBuddy · TRAE · opencode · ZCode · MiniMax Code · Claude Code · Codex · 智谱 GLM / OpenRouter 接入 |

---

## 精选项目

<a href="https://github.com/mcqtcy/CourseHub">
  <img src="https://mcqtcy.github.io/mcqtcy/assets/coursehub.svg" width="100%" alt="CourseHub · 教务选课管理系统">
</a>

[![CI](https://github.com/mcqtcy/CourseHub/actions/workflows/ci.yml/badge.svg)](https://github.com/mcqtcy/CourseHub/actions/workflows/ci.yml) [**CourseHub · 教务选课管理系统**](https://github.com/mcqtcy/CourseHub) — Spring Boot 3 + MyBatis + MySQL + Shiro 的服务端渲染教务系统，覆盖课程、教师、学生、成绩、选课五块业务（74 个业务 Java 类、14 张表、28 个页面）。

- **权限与数据隔离**：按菜单、角色、用户身份三层控制页面与数据访问，学生只能查看和操作本人的选课与成绩。
- **核心业务**：学分加权 GPA 与年级排名、选课时间冲突拦截、登录失败锁定、操作与访问双日志、Excel 导入导出、ECharts 统计图表、协同过滤课程推荐。
- **账号体系与测试**：学号 / 教工号直接登录，独立密码盐与自助改密，老数据在启动时自动迁移；JUnit 78 + 接口自动化 38 + Playwright UI 9，共 125 条自动化测试，GitHub Actions 持续集成；另完成手写 RESP 缓存实验，回源 139ms → 命中 1ms，以及 5 组 JDK 并发对照实验。

`Java` `Spring Boot 3` `MyBatis` `MySQL` `Shiro` `Thymeleaf` `ECharts`

<br>

<a href="https://github.com/mcqtcy/BananaVision_Lab">
  <img src="https://mcqtcy.github.io/mcqtcy/assets/bananavision.svg" width="100%" alt="BananaVision_Lab · 数据标注质检与模型部署">
</a>

[![CI](https://github.com/mcqtcy/BananaVision_Lab/actions/workflows/ci.yml/badge.svg)](https://github.com/mcqtcy/BananaVision_Lab/actions/workflows/ci.yml) [**BananaVision_Lab · 数据标注质检与模型部署**](https://github.com/mcqtcy/BananaVision_Lab) — 以 923 张香蕉图像为数据集（104 张自采 + 819 张公开 BananaImageBD，CC BY 4.0），四类标框，完成从数据采集、标注质检、模型训练到接口部署的完整流程。

- **标注与质检**：实现 YOLOv8 预标注 + 人工复核的半自动标注工具与 6 条质检规则；阈值调到 0.95 后超大框命中从 22 张降至 0 张，923 张质检问题 0 条，并核验图片 md5 无重复（另有 14 对水平镜像跨 split 已记录为待修问题）。
- **训练与部署**：YOLOv8n 训练评估与 ONNX 导出，2026-12-23 重划重训后 93 张测试集 mAP50 0.8717、mAP50-95 0.8083；ONNX 与 PyTorch 在 93 张测试图上类别一致 93/93，框 IoU 均值 0.9991；提供 FastAPI + ONNX Runtime 推理服务，并实现同接口的 JDK 21 版本做技术栈对照。
- **数据与测试**：编写合规爬虫、SQLite 三层数仓与端到端数据流水线，覆盖采集 → 清洗 → 入库 → 指标 → 日报，统计口径与 SQL 核对一致；20 条用例、6 条缺陷单，修复 5 条、保留 1 条，49 条 pytest（另有接口自动化 17 条），CI 自动运行。

`Python` `YOLOv8` `PyTorch` `ONNX Runtime` `FastAPI` `SQLite` `Java` `pytest`

<br>

<a href="https://github.com/mcqtcy/ProjectQA_RAG">
  <img src="https://mcqtcy.github.io/mcqtcy/assets/projectqa-rag.svg" width="100%" alt="ProjectQA_RAG · 零依赖文档检索问答">
</a>

[![CI](https://github.com/mcqtcy/ProjectQA_RAG/actions/workflows/ci.yml/badge.svg)](https://github.com/mcqtcy/ProjectQA_RAG/actions/workflows/ci.yml) [**ProjectQA_RAG · 零依赖文档检索问答**](https://github.com/mcqtcy/ProjectQA_RAG) — 把三个项目的 13 份 Markdown 文档共 128 条切片做成可检索的知识库，回答始终标注到文件与小节。

- **检索实现**：仅用 Python 标准库实现中文 bigram 分词、按标题结构化切片、倒排索引，以及 TF-IDF / BM25 双路召回与融合排序，未依赖 LangChain 或向量数据库。
- **评测结果**：对比多种检索策略，92 条检索评测同义扩展 + 结构重排后 Ans@3 92.4%、MRR 0.817、Doc@3 95.7%；纯向量检索 Doc@1 78.3%，因此以词法检索为主方案。
- **评测与工程化**：26 条答案级评测要点覆盖 92.5%、加权 Kappa 0.79；Agent 8 条任务完成 7/8、工具选择 8/8（单次观测），护栏单测 12 条、多 Agent 17 条；提供 `/health`、`/metrics` 监控接口与启停、日志轮转脚本。

`Python` `RAG` `BM25` `TF-IDF` `Agent` `评测`

<br>

<a href="https://github.com/mcqtcy/BloodBullet_Game">
  <img src="https://mcqtcy.github.io/mcqtcy/assets/bloodbullet.svg" width="100%" alt="BloodBullet_Game · 血弹 Roguelike 射击">
</a>

[![CI](https://github.com/mcqtcy/BloodBullet_Game/actions/workflows/ci.yml/badge.svg)](https://github.com/mcqtcy/BloodBullet_Game/actions/workflows/ci.yml) [**BloodBullet_Game · 血弹 Roguelike 射击**](https://github.com/mcqtcy/BloodBullet_Game) — Python + pygame-ce 的俯视角 Roguelike 射击游戏：**开枪消耗生命，击杀才能回血**，生命值同时是弹药池。

- **核心机制**：生命值同时作为弹药，开枪扣血、击杀按消耗比例返还；全部数值外置在 `config.py`，包含 14 个词条、3 种互斥子弹形态与三屏死亡复盘。
- **测试与平衡**：pytest 25 条（回归 16 + 回放 9）、12 条缺陷单、配表校验 8 项，配套无头平衡测试，CI 自动运行；数值平衡报告可离线查看。

`Python` `pygame-ce` `Roguelike` `自动化测试`

---

## 工程习惯

| 结果可验证 | 重视测试 | 文档与复盘 |
|:---:|:---:|:---:|
| 指标和结论都有对应脚本或测试支撑，能复现、能核对。 | 四个项目均配置 GitHub Actions，核心逻辑有单元测试或回归用例。 | 文档说明方案取舍与当前局限，便于交接和继续迭代。 |

---

<div align="center">

**欢迎交流 Java 后端、AI 应用与测试开发方向的机会**

[![Email](https://img.shields.io/badge/asdmdlbjn21%40163.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:asdmdlbjn21@163.com)
[![GitHub](https://img.shields.io/badge/@mcqtcy-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/mcqtcy)

<sub>项目细节与数据均可在对应仓库查看</sub>

</div>
