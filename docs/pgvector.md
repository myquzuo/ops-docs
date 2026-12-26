# pgvector

> 文档均为真实服务器实测落地，点击标题直接在线阅读。

| # | 技术文档 | 在线地址 |
|---|---|---|
| 1 | [pgvector 0.6 升级至 0.8 实战与索引兼容性验证](https://www.quzuo.net/document/M8NbXZz0wqvD) | [https://www.quzuo.net/document/M8NbXZz0wqvD](https://www.quzuo.net/document/M8NbXZz0wqvD) |
| 2 | [pgvector 0.8 HNSW 检索参数 hnsw.ef_search 调优与召回率-延迟权衡实战](https://www.quzuo.net/document/6254pM8MEBWk) | [https://www.quzuo.net/document/6254pM8MEBWk](https://www.quzuo.net/document/6254pM8MEBWk) |
| 3 | [pgvector 0.8 HNSW 索引构建 OOM 与磁盘满应急处理实战](https://www.quzuo.net/document/UjU2wGbQ0T5X) | [https://www.quzuo.net/document/UjU2wGbQ0T5X](https://www.quzuo.net/document/UjU2wGbQ0T5X) |
| 4 | [pgvector 0.8 HNSW 索引构建参数详解（m／ef_construction／maintenance_work_mem）](https://www.quzuo.net/document/cyVEy8IIoqOH) | [https://www.quzuo.net/document/cyVEy8IIoqOH](https://www.quzuo.net/document/cyVEy8IIoqOH) |
| 5 | [pgvector 0.8 IVFFlat 索引构建与 lists／probes 调优指南](https://www.quzuo.net/document/Cyc2NUoo6a2P) | [https://www.quzuo.net/document/Cyc2NUoo6a2P](https://www.quzuo.net/document/Cyc2NUoo6a2P) |
| 6 | [pgvector 0.8 Iterative Index Scan与过滤召回率修复实战](https://www.quzuo.net/document/TXwgIZMYCvaO) | [https://www.quzuo.net/document/TXwgIZMYCvaO](https://www.quzuo.net/document/TXwgIZMYCvaO) |
| 7 | [pgvector 0.8 向量检索未走索引（Seq Scan）排查实战](https://www.quzuo.net/document/olhFIs2V4NO6) | [https://www.quzuo.net/document/olhFIs2V4NO6](https://www.quzuo.net/document/olhFIs2V4NO6) |
| 8 | [pgvector 0.8 精确检索与近似检索及 ORDER BY 索引命中条件实战](https://www.quzuo.net/document/GsvuLwx980US) | [https://www.quzuo.net/document/GsvuLwx980US](https://www.quzuo.net/document/GsvuLwx980US) |
| 9 | [pgvector 0.8 距离运算符详解（L2／余弦／内积／L1／Hamming／Jaccard）](https://www.quzuo.net/document/RzblxOJa7KfJ) | [https://www.quzuo.net/document/RzblxOJa7KfJ](https://www.quzuo.net/document/RzblxOJa7KfJ) |
| 10 | [pgvector 0.8 部分索引与过滤向量查询优化实战](https://www.quzuo.net/document/cI4BhnhL1urQ) | [https://www.quzuo.net/document/cI4BhnhL1urQ](https://www.quzuo.net/document/cI4BhnhL1urQ) |
| 11 | [pgvector 0.8.7 + FTS 全文检索混合应用模式实战](https://www.quzuo.net/document/y03kEruSzy8j) | [https://www.quzuo.net/document/y03kEruSzy8j](https://www.quzuo.net/document/y03kEruSzy8j) |
| 12 | [pgvector 0.8.7 PGDG 仓库与预编译包安装实战](https://www.quzuo.net/document/ynEklwGndFNO) | [https://www.quzuo.net/document/ynEklwGndFNO](https://www.quzuo.net/document/ynEklwGndFNO) |
| 13 | [pgvector 0.8.7 Patroni 高可用集群实战](https://www.quzuo.net/document/oCYcVArSyd45) | [https://www.quzuo.net/document/oCYcVArSyd45](https://www.quzuo.net/document/oCYcVArSyd45) |
| 14 | [pgvector 0.8.7 TLS 加密与账号权限体系实践](https://www.quzuo.net/document/ip84ZA4fvSj8) | [https://www.quzuo.net/document/ip84ZA4fvSj8](https://www.quzuo.net/document/ip84ZA4fvSj8) |
| 15 | [pgvector 0.8.7 halfvec / bit 向量类型与索引支持详解](https://www.quzuo.net/document/RysjJ0JjPCdK) | [https://www.quzuo.net/document/RysjJ0JjPCdK](https://www.quzuo.net/document/RysjJ0JjPCdK) |
| 16 | [pgvector 0.8.7 shared_buffers 与缓存层调优实战（向量场景）](https://www.quzuo.net/document/Hvaj1KqanVKy) | [https://www.quzuo.net/document/Hvaj1KqanVKy](https://www.quzuo.net/document/Hvaj1KqanVKy) |
| 17 | [pgvector 0.8.7 × pg_search：BM25 全文与向量混合检索实战](https://www.quzuo.net/document/BngLtOrR2lDM) | [https://www.quzuo.net/document/BngLtOrR2lDM](https://www.quzuo.net/document/BngLtOrR2lDM) |
| 18 | [pgvector 0.8.7 召回率监控与回归测试实战](https://www.quzuo.net/document/xLs6UAqOBO7J) | [https://www.quzuo.net/document/xLs6UAqOBO7J](https://www.quzuo.net/document/xLs6UAqOBO7J) |
| 19 | [pgvector 0.8.7 在线创建索引（CONCURRENTLY）实战与失败清理](https://www.quzuo.net/document/JjRrTUkEU0PW) | [https://www.quzuo.net/document/JjRrTUkEU0PW](https://www.quzuo.net/document/JjRrTUkEU0PW) |
| 20 | [pgvector 0.8.7 应用双写与增量同步链路实战](https://www.quzuo.net/document/FuHr1e9jLXUw) | [https://www.quzuo.net/document/FuHr1e9jLXUw](https://www.quzuo.net/document/FuHr1e9jLXUw) |
| 21 | [pgvector 0.8.7 性能基准测试指南（ANN-Benchmarks／VectorDBBench）](https://www.quzuo.net/document/wAGBGRtYkvoW) | [https://www.quzuo.net/document/wAGBGRtYkvoW](https://www.quzuo.net/document/wAGBGRtYkvoW) |
| 22 | [pgvector 0.8.7 扩展生命周期管理实战（CREATE／ALTER UPDATE／DROP 与依赖链）](https://www.quzuo.net/document/FEasp5e5F40v) | [https://www.quzuo.net/document/FEasp5e5F40v](https://www.quzuo.net/document/FEasp5e5F40v) |
| 23 | [pgvector 0.8.7 新特性功能验证手册](https://www.quzuo.net/document/kvOFmDYbBugc) | [https://www.quzuo.net/document/kvOFmDYbBugc](https://www.quzuo.net/document/kvOFmDYbBugc) |
| 24 | [pgvector 0.8.7 水平扩展方案实战（只读副本 / Citus 分片 / PgDog 路由）](https://www.quzuo.net/document/iVkKAVcVm7Nu) | [https://www.quzuo.net/document/iVkKAVcVm7Nu](https://www.quzuo.net/document/iVkKAVcVm7Nu) |
| 25 | [pgvector 0.8.7 规模化迁移至 Milvus / Qdrant 实战](https://www.quzuo.net/document/gtn3biTVVTy0) | [https://www.quzuo.net/document/gtn3biTVVTy0](https://www.quzuo.net/document/gtn3biTVVTy0) |
| 26 | [pgvector HNSW 索引膨胀与 VACUUM ／ REINDEX CONCURRENTLY 运维实战](https://www.quzuo.net/document/LhdYJLsEBrkV) | [https://www.quzuo.net/document/LhdYJLsEBrkV](https://www.quzuo.net/document/LhdYJLsEBrkV) |
| 27 | [pgvector LangChain 集成实战（Python 向量库与检索链路）](https://www.quzuo.net/document/30BCCPUqqwcK) | [https://www.quzuo.net/document/30BCCPUqqwcK](https://www.quzuo.net/document/30BCCPUqqwcK) |
| 28 | [pgvector RAG 检索链路端到端实战（切分／检索／重排／上下文组装）](https://www.quzuo.net/document/c59bLlR7iJFS) | [https://www.quzuo.net/document/c59bLlR7iJFS](https://www.quzuo.net/document/c59bLlR7iJFS) |
| 29 | [pgvector VectorChord（vchord）介绍与选型](https://www.quzuo.net/document/IyWqzA2YlD0w) | [https://www.quzuo.net/document/IyWqzA2YlD0w](https://www.quzuo.net/document/IyWqzA2YlD0w) |
| 30 | [pgvector embedding 模型与向量维度选型实战](https://www.quzuo.net/document/gJRJUaQhsYyF) | [https://www.quzuo.net/document/gJRJUaQhsYyF](https://www.quzuo.net/document/gJRJUaQhsYyF) |
| 31 | [pgvector pg_stat_statements 向量慢查询分析与归因实战](https://www.quzuo.net/document/dpPxLpN9Bzau) | [https://www.quzuo.net/document/dpPxLpN9Bzau](https://www.quzuo.net/document/dpPxLpN9Bzau) |
| 32 | [pgvector pgai：库内向量化与 AI 集成实战](https://www.quzuo.net/document/pPxU6Myh09fH) | [https://www.quzuo.net/document/pPxU6Myh09fH](https://www.quzuo.net/document/pPxU6Myh09fH) |
| 33 | [pgvector vs Elasticsearch / OpenSearch 向量方案对比](https://www.quzuo.net/document/xDfFWYXOCRmt) | [https://www.quzuo.net/document/xDfFWYXOCRmt](https://www.quzuo.net/document/xDfFWYXOCRmt) |
| 34 | [pgvector 与 PG 扩展生态共存实战（依赖链、多扩展同库与升级路径）](https://www.quzuo.net/document/1wxbR8mjpltA) | [https://www.quzuo.net/document/1wxbR8mjpltA](https://www.quzuo.net/document/1wxbR8mjpltA) |
| 35 | [pgvector 与 PG 流复制部署实战（索引与向量数据复制行为验证）](https://www.quzuo.net/document/FGV2kAELX4zs) | [https://www.quzuo.net/document/FGV2kAELX4zs](https://www.quzuo.net/document/FGV2kAELX4zs) |
| 36 | [pgvector 与 PG 逻辑复制向量同步实战（订阅端扩展与索引重建验证）](https://www.quzuo.net/document/Y2X2xZpLnGIh) | [https://www.quzuo.net/document/Y2X2xZpLnGIh](https://www.quzuo.net/document/Y2X2xZpLnGIh) |
| 37 | [pgvector 与专用向量库（Milvus／Qdrant）选型对比](https://www.quzuo.net/document/zUM8neol76wc) | [https://www.quzuo.net/document/zUM8neol76wc](https://www.quzuo.net/document/zUM8neol76wc) |
| 38 | [pgvector 与主流应用框架集成实战（Python／Go／Node）](https://www.quzuo.net/document/ZwHgblIzUkho) | [https://www.quzuo.net/document/ZwHgblIzUkho](https://www.quzuo.net/document/ZwHgblIzUkho) |
| 39 | [pgvector 二进制量化（BQ）+ 重排两阶段检索实战](https://www.quzuo.net/document/pvEwV5X8pJVq) | [https://www.quzuo.net/document/pvEwV5X8pJVq](https://www.quzuo.net/document/pvEwV5X8pJVq) |
| 40 | [pgvector 云托管数据库支持现状对比（RDS ／ Supabase ／ Neon ／ Cloud SQL）](https://www.quzuo.net/document/KplJDzlS7czN) | [https://www.quzuo.net/document/KplJDzlS7czN](https://www.quzuo.net/document/KplJDzlS7czN) |
| 41 | [pgvector 何时选择：单一数据库架构与中小规模数据集场景](https://www.quzuo.net/document/AsebF1Cr88Hv) | [https://www.quzuo.net/document/AsebF1Cr88Hv](https://www.quzuo.net/document/AsebF1Cr88Hv) |
| 42 | [pgvector 分区表与多租户隔离实战](https://www.quzuo.net/document/lFLvgriaK9E9) | [https://www.quzuo.net/document/lFLvgriaK9E9](https://www.quzuo.net/document/lFLvgriaK9E9) |
| 43 | [pgvector 召回率偏低排查实战（参数配置与数据分布成因）](https://www.quzuo.net/document/OTFM3bARKTsI) | [https://www.quzuo.net/document/OTFM3bARKTsI](https://www.quzuo.net/document/OTFM3bARKTsI) |
| 44 | [pgvector 向量 + SQL 过滤组合查询实战](https://www.quzuo.net/document/0OVPGHZjksEI) | [https://www.quzuo.net/document/0OVPGHZjksEI](https://www.quzuo.net/document/0OVPGHZjksEI) |
| 45 | [pgvector 向量数据生命周期管理与冷热分层实战](https://www.quzuo.net/document/TumIByhhsjvJ) | [https://www.quzuo.net/document/TumIByhhsjvJ](https://www.quzuo.net/document/TumIByhhsjvJ) |
| 46 | [pgvector 多向量列与多模型共存检索实战](https://www.quzuo.net/document/Se3mQsMv8c8s) | [https://www.quzuo.net/document/Se3mQsMv8c8s](https://www.quzuo.net/document/Se3mQsMv8c8s) |
| 47 | [pgvector 大表膨胀与 autovacuum 治理实战](https://www.quzuo.net/document/B5sRaQGdqfww) | [https://www.quzuo.net/document/B5sRaQGdqfww](https://www.quzuo.net/document/B5sRaQGdqfww) |
| 48 | [pgvector 大规模向量批量导入优化（COPY / 先导入后建索引）实战](https://www.quzuo.net/document/EeB78NZs8GDk) | [https://www.quzuo.net/document/EeB78NZs8GDk](https://www.quzuo.net/document/EeB78NZs8GDk) |
| 49 | [pgvector 大规模向量索引构建耗时与内存占用估算实战](https://www.quzuo.net/document/9eQR7jNuUGFx) | [https://www.quzuo.net/document/9eQR7jNuUGFx](https://www.quzuo.net/document/9eQR7jNuUGFx) |
| 50 | [pgvector 官方 Docker 镜像（pgvector/pgvector）部署实战](https://www.quzuo.net/document/5X49gQdfFHhe) | [https://www.quzuo.net/document/5X49gQdfFHhe](https://www.quzuo.net/document/5X49gQdfFHhe) |
| 51 | [pgvector 并行索引构建与内存调优实战（max_parallel_maintenance_workers / tmpfs）](https://www.quzuo.net/document/RlhTJOZimvss) | [https://www.quzuo.net/document/RlhTJOZimvss](https://www.quzuo.net/document/RlhTJOZimvss) |
| 52 | [pgvector 批量导入导出与数据迁移实战](https://www.quzuo.net/document/XdVNgFkzE0vW) | [https://www.quzuo.net/document/XdVNgFkzE0vW](https://www.quzuo.net/document/XdVNgFkzE0vW) |
| 53 | [pgvector 数据纳入 PG 备份体系实战（pg_dump 与 pgBackRest）](https://www.quzuo.net/document/lKRHu1IrpG3q) | [https://www.quzuo.net/document/lKRHu1IrpG3q](https://www.quzuo.net/document/lKRHu1IrpG3q) |
| 54 | [pgvector 查询计划诊断：索引为什么没走](https://www.quzuo.net/document/PEOgv7AUB69E) | [https://www.quzuo.net/document/PEOgv7AUB69E](https://www.quzuo.net/document/PEOgv7AUB69E) |
| 55 | [pgvector 检索结果缓存与失效设计实战](https://www.quzuo.net/document/vbiR7lG3fEoH) | [https://www.quzuo.net/document/vbiR7lG3fEoH](https://www.quzuo.net/document/vbiR7lG3fEoH) |
| 56 | [pgvector 源码编译安装与 PG 版本兼容性实战](https://www.quzuo.net/document/Nlp6yc4tnWl5) | [https://www.quzuo.net/document/Nlp6yc4tnWl5](https://www.quzuo.net/document/Nlp6yc4tnWl5) |
| 57 | [pgvector 版本路线图（0.7 / 0.8）与特性边界解读](https://www.quzuo.net/document/OvTaJEnFgdsI) | [https://www.quzuo.net/document/OvTaJEnFgdsI](https://www.quzuo.net/document/OvTaJEnFgdsI) |
| 58 | [pgvector 生态：VectorChord（vchord）安装与使用](https://www.quzuo.net/document/7qtvdhPAD14C) | [https://www.quzuo.net/document/7qtvdhPAD14C](https://www.quzuo.net/document/7qtvdhPAD14C) |
| 59 | [pgvector 生态：pgvecto.rs 介绍与选型](https://www.quzuo.net/document/0lN3IJkLhDQP) | [https://www.quzuo.net/document/0lN3IJkLhDQP](https://www.quzuo.net/document/0lN3IJkLhDQP) |
| 60 | [pgvector 生态：pgvecto.rs 安装与使用](https://www.quzuo.net/document/IyC6iSOUSrKo) | [https://www.quzuo.net/document/IyC6iSOUSrKo](https://www.quzuo.net/document/IyC6iSOUSrKo) |
| 61 | [pgvector 监控接入实战（postgres_exporter + Prometheus + Grafana）](https://www.quzuo.net/document/Nlr3Sv74h0k8) | [https://www.quzuo.net/document/Nlr3Sv74h0k8](https://www.quzuo.net/document/Nlr3Sv74h0k8) |
| 62 | [pgvector 稀疏向量与混合检索（pgvector + tsvector 全文）实践](https://www.quzuo.net/document/GSFxNAt4XHkc) | [https://www.quzuo.net/document/GSFxNAt4XHkc](https://www.quzuo.net/document/GSFxNAt4XHkc) |
| 63 | [pgvector 类型上限与容量规划实战（vector / halfvec / sparsevec / bit 边界矩阵）](https://www.quzuo.net/document/edjehCIX5goD) | [https://www.quzuo.net/document/edjehCIX5goD](https://www.quzuo.net/document/edjehCIX5goD) |
| 64 | [pgvector 精确检索并行化与距离运算符调优](https://www.quzuo.net/document/ckLhd0blL87u) | [https://www.quzuo.net/document/ckLhd0blL87u](https://www.quzuo.net/document/ckLhd0blL87u) |
| 65 | [pgvector 索引大小与检索命中率监控实战（pg_stat 视图与自定义指标）](https://www.quzuo.net/document/Yeh1X17srWWR) | [https://www.quzuo.net/document/Yeh1X17srWWR](https://www.quzuo.net/document/Yeh1X17srWWR) |
| 66 | [pgvector 行级安全（RLS）与向量数据权限隔离实战](https://www.quzuo.net/document/c9T94TBM2MHh) | [https://www.quzuo.net/document/c9T94TBM2MHh](https://www.quzuo.net/document/c9T94TBM2MHh) |
| 67 | [pgvector 行级安全（RLS）与权限感知检索实战](https://www.quzuo.net/document/xV472XUuVy2G) | [https://www.quzuo.net/document/xV472XUuVy2G](https://www.quzuo.net/document/xV472XUuVy2G) |
| 68 | [pgvector 表达式索引家族实战（halfvec / subvector 索引与重排）](https://www.quzuo.net/document/eQChYd563Exe) | [https://www.quzuo.net/document/eQChYd563Exe](https://www.quzuo.net/document/eQChYd563Exe) |
| 69 | [pgvector 语义去重与近重复检测实战](https://www.quzuo.net/document/GNOCZM2js4FR) | [https://www.quzuo.net/document/GNOCZM2js4FR](https://www.quzuo.net/document/GNOCZM2js4FR) |
| 70 | [pgvector 迭代索引扫描生产调优实战（max_scan_tuples／scan_mem_multiplier 与严格排序控制）](https://www.quzuo.net/document/x5exGHU5dfmk) | [https://www.quzuo.net/document/x5exGHU5dfmk](https://www.quzuo.net/document/x5exGHU5dfmk) |
| 71 | [pgvector 集成实战：LlamaIndex／SQLAlchemy + pgvector](https://www.quzuo.net/document/6a2wq6az5WcO) | [https://www.quzuo.net/document/6a2wq6az5WcO](https://www.quzuo.net/document/6a2wq6az5WcO) |
| 72 | [pgvector 高并发压测与 SLO 容量规划实战](https://www.quzuo.net/document/cTPjkmlxrGfU) | [https://www.quzuo.net/document/cTPjkmlxrGfU](https://www.quzuo.net/document/cTPjkmlxrGfU) |
| 73 | [pgvectorscale 介绍与选型](https://www.quzuo.net/document/G5t7akEV3EtX) | [https://www.quzuo.net/document/G5t7akEV3EtX](https://www.quzuo.net/document/G5t7akEV3EtX) |
| 74 | [pgvectorscale 安装与配置详解](https://www.quzuo.net/document/coA7KfZlJDOX) | [https://www.quzuo.net/document/coA7KfZlJDOX](https://www.quzuo.net/document/coA7KfZlJDOX) |
| 75 | [pgvectorscale 扩展实战（StreamingDiskANN／SBIVF 索引与量化）](https://www.quzuo.net/document/3CLQyoYcZaPn) | [https://www.quzuo.net/document/3CLQyoYcZaPn](https://www.quzuo.net/document/3CLQyoYcZaPn) |
| 76 | [pgvectorscale 运维与版本升级实战](https://www.quzuo.net/document/0ErzDsuV4ZHk) | [https://www.quzuo.net/document/0ErzDsuV4ZHk](https://www.quzuo.net/document/0ErzDsuV4ZHk) |

[← 返回文档总览](../README.md)
