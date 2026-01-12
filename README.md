# DataMover - 数据迁移同步平台 | 可视化ETL工具 | 支持达梦/人大金仓/高斯数据库 | 国产化数据库迁移解决方案

![DataMover Logo](./image/logo1.png)

**数据迁移 · 数据同步 · 轻量ETL · 可视化操作 · 国产化兼容**

​    [**官网**](https://datamover.cn/) ·    [**在线文档**](https://datamover.cn/doc) ·    [**立即试用**](https://datamover.cn/download.html)

​    ![img](https://img.shields.io/badge/%E7%89%88%E6%9C%AC-v1.0.0-blue?logo=git)    ![img](https://img.shields.io/badge/%E6%94%AF%E6%8C%8135%2B%E6%95%B0%E6%8D%AE%E6%BA%90-MySQL%2C%20PostgreSQL%2C%20Oracle%2C%20Kafka%2C%20Redis...-green)    ![img](https://img.shields.io/badge/%E9%83%A8%E7%BD%B2%E8%A6%81%E6%B1%82-JDK8+%20MySQL-orange)  

------

## 🎯 DataMover 产品定位 | 解决什么问题

**DataMover** 是一款面向企业级场景的数据同步与迁移平台，专为解决异构数据库间的数据流转难题而设计。无需编码、无需复杂调度，5 分钟构建稳定可靠的数据管道。

### ✅ 核心优势

- **35+ 数据源支持**：MySQL、PostgreSQL、Oracle、SQL Server、达梦、人大金仓、GaussDB、ClickHouse、Kafka、Redis、FTP等  
- **全量 + 增量 + 实时同步**：基于时间戳、自增 ID 或日志解析（部分源），支持断点续传与失败重试  
- **智能字段映射**：自动识别类型差异（如 MySQL `DATETIME` → PostgreSQL `TIMESTAMP`），支持手动调整  
- **Web 可视化操作**：全流程图形界面，任务配置、监控、日志一目了然  
- **私有化部署**：数据全程内网流转，满足金融、政务、能源等高安全要求  ，数据不出内网，支持集群部署。
- **永久免费版**：个人开发者、中小企业零成本使用（[详见免费版说明](https://www.qianwen.com/chat/efa2ae1ea30b44bbaa1885d0cf787aeb?code=lapnbfugti&msclkid=8ac235409fe410a8381e5db264fb1fa5#-免费版说明)）

> 💡 **典型场景**：国产化替代迁移（MySQL → 达梦/PG）、业务库到分析库同步、多源数据汇聚、日志采集入仓等。

---

## 🔍 与 DataX、Kettle 等工具对比

DataMover 并非要取代所有工具，而是为 **“易用、高频、可视化”** 同步场景提供更优解。下表对比业界常用方案：

| 能力 | **DataMover** | **DataX** | **Kettle** | **Apache NiFi** | **Flink CDC** |
|------|---------------|-----------|-------------|------------------|----------------|
| **定位** | 轻量同步平台 | 批量离线同步 | ETL 工具 | 流式数据管道 | 实时变更捕获 |
| **是否开源** | ❌ 闭源（免费版可用） | ✅ 阿里开源 | ✅ 开源 | ✅ Apache 开源 | ✅ 开源 |
| **Web UI** | ✅ 内置完整 Web 控制台 | ❌ 无（需 DataX-Web） | ⚠️ Spoon 为桌面客户端 | ✅ 强大可视化流编排 | ❌ 无（需 Flink SQL / 编程） |
| **配置方式** | 表单 + 拖拽 | 手写 JSON | 图形化（本地） | 拖拽流程图 | 编写 Java/SQL 代码 |
| **增量同步** | ✅ 时间戳/ID/CDC | ❌ 仅全量 | ✅（需脚本） | ✅（需 Processor 配置） | ✅（基于日志，强实时） |
| **国产数据库支持** | ✅ 达梦、人大金仓、GaussDB 开箱即用 | ⚠️ 需自研插件 | ⚠️ 社区驱动，适配弱 | ⚠️ 需自定义 Processor | ⚠️ 官方不支持国产库 |
| **部署复杂度** | ⭐ 极简（JDK + MySQL） | ⭐⭐ 中（需调度） | ⭐⭐⭐ 高 | ⭐⭐⭐⭐ 极高（集群/ZooKeeper） | ⭐⭐⭐⭐ 高（Flink 集群） |
| **学习成本** | 低（5 分钟上手） | 高（JSON 结构） | 中（ETL 概念） | 高（流处理模型） | 极高（需编程+流计算知识） |
| **适合人群** | DBA、运维、业务开发 | 大数据工程师 | ETL 工程师 | 数据平台架构师 | 实时数仓工程师 |

### 适用场景建议

#### ✅ **选择 DataMover**：

- 企业日常数据同步需求
- 国产化数据库迁移项目
- 缺乏大数据专业团队的场景
- 需要快速交付的数据项目
- 对数据安全和私有化有要求

#### ⚠️ **考虑其他工具**：

- 已有成熟的大数据平台（可延续现有技术栈）
- 需要进行复杂数据清洗和转换
- 实时性要求极高的场景（毫秒级延迟）
- 预算有限且有能力自行维护

> 💬 用户反馈：“DataX 功能强大但太重，我们只是想每天同步订单表，DataMover 刚刚好，相比于DataX配置时间减少90%。”

---

## 🚀 快速开始

### 系统要求

- **操作系统**：CentOS /Ubuntu/Windows /macOS
- **Java环境**：JDK 8或11（推荐OpenJDK）
- **数据库**：MySQL 5.7+（用于存储元数据）
- **硬件配置**：最低2核4GB，推荐4核8GB
- **磁盘空间**：至少20GB可用空间

### 1. 下载安装包

前往 [**官方下载页**](https://datamover.cn/download.html) 获取最新版本：

- Windows（ .zip）
- Linux（.tar.gz）

### 2. 环境准备

- JDK 8 或更高版本
- MySQL 5.7+（用于存储任务元数据，非同步目标）

### 3. 启动服务

参考安装文档完成DataMover安装。

[全新安装(Linux) | DataMover在线文档](https://datamover.cn/doc/guide/全新安装-Linux.html)

[全新安装(Windows、Mac) | DataMover在线文档](https://datamover.cn/doc/guide/全新安装-Windows.html)

```bash
# Linux / macOS
./manager/bin/start.sh
./worker/bin/start.sh

# Windows
双击 manager/bin/start.bat
双击 worker/bin/start.bat
```

### 4. 访问 Web UI

打开浏览器访问：
👉 **[http://ip:8000](http://ip:8080/)**
默认账号：`admin`　密码：`admin123`

![login](./image/login.png)

> 📖 详细部署指南请见：[《快速开始》](https://datamover.cn/doc/guide/三分钟构建第一个任务.html)

------

## 🔧 功能演示：MySQL → PostgreSQL 同步

1. 在「数据源管理」中添加 MySQL 和 PostgreSQL 连接  
2. 创建「同步任务」，选择源表与目标表  
3. 系统自动完成字段映射（支持手动修正）  
4. 选择同步模式：**全量** 或 **增量（基于时间字段）**  
5. 启动任务，实时查看进度、速率、错误日志

![1](./image/1.png)

![1](./image/2.png)

![1](./image/3.png)

![1](./image/4.png)

![1](./image/5.png)

![1](./image/6.png)



> 注：实际界面以产品版本为准。

------

## 🆓 免费版说明

DataMover 提供 **永久免费版本**，功能完整，适用于轻量级生产环境：

| 功能                 | 免费版                          |
| -------------------- | ------------------------------- |
| 并发同步任务数       | ≤ 3 个（包含一个实时CDC任务）   |
| 单任务最大表数       | ≤ 10 张（实时CDC任务支持150张） |
| 数据量限制           | 无                              |
| 同步速率限制         | 无                              |
| Web UI / 监控 / 日志 | ✅ 完整支持                      |
| 技术支持             | 社区支持（邮件/微信）           |

> 💼 **企业用户**如需更多任务、高可用集群、专属 SLA 支持，请联系 [service@datamover.cn](service@datamover.cn)

------

## 🔖 技术标签
`数据迁移` `数据同步` `ETL工具` `可视化数据管道` `国产数据库迁移` `达梦迁移工具` `人大金仓同步` `异构数据同步` `实时CDC` `数据集成` `MySQL迁移` `Oracle迁移` `PostgreSQL同步` `Kafka数据集成` `ClickHouse同步` `数据备份` `数据复制` `企业级数据平台` `信创解决方案` `国产化替代` `数据迁移工具` `数据库同步软件` `ETL数据集成` `国产化迁移平台` `达梦数据库迁移` `人大金仓同步工具` `异构数据同步方案` `实时数据管道` `可视化数据同步` `企业数据中台建设`

## ⚠️ 版权与许可声明

```
Copyright © 2023–2026 DataMover. All rights reserved.

DataMover 是一款闭源商业软件，受中华人民共和国著作权法及国际知识产权条约保护。

- 免费版本可免费用于个人学习、测试及企业非关键业务场景。
- 未经书面授权，禁止对本软件进行反向工程、反编译、转售、嵌入竞品或用于违法用途。
- 企业生产环境大规模使用建议购买商业授权，获取 SLA 保障与技术支持。
```

> 📌 本仓库 **不包含任何源代码**，仅用于产品介绍、文档链接。

------

## 📬 支持与交流

- 📧 技术支持：[service@datamover.cn](mailto:service@datamover.cn)  
- ☎️ 商务合作：[service@datamover.cn](mailto:service@datamover.cn)  
- 🌐 官方网站：[https://datamover.cn](https://datamover.cn/)  
- 📚 在线文档：https://datamover.cn/doc  
- 💬 技术交流群：[扫码添加微信](https://datamover.cn)（官网底部二维码）

> 欢迎提交使用反馈！我们将持续优化 DataMover，助力国产数据生态建设。

------

## ❓ FAQ常见问题

### Q1：DataMover支持哪些国产数据库？
**A**：DataMover原生支持**达梦DM**、**人大金仓Kingbase**、**华为GaussDB**、**TiDB**、**OceanBase**等主流国产数据库。

### Q2：与DataX、Kettle有什么区别？
**A**：DataMover相比DataX提供可视化界面，相比Kettle更轻量易用，特别针对国产数据库优化。

### Q3：免费版有什么限制？
**A**：免费版支持3个并发任务、10张表/任务，完全免费使用，免费版授权码可重复获取。

### Q4：如何获得技术支持？
**A**：添加客服微信获取技术支持。 

![wx](./image/wx.jpg) 

© 2023–2026 DataMover · 让数据流动更简单、更可靠