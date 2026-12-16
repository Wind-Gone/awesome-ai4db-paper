# AI4DB Paper Sets [![666](https://awesome.re/badge.svg)](https://awesome.re)

[![Awesome AI4DB Paper](https://img.shields.io/static/v1?label=&message=Awesome+AI4DB+Paper&color=black&logo=awesomelists)](https://github.com/Wind-Gone/awesome-ai4db-paper)
![](https://img.shields.io/github/last-commit/Wind-Gone/awesome-ai4db-paper?color=green)
![visitor badge](https://visitor-badge.laobi.icu/badge?page_id=Wind-Gone.awesome-ai4db-paper)
[![GitHub Repo stars](https://img.shields.io/github/stars/Wind-Gone/awesome-ai4db-paper?style=social)](https://github.com/Wind-Gone/awesome-ai4db-paper)
[![GitHub Repo forks](https://img.shields.io/github/forks/Wind-Gone/awesome-ai4db-paper?style=social)](https://github.com/Wind-Gone/awesome-ai4db-paper)

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=120&section=header&text=AI4DB%20Paper%20Sets&fontSize=40" alt="AI4DB Paper Sets banner">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&duration=3000&pause=1000&color=36BCF7&center=true&vCenter=true&width=680&lines=AI4DB+Paper+Sets;395+papers+indexed" alt="Typing summary">
</div>

![papers](https://img.shields.io/badge/papers-395-blue?style=for-the-badge) ![categories](https://img.shields.io/badge/categories-6-purple?style=for-the-badge) ![VLDB 27](https://img.shields.io/badge/VLDB%2027-22-orange?style=for-the-badge) ![SIGMOD 27](https://img.shields.io/badge/SIGMOD%2027-42-red?style=for-the-badge) ![ICDE](https://img.shields.io/badge/ICDE-22-blueviolet?style=for-the-badge) [![license](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)](LICENSE)

Web version: [Paper Explorer](https://wind-gone.top//papers/?repo=ai4db)

<details>
<summary><b>Quick Links</b></summary>

| Section | Papers |
| --- | ---: |
| [Learning-based Query Optimization](#learning-based-query-optimization) | 133 |
| [Semantic Query Optimization](#semantic-query-optimization) | 117 |
| [Learned Storage and Index](#learned-storage-and-index) | 41 |
| [Tuning and Configuration](#tuning-and-configuration) | 47 |
| [Database System Safety](#database-system-safety) | 8 |
| [LLM Infrastructure](#llm-infrastructure) | 49 |

</details>

<details>
<summary><b>Legend</b></summary>

| 写法 | 含义 |
| --- | --- |
| `[VLDB 27]` / `[SIGMOD 27]` / `[ICDE 26]` | 会议与年份 |
| `[]()` | 官方页面暂未提供 PDF |
| `Alias - Title` | 系统别名与论文标题 |
| TOC 中的 `(N)` | 该分类下论文数（含子分类） |

</details>

---

## Introduction

A curated paper list for AI × database systems: learning-based query optimization, semantic query processing, LLM infrastructure, agentic databases, learned storage and indexes, tuning, and database system safety.

## Contributing

The repository is under construction. Welcome new PR, please conform to the committed rules:

```bash
paperName(with pdf link) [MeetingName Year] Github link if it has open-sourced code (optional)
```
## Acknowledge
Thanks to all authors of the paper/repository I cite :D

## Table of Content

- [Introduction](#introduction)
- [Contributing](#contributing)
- [Acknowledge](#acknowledge)
- [Learning-based Query Optimization](#learning-based-query-optimization)
  - [Training Data](#training-data)
  - [Survey](#survey)
  - [Cardinality Estimation](#cardinality-estimation)
    - [Survey](#survey-1)
  - [Plan Hints](#plan-hints)
  - [Cost Model](#cost-model)
    - [Survey](#survey-2)
  - [SQL Embedding](#sql-embedding)
  - [Join Order](#join-order)
  - [Query Rewrite](#query-rewrite)
  - [End-to-end Systems](#end-to-end-systems)
  - [Text2SQL](#text2sql)
    - [Survey](#survey-3)
    - [Safety](#safety)
- [Semantic Query Optimization](#semantic-query-optimization)
  - [Systems](#systems)
  - [Query Optimization](#query-optimization)
  - [Operators](#operators)
  - [Benchmarks](#benchmarks)
  - [Agents](#agents)
  - [Survey](#survey-4)
  - [Research Perspectives](#research-perspectives)
- [Learned Storage and Index](#learned-storage-and-index)
  - [Query Processing](#query-processing)
  - [Storage](#storage)
  - [Index](#index)
    - [Survey](#survey-5)
- [Tuning and Configuration](#tuning-and-configuration)
  - [General Tuning](#general-tuning)
  - [Index Tuning](#index-tuning)
  - [Survey](#survey-6)
- [Database System Safety](#database-system-safety)
- [LLM Infrastructure](#llm-infrastructure)
  - [Infrastructure](#infrastructure)
  - [Data Processing](#data-processing)
  - [Tuning](#tuning)

## Learning-based Query Optimization
1. [E-LQO: A Comprehensive Energy Evaluation Framework for Learned Query Optimization](https://dl.acm.org/doi/epdf/10.1145/3837107) [PACMMOD 26]
2. [NeurQO: Query Optimization as a Learnable Function](https://dl.acm.org/doi/pdf/10.1145/3856358) [PACMMOD 26]
3. [SEFRQO: A Self-Evolving Fine-Tuned RAG-Based Query Optimizer]() [SIGMOD 26]
4. [NeurStore: Efficient In-database Deep Learning Model Management System]() [SIGMOD 26]
5. [Lamba: A pretrained model for latency prediction over distributed databases](https://link.springer.com/article/10.1007/s00778-026-00970-y) [VLDBJ 26]
6. [LIO: A lightweight and interpretable query optimizer based on an evolutionary forest](https://www.vldb.org/pvldb/vol19/p1088-ye.pdf) [VLDB 26]
7. [Practical Parameterized Query Optimization via Efficient Plan Reuse and List-wise Ranking](https://dl.acm.org/doi/pdf/10.1145/3788254) [VLDB 26]
8. [Divo: Learning a Stable and Effective Query Optimizer with a Diverse Workload](https://dl.acm.org/doi/pdf/10.1145/3786641) [SIGMOD 26]
9. [RankPQO: Learning-to-Rank for Parametric Query Optimization](https://github.com/songsong945/RankPQO/blob/main/RankPQO_Technical_Report.pdf) [VLDB 25]
10. [LEAP: A Low-cost Spark SQL Query Optimizer using Pairwise Comparison](https://www.vldb.org/pvldb/vol18/p675-chen.pdf) [VLDB 25]
11. [Athena: An Effective Learning-based Framework for Query Optimizer Performance Improvement](https://dl.acm.org/doi/abs/10.1145/3725395) [SIGMOD 25]
12. [PAR2QO: Parametric Penalty-Aware Robust Query Optimization](https://www.vldb.org/pvldb/vol18/p4532-xiu.pdf) [VLDB 25]
13. [Eraser: Eliminating Performance Regression on Learned Query Optimizer](https://bolinding.github.io/papers/vldb24eraser.pdf) [VLDB 24]
14. [AutoSteer: Learned Query Optimization for Any SQL Database](https://db.in.tum.de/~anneser/autosteer-paper.pdf) [VLDB 24]
15.  [Modeling Shifting Workloads for Learned Database Systems](https://dl.acm.org/doi/10.1145/3639293) [SIGMOD 24]
16.  [Stage: Query Execution Time Prediction in Amazon Redshift](https://dl.acm.org/doi/pdf/10.1145/3626246.3653391) [SIGMOD 24]
17. [Roq: Robust Query Optimization Based on a Risk-aware Learned Cost Model](https://arxiv.org/pdf/2401.15210) [arXiv 24]
18. [RobOpt: A Tool for Robust Workload Optimization Based on Uncertainty-Aware Machine Learning](https://dl.acm.org/doi/abs/10.1145/3626246.3654755) [SIGMOD 24]
19. [Towards Exploratory Query Optimization for Template-based SQL Workloads](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10597755) [ICDE 24]
20. [LEON: A New Framework for ML-Aided Query Optimization](https://www.vldb.org/pvldb/vol16/p2261-chen.pdf) [VLDB 23]
21. [LOGER: A Learned Optimizer towards Generating Efficient and Robust Query Execution Plans](https://www.vldb.org/pvldb/vol16/p1777-gao.pdf) [VLDB 23]
22. [Kepler: Robust Learning for Parametric Query Optimization](https://dl.acm.org/doi/pdf/10.1145/3588963) [SIGMOD 23]
23. [FOSS: A Self-Learned Doctor for Query Optimizer](https://arxiv.org/pdf/2312.06357) [ICDE 23]
24. [Leveraging Query Logs and Machine Learning for Parametric Query Optimization](https://dl.acm.org/doi/pdf/10.14778/3494124.3494126) [VLDB 22]

### Training Data
1. [Generating adversarial SQL queries for evaluating cardinality estimators](https://link.springer.com/article/10.1007/s00778-026-00967-7) [VLDBJ 26]
2. [Artemis: A Customizable Workload Generation Toolkit for Benchmarking Cardinality Estimation](https://ieeexplore.ieee.org/iel8/11112833/11112834/11113146.pdf) [ICDE 25]
3. [Towards a Unified Query Plan Representation](https://arxiv.org/pdf/2408.07857) [ICDE 25]
4. [SQLStorm: Taking Database Benchmarking into the LLM Era](https://www.vldb.org/pvldb/vol18/p4144-schmidt.pdf) [VLDB 25]
5. [The Accuracy of Cardinality Estimators: Unraveling the Evaluation Result Conundrum](https://www.vldb.org/pvldb/vol18/p3744-rashedi.pdf) [VLDB 25]
6. [Hit the Gym: Accelerating Query Execution to Efficiently Bootstrap Behavior Models for Self-Driving Database Management Systems](https://www.vldb.org/pvldb/vol17/p3680-lim.pdf) [VLDB 24] [![](https://img.shields.io/github/stars/lmwnshn/boot?style=social&label=Code+Stars)](https://github.com/lmwnshn/boot)
7. [LearnedSQLGen: Constraint-aware SQL Generation using Reinforcement Learning](https://dbgroup.cs.tsinghua.edu.cn/ligl/papers/sigmod2022-sqlgen.pdf) [SIGMOD 22]
8. [DSB: a decision support benchmark for workload-driven and traditional database systems](https://dl.acm.org/doi/10.14778/3484224.3484234) [VLDB 21]
9. [Expand your training limits! generating training data for ml-based data management](https://itu.dk/~joqu/assets/publications/sigmod21c.pdf) [VLDB 21]

### Survey
1. [Are Learned DBMS Components Robust to Workload Drift]() [SIGMOD 26]
2. [Can Large Language Models Be Query Optimizer for Relational Databases?]() [SIGMOD 26]
3. [What Drives Learned Optimizer Performance? A Systematic Evaluation](https://openproceedings.org/2026/conf/edbt/paper-221.pdf) [EDBT 26]
4. [NeurBench: Benchmarking Learned Database Components with Data and Workload Drift Modeling](https://arxiv.org/pdf/2503.13822) [arXiv 25]
5. [Machine Unlearning in Learned Databases: An Experimental Analysis](https://arxiv.org/pdf/2311.17276) [SIGMOD 24]
6. [Learned Query Optimizer: What is New and What is Next](https://bolinding.github.io/papers/sigmod24learnedqo.pdf) [SIGMOD 24]

### Cardinality Estimation

#### Survey
1. [How Good Are Learned Cardinality Estimators, Really? A Comprehensive Experimental Study: [Experiments & Analysis]](https://dl.acm.org/doi/pdf/10.1145/3856352) [PACMMOD 26]
2. [Metis: Workload-Aware Multi-Dimensional Histograms for Cardinality Estimation](https://www.vldb.org/pvldb/vol20/p122-huang.pdf) [VLDB 27]
3. [CUBE: A Cardinality Estimator Based on Neural CDF](https://arxiv.org/pdf/2512.09622) [arXiv 26]
4.  [A Practical Theory of Generalization in Selectivity Learning](https://arxiv.org/pdf/2409.07014) [VLDB 25]
5. [Cardinality Estimation of LIKE Predicate Queries using Deep Learning](https://dl.acm.org/doi/pdf/10.1145/3709670) [SIGMOD 25]
6. [Grid-AR: A Grid–based Booster for Learned Cardinality Estimation and Range Joins](https://arxiv.org/pdf/2410.07895) [arXiv 25]
7. [Updateable Data-Driven Cardinality Estimator with Bounded Q-error](https://arxiv.org/pdf/2408.17209) [arXiv 25]
8. [SPACE: Cardinality Estimation for Path Queries Using Cardinality-Aware Sequence-based Learning](https://dl.acm.org/doi/pdf/10.1145/3725355) [SIGMOD 25]
9. [Data-Agnostic Cardinality Learning from Imperfect Workloads](https://www.arxiv.org/pdf/2506.16007#page=10.34) [VLDB 25]
10. [A Lightweight Learned Cardinality Estimation Model](https://ieeexplore.ieee.org/abstract/document/11086506) [TKDE 25]
11. [A Unified Model for Cardinality Estimation by Learning from Data and Queries via Sum-Product Networks](https://arxiv.org/pdf/2505.08318) [arXiv 25]  [![](https://img.shields.io/github/stars/rucjrliu/QSPN_code?style=social&label=Code+Stars)](https://github.com/rucjrliu/QSPN_code)
12. [PRICE: A Pretrained Model for Cross-Database Cardinality Estimation](https://www.vldb.org/pvldb/vol18/p637-zhu.pdf) [VLDB 25]
13. [PLM4NDV：Minimizing Data Access for Number of Distinct Values Estimation with Pre-trained Language Models](https://arxiv.org/pdf/2504.00608) [SIGMOD 25]
14. [ZeroCard: Cardinality Estimation with Zero Dependence onTarget Databases-No Data, No Query, No Retraining](https://arxiv.org/pdf/2510.07983) [arXiv 25]
15. [Asm: Harmonizing autoregressive model, sampling, and multi-dimensional statistics merging for cardinality estimation](https://dl.acm.org/doi/pdf/10.1145/3639300) [SIGMOD 24]
16. [Adding Domain Knowledge to Query-Driven Learned Databases](https://arxiv.org/pdf/2312.01025) [arXiv 24]
17. [Sample-Efficient Cardinality Estimation Using Geometric Deep Learning](https://dl.acm.org/doi/10.14778/3636218.3636229) [VLDB 24]
18. [LPLM: A Neural Language Model for Cardinality Estimation of LIKE-Queries](https://dl.acm.org/doi/pdf/10.1145/3639309) [SIGMOD 24]
19. [Speeding Up End-to-end Query Execution via Learning-based Progressive Cardinality Estimation](https://www4.comp.polyu.edu.hk/~csmlyiu/conf/SIGMOD23_LPCE.pdf) [SIGMOD 23] [![](https://img.shields.io/github/stars/Eilowangfang/LPCE?style=social&label=Code+Stars)](https://github.com/Eilowangfang/LPCE)
20. [Robust Query Driven Cardinality Estimation under Changing Workloads](https://www.vldb.org/pvldb/vol16/p1520-negi.pdf)[[VLDB 23](https://github.com/learnedsystems/CEB)]
21. [Enhanced Featurization of Queries with Mixed Combinations of Predicates for ML-based Cardinality Estimation](https://openproceedings.org/2023/conf/edbt/paper-1.pdf) [EDBT 23]
22. [AutoCE: An Accurate and Efficient Model Advisor for Learned Cardinality Estimation](https://dbgroup.cs.tsinghua.edu.cn/ligl/papers/AutoCE_camera_ready_ICDE2023.pdf) [ICDE 23]
23. [Cardinality estimation using normalizing flow](https://link.springer.com/article/10.1007/s00778-023-00808-x) [VLDBJ 23]
24. [CEDA: Learned Cardinality Estimation with Domain Adaptation](https://dl.acm.org/doi/abs/10.14778/3611540.3611589) [VLDB 23]
25. [ALECE: An Attention-based Learned Cardinality Estimator for SPJ Queries on Dynamic Workloads](https://dl.acm.org/doi/pdf/10.14778/3626292.3626302) [VLDB 23] [![](https://img.shields.io/github/stars/pfl-cs/ALECE?style=social&label=Code+Stars)](https://github.com/pfl-cs/ALECE)
26. [Learned cardinality estimation: A design space exploration and a comparative evaluation](https://dbgroup.cs.tsinghua.edu.cn/ligl/papers/vldb22-card-exp.pdf) [VLDB 22]
27. [Learned Cardinality Estimation: An In-depth Study](https://dl.acm.org/doi/10.1145/3514221.3526154) [SIGMOD 22] [![](https://img.shields.io/github/stars/postechdblab/learned-cardinality-estimation?style=social&label=Code+Stars)](https://github.com/postechdblab/learned-cardinality-estimation?tab=readme-ov-file)
28. [Warper: Efficiently Adapting Learned Cardinality Estimators to Data and Workload Drifts](https://yao.lu/warper.pdf) [SIGMOD 22]
29. [Selectivity Functions of Range Queries are Learnable](https://dl.acm.org/doi/pdf/10.1145/3514221.3517896)[SIGMOD 22] [![](https://img.shields.io/github/stars/huxiao2010/Selectivity?style=social&label=Code+Stars)](https://github.com/huxiao2010/Selectivity)
30. [Pre-training Summarization Models of Structured Datasets for Cardinality Estimation](http://yao.lu/iris.pdf) [VLDB 22] [![](https://img.shields.io/github/stars/tjluyao/iris_demo?style=social&label=Code+Stars)]( https://github.com/tjluyao/iris_demo)
31. [FACE: a normalizing flow based cardinality estimator](https://dbgroup.cs.tsinghua.edu.cn/ligl/papers/vldb22-flow-card.pdf) [VLDB 22]  [![](https://img.shields.io/github/stars/for0nething/FACE-A-Normalizing-Flow-based-Cardinality-Estimator?style=social&label=Code+Stars)](https://github.com/for0nething/FACE-A-Normalizing-Flow-based-Cardinality-Estimator/)
32. [FactorJoin: A New Cardinality Estimation Framework for Join Queries](https://arxiv.org/pdf/2212.05526.pdf) [SIGMOD 22]
33. [Are We Ready For Learned Cardinality Estimation?](https://arxiv.org/pdf/2012.06743.pdf) [VLDB 21]
34. [Cardinality Estimation in DBMS: A Comprehensive Benchmark Evaluation](https://kai-zeng.github.io/papers/benchmark_vldb_2021.pdf) [VLDB 21]
35. [Flow-Loss: Learning Cardinality Estimates That Matter](https://people.csail.mit.edu/tatbul/publications/flowloss_vldb21.pdf) [VLDB 21]
36. [NeuroCard: One Cardinality Estimator for All Tables](https://vldb.org/VLDB/vol14/p61-yang.pdf) [VLDB 21]  [![](https://img.shields.io/github/stars/neurocard/neurocard?style=social&label=Code+Stars)](https://github.com/neurocard/neurocard)
37. [FLAT: Fast, Lightweight and Accurate Method for Cardinality Estimation](http://www.vldb.org/VLDB/vol14/p1489-zhu.pdf) [VLDB 21]
38. [BayesCard: Revitalizing Bayesian Frameworks for Cardinality Estimation](https://arxiv.org/pdf/2012.14743.pdf) [arXiv 21] [![](https://img.shields.io/github/stars/wuziniu/BayesCard?style=social&label=Code+Stars)](https://github.com/wuziniu/BayesCard)
39. [Glue: Adaptively Merging Single Table Cardinality to Estimate Join Query Size](https://arxiv.org/pdf/2112.03458.pdf)  [arXiv 21]
40. [Fauce: fast and accurate deep ensembles with uncertainty for cardinality estimation](http://vldb.org/pvldb/vol14/p1950-liu.pdf) [VLDB 21]
41. [A Unified Deep Model of Learning from both Data and Queries for Cardinality Estimation](https://arxiv.org/pdf/2107.12295.pdf) [SIGMOD 21]  [![](https://img.shields.io/github/stars/pagegitss/UAE?style=social&label=Code+Stars)](https://github.com/pagegitss/UAE)
42. [Deep learning models for selectivity estimation of multiattribute queries](https://dl.acm.org/doi/abs/10.1145/3318464.3389741) [SIGMOD 20]
43. [QuickSel: Quick Selectivity Learning with Mixture Models](https://arxiv.org/pdf/1812.10568.pdf) [SIGMOD 20]  [![](https://img.shields.io/github/stars/illinoisdata/quicksel?style=social&label=Code+Stars)](https://github.com/illinoisdata/quicksel)
44. [DeepDB: Learn from Data, not from Queries!](https://dl.acm.org/doi/pdf/10.14778/3384345.3384349) [VLDB 20] [![](https://img.shields.io/github/stars/DataManagementLab/deepdb-public?style=social&label=Code+Stars)](https://github.com/DataManagementLab/deepdb-public)
45. [Selectivity estimation for range predicates using lightweight models](http://www.vldb.org/pvldb/vol12/p1044-dutt.pdf) [VLDB 19]
46. [An End-to-End Learning-based Cost Estimator](http://www.vldb.org/VLDB/vol13/p307-sun.pdf) [VLDB 19] [![](https://img.shields.io/github/stars/greatji/Learning-based-cost-estimator?style=social&label=Code+Stars)](https://github.com/greatji/Learning-based-cost-estimator)
47. [Deep Unsupervised Cardinality Estimation](http://www.vldb.org/VLDB/vol13/p279-yang.pdf) [VLDB 19] [![](https://img.shields.io/github/stars/naru-project/naru?style=social&label=Code+Stars)](https://github.com/naru-project/naru)
48. [Towards a Learning Optimizer for Shared Clouds](https://www.vldb.org/pvldb/vol12/p210-wu.pdf) [VLDB 18]
49. [Cardinality Estimation: An Experimental Survey](https://www.vldb.org/VLDB/vol11/p499-harmouch.pdf) [VLDB 17]
50. [Self-tuning, gpu-accelerated kernel density models for multidimensional selectivity estimation](https://dl.acm.org/doi/10.1145/2723372.2749438) [SIGMOD 15]
51. [Learned Cardinalities: Estimating Correlated Joins with Deep Learning](https://arxiv.org/pdf/1809.00677.pdf) [CIDR 2019]
### Plan Hints
1. [FASTgres: Making Learned Query Optimizer Hinting Effective](https://www.vldb.org/pvldb/vol16/p3310-habich.pdf) [VLDB 23]
2. [COOOL: A Learning-To-Rank Approach for SQL Hint Recommendations](https://arxiv.org/pdf/2304.04407) [VLDB 23] [![](https://img.shields.io/github/stars/xianghongxu/COOOL?style=social&label=Code+Stars)](https://github.com/xianghongxu/COOOL)
3. [Bao: Making Learned Query Optimization Practical](https://dl.acm.org/doi/pdf/10.1145/3448016.3452838) [SIGMOD 21]

### Cost Model
1. [Query Performance Tuning with Optimal Exploration of Optimizer Cost Model Parameter Space]() [SIGMOD 27]
2. [Adaptive Ensemble Indexing for Temporal Information Retrieval via Learned Cost Models]() [SIGMOD 27]
3. [Lero: applying learning-to-rank in query optimizer](https://link.springer.com/article/10.1007/s00778-024-00850-3) [VLDBJ 24]
4. [DACE: A Database-Agnostic Cost Estimator](https://zheng-kai.com/paper/icde_2024_liang.pdf) [ICDE 24]
5. [Lero: A Learning-to-Rank Qery Optimizer](https://www.vldb.org/pvldb/vol16/p1466-zhu.pdf) [VLDB 23]
6. [A Resource-Aware Deep Cost Model for Big Data Query Processing](https://ieeexplore.ieee.org/document/9835426/) [ICDE 22]
7. [Zero-Shot Cost Models for Out-of-the-box Learned Cost Prediction](https://www.vldb.org/pvldb/vol15/p2361-hilprecht.pdf) [VLDB 22]
8. [Cost-based or Learning-based? A Hybrid Query Optimizer for Query Plan Selection](https://www.vldb.org/pvldb/vol15/p3924-li.pdf) [VLDB 22]  [![](https://img.shields.io/github/stars/yxfish13/HyperQO?style=social&label=Code+Stars)](https://github.com/yxfish13/HyperQO)
9. [Efficient Deep Learning Pipelines for Accurate Cost Estimations Over Large Scale Query Workload](https://dl.acm.org/doi/10.1145/3448016.3457546) [SIGMOD 21]

#### Survey
1. [How Good are Learned Cost Models, Really? Insights from Query Optimization Tasks](https://arxiv.org/pdf/2502.01229) [SIGMOD 25]
2. [Learned Cost Models for Query Optimization: From Batch to Streaming Systems](https://www.vldb.org/pvldb/vol18/p5482-li.pdf) [VLDB 25 Tutorial]

### SQL Embedding

1. [A Comparative Study and Component Analysis of Query Plan Representation Techniques in ML4DB Studies](https://www.vldb.org/pvldb/vol17/p823-zhao.pdf) [VLDB 24]
2. [PreQR: Pre-training Representation for SQL Understanding](https://dl.acm.org/doi/abs/10.1145/3514221.3517878) [SIGMOD 22]
3. [QueryFormer: A Tree Transformer Model for Query Plan Representation](https://www.vldb.org/pvldb/vol15/p1658-zhao.pdf) [VLDB 22]

### Join Order

1. [Reinforcement Learning with Tree-LSTM for Join Order Selection](https://qcai.qcri.org/ntang/pubs/icde20jos.pdf) [ICDE 20]
2. [Deep Reinforcement Learning for Join Order Enumeration](https://arxiv.org/pdf/1803.00055.pdf)[arXiv 18]
3. [Learning to Optimize Join queries With Deep Reinforcement Learning](https://arxiv.org/pdf/1808.03196.pdf) [SIGMOD 16]

### Query Rewrite

1. [Leveraging Query Optimizers to Verify the Soundness of LLM-based Query Rewrites for Real-World Workloads, and More!](https://www.vldb.org/cidrdb/papers/2026/p33-narasayya.pdf) [CIDR 26]
2. [Efficient Query Rewrite Rule Discovery via Standardized Enumeration and Learning-to-Rank](https://arxiv.org/pdf/2603.04169) [arXiv 26]
3. [LLM-R2: A Large Language Model Enhanced Rule-based Rewrite System for Boosting Query Efficiency](https://www.vldb.org/pvldb/vol18/p53-yuan.pdf) [VLDB 25]
4. [A Learned Query Rewrite System using Monte Carlo Tree Search](http://dbgroup.cs.tsinghua.edu.cn/ligl/papers/vldb22-query-rewrite.pdf) [VLDB 22] [![](https://img.shields.io/github/stars/zhouxh19/LearnedRewrite?style=social&label=Code+Stars)](https://github.com/zhouxh19/LearnedRewrite)

### End-to-end Systems
1. [Db2une: Tuning Under Pressure via Deep Learning](https://www.vldb.org/pvldb/vol17/p3855-bianchi.pdf) [VLDB 24]
2. [PilotScope: Steering Databases with Machine Learning Drivers](https://dl.acm.org/doi/pdf/10.14778/3641204.3641209) [VLDB 24]

### Text2SQL
1. [AV-SQL: Decomposing Complex Text-to-SQL Queries with Agentic Views](https://www.vldb.org/pvldb/vol20/p410-pham.pdf) [VLDB 27]
2. [GeoSQLForge: Relation-Aware Data Synthesis for Spatial Text-to-SQL](https://www.vldb.org/pvldb/vol20/p609-song.pdf) [VLDB 27]
3. [TACO: Token-Aware Context Optimization for Structured OpenStreetMap Query Generation]() [SIGMOD 27]
4. [RA-SQL: Relational Algebra as Deterministic Chain-of-Thought for Natural Language to SQL]() [SIGMOD 27]
5. [Dr. NL2SQL: Detecting and Correcting Semantic Errors in NL2SQL Translation]() [SIGMOD 27]
6. [SALUS: Automated Auditing of NL-to-SQL Benchmarks through Weak Supervision of Multi-Agent Output]() [SIGMOD 27]
7. [Reliable Answers for Recurring Questions: Boosting Text-to-SQL Accuracy with Template Constrained Decoding]() [SIGMOD 26]
8. [Demonstrating SQLBarber: Leveraging Large Language Models to Generate Customized, Constraint-aware, and Realistic SQL](https://dl.acm.org/doi/pdf/10.1145/3722212.3725101) [SIGMOD 25]
9. [Cracking SQL Barriers: An LLM-based Dialect Translation System](https://dl.acm.org/doi/pdf/10.1145/3725278) [SIGMOD 25]
10. [Natural language to sql: State of the art and open problems](https://www.vldb.org/pvldb/vol18/p5466-luo.pdf) [VLDB 25]
11. [The Dawn of Natural Language to SQL: Are We Fully Ready?](https://dbgroup.cs.tsinghua.edu.cn/ligl/papers/NL2SQL360-VLDB2024.pdf) [VLDB 24]
12. [Text-to-SQL Empowered by Large Language Models: A Benchmark Evaluation](https://www.semanticscholar.org/reader/e034b664362640cc88dfa5e2e11c0524fc7cb323) [VLDB 23]

#### Survey
1. [TACO: A Benchmark for Open-Domain Text-to-SQL with Ambiguous and Cross-Database Queries](https://www.vldb.org/pvldb/vol19/p1386-fan.pdf) [VLDB 26]
2. [A Survey of Text-to-SQL in the Era of LLMs: Where are we, and where are we going?](https://ieeexplore.ieee.org/abstract/document/11095853/) [TKDE 25]
3. [Rethinking Text-to-SQL: Dynamic Multi-turn SQL Interaction for Real-world Database Exploration](https://arxiv.org/pdf/2510.26495) [arXiv 25]

#### Safety
1. [Benchmarking Text-to-SQL under Role-Based Access Control: [Experiments & Analysis]]() [SIGMOD 27]
2. [Are Your LLM-based Text-to-SQL Models Secure? Exploring SQL Injection via Backdoor Attacks](https://arxiv.org/pdf/2503.05445) [SIGMOD 26]

## Semantic Query Optimization

### Systems

- [NOAH: A System For Analyzing Non-relational Tables With Natural Language]() [SIGMOD 27]
- [Saturn: Agentic Natural Language-Driven Tabular Data Discovery](https://www.vldb.org/pvldb/vol20/p811-wu.pdf) [VLDB 27]
- [iPDB: Optimizing SQL Queries with ML and LLM Predicates](https://arxiv.org/abs/2601.16432) [arXiv 26]
- [Sema: A High-performance System for LLM-based Semantic Query Processing](https://www.vldb.org/pvldb/vol19/p3231-zhao.pdf) [PVLDB 26]
- [Cortex AISQL: A Production SQL Engine for Unstructured Data](https://doi.org/10.1145/3788853.3803093) [SIGMOD 26]
- [SEMA-SQL: Beyond Traditional Relational Querying with Large Language Models](https://arxiv.org/abs/2604.23477) [arXiv 26]
- [OmniTQA: A Cost-Aware System for Hybrid Query Processing over Semi-Structured Data](https://arxiv.org/abs/2604.02444) [arXiv 26]
- [KEN: An Execution Engine for Unstructured Database Systems](https://www.vldb.org/pvldb/vol19/p902-kossmann.pdf) [PVLDB 26]
- [NousDB - A Fast Query Engine for Semantic Analytics](https://arxiv.org/abs/2610.28551) [arXiv 26]
- [Meta Engine - Beyond Single-Modal Analytics: A Framework for Integrating Heterogeneous LLM-Based Query Systems for Multi-Modal Data](https://arxiv.org/abs/2602.01701) [arXiv 26]
- [VectraFlow: Long-Horizon Semantic Processing over Data and Event Streams with LLMs](https://arxiv.org/abs/2604.03855) [arXiv 26]
- [Aryn - The Design of an LLM-powered Unstructured Analytics System](https://vldb.org/cidrdb/2025/the-design-of-an-llm-powered-unstructured-analytics-system.html) [CIDR 25]
- [FlockMTL - Beyond Quacking: Deep Integration of Language Models and RAG into DuckDB](https://www.vldb.org/pvldb/vol18/p5415-mhedhbi.pdf) [PVLDB 25]
- [Palimpzest: Optimizing AI-Powered Analytics with Declarative Query Processing](https://www.vldb.org/cidrdb/2025/palimpzest-optimizing-ai-powered-analytics-with-declarative-query-processing.html) [CIDR 25]
- [LOTUS - Semantic Operators and Their Optimization: Enabling LLM-Based Data Processing with Accuracy Guarantees in LOTUS](https://www.vldb.org/pvldb/vol18/p4171-patel.pdf) [PVLDB 25]
- [SABER: A SQL-Compatible Semantic Document Processing System Based on Extended Relational Algebra](https://arxiv.org/abs/2509.00277) [arXiv 25]
- [AnDB: Breaking Boundaries with an AI-Native Database for Universal Semantic Analysis](https://arxiv.org/abs/2502.13805) [arXiv 25]
- [Unify: An Unstructured Data Analytics System](https://doi.org/10.1109/ICDE65448.2025.00374) [ICDE 25]
- [Unify: A System for Unstructured Data Analytics](https://www.vldb.org/pvldb/vol18/p5287-wang.pdf) [PVLDB 25]
- [ZenDB - Querying Templatized Document Collections with Large Language Models](https://doi.org/10.1109/ICDE65448.2025.00183) [ICDE 25]
- [iDataLake: An LLM-Powered Analytics System on Data Lakes](https://dbgroup.cs.tsinghua.edu.cn/ligl/papers/iDataLake.pdf) [DEB 25]
- [DocWrangler - Steering Semantic Data Processing With DocWrangler](https://arxiv.org/abs/2504.14764) [UIST 25]
- [PalimpChat: Declarative and Interactive AI analytics](https://arxiv.org/abs/2502.03368) [SIGMOD 25]
- [DocDB: A Database for Unstructured Document Analysis](https://www.vldb.org/pvldb/vol18/p5387-chai.pdf) [PVLDB 25]
- [CPs - Continuous Prompts: LLM-Augmented Pipeline Processing over Unstructured Streams](https://arxiv.org/abs/2512.03389) [arXiv 25]
- [Palimpzest - A Declarative System for Optimizing AI Workloads](https://arxiv.org/abs/2405.14696) [arXiv 24]
- [UQE: A Query Engine for Unstructured Databases](https://proceedings.neurips.cc/paper_files/paper/2024/hash/34b3a40ec9752c1ae48fe85fef8fe8dc-Abstract-Conference.html) [NeurIPS 24]
- [ELEET: Efficient Learned Query Execution over Text and Tables](https://www.vldb.org/pvldb/vol17/p4867-urban.pdf) [PVLDB 24]
- [ThalamusDB: Approximate Query Processing on Multi-Modal Data](https://doi.org/10.1145/3654989) [SIGMOD 24]
- [SUQL: Conversational search over structured and unstructured data with large language models](https://aclanthology.org/2024.findings-naacl.283/) [NAACL 24]
- [BlendSQL: A Scalable Dialect for Unifying Hybrid Question Answering in Relational Algebra](https://aclanthology.org/2024.findings-acl.25/) [ACL 24]

### Query Optimization

- [STRETTO - The Stretto Execution Engine for Semantic Data Systems]() [SIGMOD 27]
- [CADENZA - Compiling Natural-Language Intent into Task-Specific Operator DAGs for Semantic Query Processing](https://arxiv.org/abs/2606.29151) [SIGMOD 27]
- [When RAG Meets Query Planning: Logical Query Trees for Exploratory Reasoning Problems]() [SIGMOD 27]
- [Morrila: Cost-Based Placement of Semantic Operators in Hybrid Query Plans]() [SIGMOD 27]
- [Abacus: A Cost-Based Optimizer for Semantic Operator Systems](https://www.vldb.org/pvldb/vol19/p1060-russo.pdf) [PVLDB 26]
- [Nirvana - Beyond Relational: Semantic-Aware Multi-Modal Analytics with LLM-Native Query Optimization](https://arxiv.org/abs/2511.19830) [SIGMOD 26]
- [PLOP: Cost-Based Placement of Semantic Operators in Hybrid Query Plans](https://arxiv.org/abs/2604.09944) [arXiv 26]
- [MOAR - Multi-Objective Agentic Rewrites for Unstructured Data Processing](https://www.vldb.org/pvldb/vol19/p3062-shankar.pdf) [PVLDB 26]
- [KathDB-FAO: Synthesized Query Plans in a Multimodal DBMS](https://arxiv.org/abs/2609.28761) [arXiv 26]
- [When Plans Change Answers: Formalizing Cost-Accuracy Optimization for Semantic Queries](https://arxiv.org/abs/2610.08089) [arXiv 26]
- [Larch: Learned Query Optimization for Semantic Predicates](https://arxiv.org/abs/2606.07923) [arXiv 26]
- [CADENZA in Action - Breaking the Monolith with Intent-Dependent Plan Spaces for Semantic Queries](https://arxiv.org/abs/2607.01468) [VLDB 26]
- [NL2Pipe - Bridge the Last-Mile Gap to Semantic Analytics: Compiling Natural-Language Queries into Semantic Operator Pipelines](https://arxiv.org/abs/2606.04641) [arXiv 26]
- [SemStats - Bridging the Gap: Cardinality Estimation for Semantic Queries on Unstructured Data](https://doi.org/10.1145/3802024) [SIGMOD 26]
- [Selectivity Estimation for Semantic Filters on Image Data](https://arxiv.org/abs/2606.04610) [arXiv 26]
- [QUEST: Query Optimization in Unstructured Document Analysis](https://www.vldb.org/pvldb/vol18/p4560-chai.pdf) [PVLDB 25]
- [DocETL: Agentic Query Rewriting and Evaluation for Complex Document Processing](https://www.vldb.org/pvldb/vol18/p3035-shankar.pdf) [PVLDB 25]
- [Galois - Logical and Physical Optimizations for SQL Query Execution over Large Language Models](https://doi.org/10.1145/3725411) [SIGMOD 25]

### Operators

- [Optimization of queries with user-defined predicates](https://doi.org/10.1145/320248.320249) [TODS 99]
- [Cost estimation of user-defined methods in object-relational database systems](https://dblp.org/rec/journals/sigmod/BoulosO99) [SIGMOD Record 99]
- [Bypass Processing - Optimizing disjunctive queries with expensive predicates](https://doi.org/10.1145/191843.191906) [SIGMOD 94]
- [Predicate migration: Optimizing queries with expensive predicates](https://doi.org/10.1145/170035.170078) [SIGMOD 93]
- [HoldUp - Semantic Data Processing with Holistic Data Understanding](https://www.vldb.org/pvldb/vol20/p205-sun.pdf) [VLDB 27]
- [Evergreen: Efficient Claim Verification for Semantic Aggregates](https://www.vldb.org/pvldb/vol20/p16-lee.pdf) [VLDB 27]
- [Detecting Contradictions Within and Across Documents]() [SIGMOD 27]
- [Semantic Views: Certified Reuse of LLM Labels Across Semantic Queries](https://arxiv.org/abs/2610.12768) [arXiv 26]
- [SemWeave: Semantic Common Expressions for LLM-powered Query Processing](https://dl.acm.org/doi/10.1145/3788853.3801593) [SIGMOD 26]
- [SemReuse: Certified Reuse of Cached Natural-Language Views for Semantic Operators](https://arxiv.org/abs/2610.16035) [arXiv 26]
- [OCTOPUS: Towards A Tag Model for Cross-Query Reuse in Semantic Query Processing](https://arxiv.org/abs/2610.32586) [arXiv 26]
- [JEVDB - Prune First, Decide Fast: Scalable Semantic Query Processing with JEVDB](https://arxiv.org/abs/2610.02046) [arXiv 26]
- [100x Cost & Latency Reduction: Performance Analysis of AI Query Approximation using Lightweight Proxy Models](https://arxiv.org/abs/2603.15970) [SIGMOD 26]
- [ScaleDoc: Scaling LLM-based Predicates over Large Document Collections](https://github.com/Seurgul/ScaleDoc) [SIGMOD 26]
- [Oasis - Towards Online Adaptive LLM-based Semantic Filtering](https://arxiv.org/abs/2611.24518) [arXiv 26]
- [TaskCascades - Task Cascades for Efficient Unstructured Data Processing](https://arxiv.org/abs/2601.05536) [SIGMOD 26]
- [BARGAIN - Cut Costs, Not Accuracy: LLM-Powered Data Processing with Guarantees](https://arxiv.org/abs/2509.02896) [SIGMOD 26]
- [SUPG-IT and GAMCAL - Streaming Model Cascades for Semantic SQL](https://arxiv.org/abs/2604.00660) [arXiv 26]
- [CSV - Beyond Linear LLM Invocation: An Efficient and Effective Semantic Filter Paradigm](https://arxiv.org/abs/2603.04799) [arXiv 26]
- [SemJoin: Semantic Join Optimization](https://arxiv.org/abs/2606.29532) [VLDB 26 Workshop]
- [FDJ - Featurized-Decomposition Join: Low-Cost Semantic Joins with Guarantees](https://www.vldb.org/pvldb/vol19/p3048-zeighami.pdf) [PVLDB 26]
- [JoinML - Accelerating Approximate Analytical Join Queries over Unstructured Data with Statistical Guarantees](https://arxiv.org/abs/2603.16153) [SIGMOD 26]
- [ListK: Semantic ORDER BY and LIMIT K with Listwise Prompting](https://arxiv.org/abs/2603.17223) [arXiv 26]
- [TBS - Efficient Semantic ORDER BY via Transitivity-Aware LLM Batch Sorting](https://arxiv.org/abs/2611.32073) [arXiv 26]
- [OLLA - LLM-Driven Online Aggregation for Unstructured Text Analytics](https://arxiv.org/abs/2603.08443) [arXiv 26]
- [Low-Latency Semantic Processing with Optimal Prompt-Level Batching](https://github.com/joycequu/prompt-level-batching) [VLDB 26 Workshop]
- [SemBaker - From Interpretation to Compilation: A Compilation-Based Execution Engine for Semantic Operator Systems](https://arxiv.org/abs/2608.06677) [arXiv 26]
- [Kalypso: Relational LLM Serving](https://arxiv.org/abs/2607.23815) [arXiv 26]
- [ReDD - Relational Deep Dive: Error-Aware Queries Over Unstructured Data](https://doi.org/10.14778/3811243.3811256) [PVLDB 26]
- [ScaleLLM: A Technique for Scalable LLM-augmented Data Systems](https://2025.sigmod.org/sigmod_demo_papers.shtml) [SIGMOD 25]
- [OPHR and GGR - Optimizing LLM Queries in Relational Data Analytics Workloads](https://proceedings.mlsys.org/paper_files/paper/2025/hash/b5dc49f44db2fadc5c4d717c57f4a424-Abstract-Conference.html) [MLSys 25]
- [Implementing Semantic Join Operators Efficiently](https://arxiv.org/abs/2510.08489) [arXiv 25]
- [Access Paths for Efficient Ordering with Large Language Models](https://arxiv.org/abs/2509.00303) [arXiv 25]
- [SIC - Semantic Integrity Constraints: Declarative Guardrails for AI-Augmented Data Processing Systems](https://www.vldb.org/pvldb/vol18/p4073-lee.pdf) [PVLDB 25]
- [ThriftLLM: On Cost-Effective Selection of Large Language Models for Classification Queries](https://www.vldb.org/pvldb/vol18/p4410-huang.pdf) [PVLDB 25]
- [FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance](https://arxiv.org/abs/2305.05176) [TMLR 24]
- [Smart: Automatically scaling down language models with accuracy guarantees for reduced processing fees](https://arxiv.org/abs/2403.13835) [arXiv 24]
- [Batchprompt: Accomplish more with less](https://proceedings.iclr.cc/paper_files/paper/2024/hash/5d8c01de2dc698c54201c1c7d0b86974-Abstract-Conference.html) [ICLR 24]
- [Batch prompting: Efficient inference with large language model apis](https://aclanthology.org/2023.emnlp-industry.74/) [EMNLP 23]
- [SUPG - Approximate selection with guarantees using proxies](https://www.vldb.org/pvldb/vol13/p1990-kang.pdf) [VLDB 20]

### Benchmarks

- [AgenticDataBench: A Comprehensive Benchmark for Data Agents](https://www.vldb.org/pvldb/vol20/p452-sun.pdf) [VLDB 27]
- [Rosetta: Scalable and Controllable Benchmark Generation for Semantic Data Processing Systems: [Experiments & Analysis]]() [SIGMOD 27]
- [SemCEB: A Cardinality Estimation Benchmark for Semantic Operators](https://arxiv.org/abs/2606.23081) [VLDB 26 Workshop]
- [Bench-U / UDABench - Unstructured Data Analysis using LLMs: A Comprehensive Benchmark](https://www.vldb.org/pvldb/vol19/p2398-deng.pdf) [PVLDB 26] [Code](https://bit-datalab.github.io/bench-u-page/)
- [LROBench - Large Language Model-Enhanced Relational Operators: Taxonomy, Benchmark, and Analysis](https://arxiv.org/abs/2603.02537) [arXiv 26]
- [SemBench: A Benchmark for Semantic Query Processing Engines](https://www.vldb.org/pvldb/vol19/p1754-trummer.pdf) [PVLDB 26] [Code](https://github.com/SemBench/SemBench/tree/main) [Web](https://sembench.github.io/SemBench/)
- [Same Query, Different Answer: Run-to-Run Variance in Semantic Query Processing](https://arxiv.org/abs/2610.13823) [arXiv 26]
- [Cascadeability and the Realization Gap: An Empirical Study of LLM-Powered Semantic Filtering](https://arxiv.org/abs/2611.23898) [arXiv 26]
- [HyQBench - Automating End-to-End Hybrid Query Processing: Benchmark, Solution, and Insights](https://dl.acm.org/doi/epdf/10.1145/3770855.3817487) [KDD 26]
- [FDABench: A Benchmark for Data Agents on Analytical Queries over Heterogeneous Data](https://fdabench.github.io/) [KDD 26]
- [TAG - Text2SQL is Not Enough: Unifying AI and Databases with TAG](https://www.vldb.org/cidrdb/2025/text2sql-is-not-enough-unifying-ai-and-databases-with-tag.html) [CIDR 25]
- [SWAN - Hybrid Querying Over Relational Databases and Large Language Models](https://www.vldb.org/cidrdb/2025/hybrid-querying-over-relational-databases-and-large-language-models.html) [CIDR 25]

### Agents

- [Robust Hierarchical Structures for Agentic Document Analysis]() [SIGMOD 27]
- [AgenticScholar: Agentic Data Management with Pipeline Orchestration for Scholarly Corpora](https://arxiv.org/abs/2603.13774) [SIGMOD 26]
- [AOP: Automated and Interactive LLM Pipeline Orchestration for Answering Complex Queries](https://vldb.org/cidrdb/2025/aop-automated-and-interactive-llm-pipeline-orchestration-for-answering-complex-queries.html) [CIDR 25]
- [AgenticData: An Agentic Data Analytics System for Heterogeneous Data](https://arxiv.org/abs/2508.05002) [arXiv 25]
- [Doctopus: Budget-aware Structural Table Extraction from Unstructured Documents](https://www.vldb.org/pvldb/vol18/p3695-chai.pdf) [PVLDB 25]
- [CAESURA: Language Models as Multi-Modal Query Planners](https://www.vldb.org/cidrdb/2024/caesura-language-models-as-multi-modal-query-planners.html) [CIDR 24]
- [Evaporate - Language Models Enable Simple Systems for Generating Structured Views of Heterogeneous Data Lakes](https://www.vldb.org/pvldb/vol17/p92-arora.pdf) [PVLDB 24]
- [Symphony: Towards Natural Language Query Answering over Multi-modal Data Lakes](https://vldb.org/cidrdb/2023/symphony-towards-natural-language-query-answering-over-multi-modal-data-lakes.html) [CIDR 23]
- [SEED: Domain-specific data curation with large language models](https://arxiv.org/abs/2310.00749) [arXiv 23]

### Survey

- [Semantic Data Processing with Large Language Models: A Survey](https://www.preprints.org/manuscript/202608.1168) [Preprints 26]
- [A Survey of LLM-Powered Question Answering Through the Lens of Query Processing](https://www.preprints.org/manuscript/202606.1165) [Preprints 26]

### Research Perspectives

- [NOMA - Rethinking Query Optimization for Multi-Agent Systems](https://www.vldb.org/pvldb/vol20/p46-kaoudi.pdf) [VLDB 27]
- [SPEAR - Making Prompts First-Class Citizens for Adaptive LLM Pipelines](https://www.vldb.org/cidrdb/2026/making-prompts-first-class-citizens-for-adaptive-llm-pipelines.html) [CIDR 26]
- [Deep Research is the New Analytics System: Towards Building the Runtime for AI-Driven Analytics](https://www.cidrdb.org/cidr2026/program.html) [CIDR 26]
- [Expanding the Physical Design Space of LLM Data Systems](https://www.eurecom.edu/en/publication/8925) [IEEE Data Eng. Bull. 26]
- [Databases unbound: Querying all of the world's bytes with AI](https://www.vldb.org/pvldb/vol17/p4546-madden.pdf) [PVLDB 24]
## Learned Storage and Index

### Query Processing
1. [MetaSieve: Faster Relational Deep Learning through SQL-Based Metapath Selection](https://www.vldb.org/pvldb/vol20/p636-khan.pdf) [VLDB 27]
2. [Towards Effective Orchestration of AI x DB Workloads](https://arxiv.org/pdf/2603.03772) [arXiv 26]
3. [MemQ: A Graph-Based Query Memory Prediction Framework for Effective Workload Scheduling](https://ieeexplore.ieee.org/document/11113017/) [ICDE 25]
4. [Towards Automatic and Efficient Prediction Query Processing in Analytical Database](https://ieeexplore.ieee.org/document/11112837/) [ICDE 25]
5. [LORE: Learning-based Resource Recommendation for Big Data Queries](https://ieeexplore.ieee.org/document/11113098/) [ICDE 25]
6. [BQSched: A Non-intrusive Scheduler for Batch Concurrent Queries via Reinforcement Learning](https://arxiv.org/pdf/2504.19142) [ICDE 25]

### Storage
1. [Marlin: Efficient Coordination for Autoscaling Cloud DBMS]() [SIGMOD 26]
2. [CAMAL: Optimizing LSM-trees via Active Learning](https://arxiv.org/pdf/2409.15130) [SIGMOD 25]
3. [NEXT: A New Secondary Index Framework for LSM-based Data Storage](https://dl.acm.org/doi/10.1145/3725330) [SIGMOD 25]
4. [Limousine: Blending Learned and Classical Indexes to Self-Design Larger-than-Memory Cloud Storage Engines](https://chatterjeesubarna.github.io/files/Limousine.pdf) [SIGMOD 24]
5. [Learning to Optimize LSM-trees: Towards A Reinforcement Learning based Key-Value Store for Dynamic Workloads](https://dl.acm.org/doi/pdf/10.1145/3617333) [SIGMOD 23]
6. [Cosine: A Cloud-Cost Optimized Self-Designing Key-Value Storage Engine](https://stratos.seas.harvard.edu/files/stratos/files/2022pvldb_cosine.pdf) [VLDB 22]
7. [TreeLine: An Update-In-Place Key-Value Store for Modern Storage](https://par.nsf.gov/servlets/purl/10413747) [VLDB 22] [![](https://img.shields.io/github/stars/mitdbg/treeline?style=social&label=Code+Stars)](https://github.com/mitdbg/treeline)

### Index

#### Survey
1. [Replace or Augment: Rethinking the Role of Learned Indexes in Relational Databases](https://www.vldb.org/pvldb/vol20/p1-chen.pdf) [VLDB 27]
2. [Efficient K-generalizable Learned Search]() [SIGMOD 27]
3. [Understanding Robustness Issues of Updatable Learned Indexes: [Experiments & Analysis]]() [SIGMOD 26]
4. [A New Paradigm in Tuning Learned Indexes: A Reinforcement Learning-Enhanced Approach](https://dl.acm.org/doi/10.1145/3725257) [SIGMOD 25]
5. [Can Learned Indexes be Built Efficiently? A Deep Dive into Sampling Trade-offs](https://dl.acm.org/doi/pdf/10.1145/3654919) [SIGMOD 24]
6. [Cutting Learned Index into Pieces: An In-depth Inquiry into Updatable Learned Indexes]() [ICDE 23]
7. [Tuning Hierarchical Learned Indexes on Disk and Beyond](https://dl.acm.org/doi/abs/10.1145/3514221.3520255) [SIGMOD 22]
8. [APEX: A High-Performance Learned Index on Persistent Memory](https://arxiv.org/pdf/2105.00683.pdf) [VLDB 22]
9. [FINEdex: A Fine-grained Learned Index Scheme for Scalable and Concurrent Memory Systems](http://www.vldb.org/VLDB/vol15/p321-hua.pdf) [VLDB 22]
10. [Are Updatable Learned Indexes Ready?](https://arxiv.org/pdf/2207.02900.pdf) [VLDB 22]
11. [CARMI: A Cache-Aware Learned Index with a Cost-based Construction Algorithm](https://www.vldb.org/VLDB/vol15/p2679-gao.pdf) [VLDB 22]
12. [NFL: Robust Learned Index via Distribution Transformation](https://www.vldb.org/VLDB/vol15/p2188-wu.pdf) [VLDB 22]
13. [RW-Tree: A Learned Workload-aware Framework for R-tree Construction](https://ieeexplore.ieee.org/abstract/document/9835605/) [ICDE 22]
14. [A Pluggable Learned Index Method via Sampling and Gap Insertion](https://arxiv.org/pdf/2101.00808.pdf) [arXiv 21]
15. [Updatable Learned Index with Precise Positions](https://arxiv.org/pdf/2104.05520.pdf) [VLDB 21]
16. [The next 50 years in database indexing or: the case for automatically generated index structures](https://dl.acm.org/doi/10.14778/3494124.3494136) [VLDB 21]
17. [Tsunami: A Learned Multi-dimensional Index for Correlated Data and Skewed Workloads](http://vldb.org/VLDB/vol14/p74-ding.pdf) [VLDB 21]
18. [NEIST: a Neural-Enhanced Index for Spatio-Temporal Queries](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=8861025) [TKDE 21]
19. [ALEX: An Updatable Adaptive Learned Index](https://arxiv.org/pdf/1905.08898.pdf)  [arXiv 20]
20. [The PGM-index: a fully-dynamic compressed learned index with provable worst-case bounds](http://www.vldb.org/VLDB/vol13/p1162-ferragina.pdf)  [VLDB 20]
21. [RadixSpline: a single-pass learned index](https://dl.acm.org/doi/pdf/10.1145/3401071.3401659) [aiDM 20]
22. [Why Are Learned Indexes So Effective?](http://proceedings.mlr.press/v119/ferragina20a/ferragina20a.pdf) [ICML 20]
23. [Learning Multi-dimensional Indexes](https://dl.acm.org/doi/pdf/10.1145/3318464.3380579) [SIGMOD 20]
24. [LISA: A Learned Index Structure for Spatial Data](https://dl.acm.org/doi/abs/10.1145/3318464.3389703) [SIGMOD 20]
25. [Effectively Learning Spatial Indices](https://vbn.aau.dk/ws/files/391644098/p2341_qi.pdf) [VLDB 20]
26. [The ML-Index: A Multidimensional, Learned Index for Point, Range, and Nearest-Neighbor Queries](https://dbis.informatik.uni-kl.de/files/papers/ml-index-edbt2020.pdf) [EDBT 20]
27. [FITing-Tree: A Data-aware Index Structure](https://arxiv.org/pdf/1801.10207.pdf) [SIGMOD 19]
28. [The Case for Learned Index Structures](https://dl.acm.org/doi/pdf/10.1145/3183713.3196909) [SIGMOD 18]

## Tuning and Configuration

### General Tuning

1. [WAter: A Workload-Adaptive Knob Tuning System based on Workload Compression](https://arxiv.org/pdf/2603.28809) [arXiv 26] [![](https://img.shields.io/github/stars/Wangyibo321/WAter?style=social&label=Code+Stars)](https://github.com/Wangyibo321/WAter)
2. [AGRL: An Agentic GraphRAG Framework with Reinforcement Learning for Database Configuration Debugging]() [SIGMOD 27]
3. [AgentTune: An Agent-Based Large Language Model Framework for Database Knob Tuning]() [SIGMOD 26]
4. [𝜆-Tune: Harnessing Large Language Models for Automated Database System Tuning](https://dl.acm.org/doi/pdf/10.1145/3709652) [SIGMOD 25]
5. [Rabbit: Retrieval-Augmented Generation Enables Better Automatic Database Knob Tuning]() [ICDE 25]
6. [Autotuning Systems: Techniques, Challenges, and Opportunities]() [SIGMOD 25 Tutorial]
7. [E2ETune: End-to-End Knob Tuning via Fine-tuned Generative Language Model](https://www.vldb.org/pvldb/vol18/p1466-huang.pdf#page=1.38) [VLDB 25]
8. [A-Tune-Online: Efficient and QoS-aware Online Configuration Tuning for Dynamic Workloads]() [ICDE 25]
9. [GPTuner: A Manual-Reading Database Tuning System via GPT-Guided Bayesian Optimization](https://www.vldb.org/pvldb/vol17/p1939-tang.pdf) [VLDB 24]
10. [LLMTune: Accelerate Database Knob Tuning with Large Language Models](https://arxiv.org/pdf/2404.11581) [VLDB 24]
11. [Detect, Distill and Update: Learned DB Systems Facing Out of Distribution Data](https://arxiv.org/pdf/2210.05508.pdf) [SIGMOD 23]
12. [Auto-WLM: Machine Learning Enhanced Workload Management in Amazon Redshift](https://files.zotero.net/eyJleHBpcmVzIjoxNjkzOTEzMDc2LCJoYXNoIjoiNWIzODAwNDAxNDkwNzI5NDdkMWU2OGI1MTE1MWU2YTIiLCJjb250ZW50VHlwZSI6ImFwcGxpY2F0aW9uXC9wZGYiLCJjaGFyc2V0IjoiIiwiZmlsZW5hbWUiOiJHYXVyYXYgU2F4ZW5hIGV0IGFsLiAtIDIwMjMgLSBBdXRvLVdMTSBNYWNoaW5lIExlYXJuaW5nIEVuaGFuY2VkIFdvcmtsb2FkIE1hbmFnLnBkZiJ9/09cfdb42a31ac864d182519dccc997cd40c0900c8c9d0e8b41043b8629ebd58b/Gaurav%20Saxena%20et%20al.%20-%202023%20-%20Auto-WLM%20Machine%20Learning%20Enhanced%20Workload%20Manag.pdf) [SIGMOD 23]
13. [Deploying a Steered Query Optimizer in Production at Microsoft](https://arxiv.org/pdf/2210.13625.pdf) [SIGMOD 22]
14. [Automatic Database Management System Tuning Through Large-scale Machine Learning](https://www.cs.cmu.edu/~ggordon/van-aken-etal-parameters.pdf) [SIGMOD 17]
### Index Tuning
1. [HIRE: A Hybrid Learned Index for Robust and Efficient Performance under Mixed Workloads](https://arxiv.org/pdf/2511.21307) [SIGMOD 26]
2. [Esc: An Early-Stopping Checker for Budget-aware Index Tuning](https://www.vldb.org/pvldb/vol18/p1278-wu.pdf) [VLDB 25]
3. [IA2: Leveraging Instance-Aware Index Advisor with Reinforcement Learning for Diverse Workloads](https://dl.acm.org/doi/10.1145/3642970.3655839) [EuroMLSys 24]
4. [Leveraging Dynamic and Heterogeneous Workload Knowledge to Boost the Performance of Index Advisors](https://dl.acm.org/doi/10.14778/3654621.3654631) [PVLDB 24]
5. [Refactoring Index Tuning Process with Benefit Estimation](https://dl.acm.org/doi/10.14778/3654621.3654622) [PVLDB 24]
6. [Breaking It Down: An In-Depth Study of Index Advisors](https://dl.acm.org/doi/10.14778/3675034.3675035) [PVLDB 24]
7. [TRAP: Tailored Robustness Assessment for Index Advisors via Adversarial Perturbation](https://ieeexplore.ieee.org/document/10597867) [ICDE 24]
8. [Automatic Database Index Tuning: A Survey](https://ieeexplore.ieee.org/document/10582533) [TKDE 24]
9. [Robustness of Updatable Learning-based Index Advisors against Poisoning Attack](https://dl.acm.org/doi/10.1145/3639265) [SIGMOD 24]
10. [Wii: Dynamic Budget Reallocation In Index Tuning](https://dl.acm.org/doi/10.1145/3654985) [SIGMOD 24]
11. [Wred: Workload Reduction for Scalable Index Tuning](https://dl.acm.org/doi/10.1145/3639305) [SIGMOD 24]
12. [ML-Powered Index Tuning: An Overview of Recent Progress and Open Challenges](https://dl.acm.org/doi/10.1145/3641832.3641836) [SIGMOD 24]
13. [Learned Index Benefits: Machine Learning Based Index Performance Estimation](https://www.vldb.org/pvldb/vol15/p3950-shi.pdf) [VLDB 23] [![](https://img.shields.io/github/stars/JC-Shi/Learned-Index-Benefits?style=social&label=Code+Stars)](https://github.com/JC-Shi/Learned-Index-Benefits)
14. [No DBA? No Regret! Multi-Armed Bandits for Index Tuning of Analytical and HTAP Workloads With Provable Guarantees](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10113193) [TKDE 23]
15. [AutoIndex: An Incremental Index Management System for Dynamic Workloads](https://dbgroup.cs.tsinghua.edu.cn/ligl/papers/icde2022-autoindex.pdf) [ICDE 22]
16. [SWIRL: Selection of Workload-aware Indexes using Reinforcement Learning ](https://openproceedings.org/2022/conf/edbt/paper-37.pdf) [EDBT 22]
17. [Indexer++: Workload-Aware Online Index Tuning with Transformers and Reinforcement Learning](https://dl.acm.org/doi/abs/10.1145/3477314.3507691) [SAC 22]
18. [Budget-aware Index Tuning with Reinforcement Learning ](https://www.microsoft.com/en-us/research/uploads/prod/2022/06/mcts-full.pdf) [SIGMOD 22]
19. [ISUM: Efficiently Compressing Large and Complex Workloads for Scalable Index Tuning](https://dl.acm.org/doi/10.1145/3514221.3526152) [SIGMOD 22]
20. [DISTILL: low-overhead data-driven techniques for filtering and costing indexes for scalable index tuning](https://www.microsoft.com/en-us/research/uploads/prod/2022/06/DISTILL.pdf) [VLDB 22]
21. [HMAB: Self-Driving Hierarchy of Bandits for Integrated Physical Database Design Tuning](https://www.vldb.org/pvldb/vol16/p216-perera.pdf) [VLDB 22]  [![](https://img.shields.io/github/stars/malingaperera/HMAB?style=social&label=Code+Stars)](https://github.com/malingaperera/HMAB)
22. [SmartIndex: An Index Advisor with Learned Cost Estimator](https://dl.acm.org/doi/abs/10.1145/3511808.3557163) [CIKM 22]
23. [DBA bandits: Self-driving index tuning under ad-hoc, analytical workloads with safety guarantees ](https://arxiv.org/pdf/2010.09208) [ICDE 21]
24. [Index selection for NoSQL database with deep reinforcement learning](https://www.sciencedirect.com/science/article/pii/S0020025521000049) [Information Sciences 21]
25. [MANTIS: Multiple Type and Attribute Index Selection using Deep Reinforcement Learning](https://dl.acm.org/doi/10.1145/3472163.3472176) [IDEAS 21]
26. [Online Index Selection Using Deep Reinforcement Learning for a Cluster Database](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=9094124) [ICDEW 20]
27. [SMARTIX: A database indexing agent based on reinforcement learning](https://link.springer.com/article/10.1007/s10489-020-01674-8) [Applied Intelligence 20]
28.  [Magic mirror in my hand, which is the best in the land? An Experimental Evaluation of Index Selection Algorithms](http://www.vldb.org/VLDB/vol13/p2382-kossmann.pdf) [VLDB 20]  [![](https://img.shields.io/github/stars/hyrise/index_selection_evaluation?style=social&label=Code+Stars)](https://github.com/hyrise/index_selection_evaluation/tree/rl_index_selection)
29. [An Index Advisor Using Deep Reinforcement Learning](https://baozhifeng.net/papers/cikm20-IndexRec.pdf) [CIKM 20]
30. [Automated Database Indexing Using Model-Free Reinforcement Learning](https://icaps20subpages.icaps-conference.org/wp-content/uploads/2020/10/SPARK-2020_paper_4.pdf) [ICAPS 20]
31. [AI Meets AI: Leveraging Query Executions to Improve Index Recommendations](https://pages.cs.wisc.edu/~wentaowu/papers/sigmod19-auto-indexing.pdf) [SIGMOD 19]
32. [The Case for Automatic Database Administration using Deep Reinforcement Learning](https://arxiv.org/abs/1801.05643) [arXiv 18]

### Survey

1. [Is Large Language Model Good at Database Knob Tuning? A Comprehensive Experimental Evaluation](https://arxiv.org/pdf/2408.02213) [arXiv 24]
## Database System Safety
1. [SQLGOVERNOR: An LLM-Powered Framework for SQL Lifecycle Governance](https://www.vldb.org/pvldb/vol20/p424-jiang.pdf) [VLDB 27]
2. [Automated Database Testing via LLM-Synthesized SQL Features]() [SIGMOD 27]
3. [Learned Root-Cause SQL Prioritization and Diagnosis for Complex Database Performance Issues]() [SIGMOD 26]
4. [DBAIOps: DBAIOps: A Reasoning LLM-Enhanced Database Operation and Maintenance System using Knowledge Graphs](https://www.vldb.org/pvldb/vol19/p1319-zhou.pdf) [VLDB 26]
5. [Vul-RAG: Enhancing LLM-based Vulnerability Detection via Knowledge-level RAG](https://arxiv.org/pdf/2406.11147) [arXiv 25]
6. [Automatic Database Configuration Debugging using Retrieval-Augmented Language Models](https://dl.acm.org/doi/pdf/10.1145/3709663) [SIGMOD 25]
7. [Andromeda: Debugging Database Performance Issues with Retrieval-Augmented Large Language Models](https://dl.acm.org/doi/pdf/10.1145/3722212.3725080) [SIGMOD 25]
8. [D-Bot: Database Diagnosis System using Large Language Models](https://dbgroup.cs.tsinghua.edu.cn/ligl/papers/dbot_vldb_camera_ready_v1.pdf) [VLDB 24]

## LLM Infrastructure
1. [VERSE: Improving Tabular Data Tasks with Versatile Schema Description Encoding Based on LLM](https://www.vldb.org/pvldb/vol20/p136-cui.pdf) [VLDB 27]
2. [Towards Universal Tabular Embeddings: A Benchmark Across Data Tasks](https://www.vldb.org/pvldb/vol20/p229-vogel.pdf) [VLDB 27]
3. [Drift Contracts for Stochastic Graph Views Extracted by LLMs](https://www.vldb.org/pvldb/vol20/p594-wang.pdf) [VLDB 27]
4. [EIDOS: Latent-Space Predictive Learning for Time-Series Foundation Models](https://www.vldb.org/pvldb/vol20/p720-zhou.pdf) [VLDB 27]
5. [Chameleon: a Heterogeneous and Disaggregated Accelerator System for Retrieval-Augmented Language Models](https://www.vldb.org/pvldb/vol18/p42-jiang.pdf) [VLDB 25]
6. [Large Language Model-Based Agents for Software Engineering: A Survey](https://arxiv.org/pdf/2409.02977) [arXiv 25]
7. [Evaluating Instruction-Tuned Large Language Models on Code Comprehension and Generation](https://arxiv.org/pdf/2308.01240) [arXiv 25]
8. [Data+AI: LLM4Data and Data4LLM](https://dl.acm.org/doi/pdf/10.1145/3722212.3725641) [SIGMOD 25 Tutorial]
9. [A Survey of LLM × DATA](https://arxiv.org/pdf/2505.18458) [arXiv 25]
10. [ArcheType: A Novel Framework for Open-Source Column Type Annotation using Large Language Models](https://www.vldb.org/pvldb/vol17/p2279-freire.pdf) [VLDB 24]
11. [A Survey on Large Language Models for Code Generation](https://arxiv.org/pdf/2406.00515) [arXiv 24]
12. [Fuzz4All: Universal Fuzzing with Large Language Models](https://arxiv.org/pdf/2308.04748) [ICSE 24]
13. [LLM-PBE: Assessing Data Privacy in Large Language Models](https://www.vldb.org/pvldb/vol17/p3318-luo.pdf) [VLDB 24]
14. [Are Large Language Models a Good Replacement of Taxonomies?](https://www.vldb.org/pvldb/vol17/p2919-sun.pdf) [VLDB 24]
15. [A survey on augmenting knowledge graphs (KGs) with large language models (LLMs): models, evaluation metrics, benchmarks, and challenges](https://link.springer.com/content/pdf/10.1007/s44163-024-00175-8.pdf) [Discover Artificial Intelligence 24]

### Infrastructure
1. [QCFuse: Query-Aware Cache Fusion via Compressed View for Efficient RAG Serving](https://www.vldb.org/pvldb/vol20/p677-ni.pdf) [VLDB 26]
2. [MTServe: Efficient Serving for Generative Recommendation Models with Hierarchical Caches](https://www.vldb.org/pvldb/vol20/p761-cheng.pdf) [VLDB 27]
3. [Buoy: Efficient and Effective Cache Replacement for Prefix Caching]() [SIGMOD 27]
4. [Update, Fast and Slow: Enabling Stall-Free Offloaded Training via Importance-aware Pipelining]() [SIGMOD 27]
5. [CatKV: Accelerating Position-Independent Caching with Context-Adaptive KV Cache Compression]() [SIGMOD 27]
6. [DynaGraph: Holistic Optimization for Latency-Critical GraphRAG Serving via Bidirectional Feedback]() [SIGMOD 27]
7. [Accelerating Cross-Model LLM Inference via Attention Map Reuse]() [SIGMOD 27]
8. [DARIC: A Position-Independent KV Cache Reuse System with Distribution-Aware Recomputation]() [SIGMOD 27]
9. [Architectural Design, Not Only Model Intelligence, Governs Multi-Agent LLM Performance]() [SIGMOD 27]
10. [Holon: Materializing Reusable Agent Computations for Efficient LLM Agent Serving]() [SIGMOD 27]
11. [EntroDelta: An Error-Bounded, Data-Free Compression Framework for Fine-Tuned Models]() [SIGMOD 27]
12. [GRACE: A Dynamic Coreset Selection Framework for Large Language Model Training Optimization]() [SIGMOD 27]
13. [StaleFlow: Staleness-Aware Data Management for Mitigating Data Skewness in Fully Disaggregated RL Post-Training]() [SIGMOD 27]
14. [TokenTune: Scalable Data Selection for Instruction Tuning via Dual-Level Utility Estimation](https://www.vldb.org/pvldb/vol20/p298-lin.pdf) [VLDB 27]
15. [HotPrefix: Hotness-Aware KV Cache Scheduling for Efficient Prefix Sharing in LLM Inference Systems](https://dl.acm.org/doi/pdf/10.1145/3749168) [SIGMOD 26]
16. [MorphingDB: A Task-Centric AI-Native DBMS for Model Management and Inference](https://dl.acm.org/doi/pdf/10.1145/3769844) [SIGMOD 26]
17. [Compass: SLO-aware Query Planner for Compound AI Serving at Scale](https://www.vldb.org/pvldb/vol19/p1921-lai.pdf) [VLDB 26]
18. [A Survey of LLM Inference Systems](https://arxiv.org/pdf/2506.21901) [arXiv 25]
19. [Flash-LLM: Enabling Cost-Effective and Highly-Efficient Large Generative Model Inference with Unstructured Sparsity](https://arxiv.org/pdf/2309.10285v1.pdf) [VLDB 24]

### Data Processing
1. [Generation Trace Lexical Expansion beyond Decoded Text for Sparse Retrieval](https://www.vldb.org/pvldb/vol20/p149-li.pdf) [VLDB 27]
2. [Multi-Table Error Correction: Opportunities and Limitations](https://www.vldb.org/pvldb/vol20/p243-ahmadi.pdf) [VLDB 27]
3. [FlowPipe: LLM-Enhanced Conditional Generative Flow Networks for Data Preparation Pipeline Construction]() [SIGMOD 27]
4. [SemDistill: Bootstrapping a Low-Latency, Low-Cost Semantic Table Annotator from Noisy LLM]() [SIGMOD 27]
5. [TEAR: Table Extraction with Attribute Recommendation from Texts via Large Language Models]() [SIGMOD 27]
6. [Selective Annotation: Certified Accuracy, Minimal Human Cost]() [SIGMOD 27]
7. [UClean: Uncertainty-Aware Data Cleaning for Machine Learning]() [SIGMOD 27]
8. [Explaining the Impact of Tabular Data Preprocessing on Learned Models]() [SIGMOD 27]
9. [ConStruM: A Structure-Guided LLM Framework for Context-Aware Schema Matching]() [SIGMOD 27]
10. [ProvQML: Efficient Provenance Capture for Machine Learning as Recursive Aggregate SQL]() [SIGMOD 27]
11. [Cost-Efficient RAG for Entity Matching with LLMs: A Blocking-based Batch Processing Framework]() [SIGMOD 27]
12. [ST-Raptor: LLM-Powered Semi-Structured Table Question Answering](https://dl.acm.org/doi/pdf/10.1145/3769829) [SIGMOD 26]
13. [Visual Template Inference for Data Extraction from Documents](https://dl.acm.org/doi/pdf/10.1145/3769840) [SIGMOD 26]
14. ["Cut Costs, Not Accuracy: LLM-Powered Data Processing with Guarantees"](https://dl.acm.org/doi/pdf/10.1145/3769776) [SIGMOD 26]

### Tuning
1. [Why Database Manuals Are Not Enough: Efficient and Reliable Configuration Tuning for DBMSs via Code-Driven LLM Agents](https://www.vldb.org/pvldb/vol19/p1358-zhang.pdf) [VLDB 26]

<a href="https://star-history.com/#Wind-Gone/awesome-ai4db-paper&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Wind-Gone/awesome-ai4db-paper&type=Date&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=Wind-Gone/awesome-ai4db-paper&type=Date" />
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=Wind-Gone/awesome-ai4db-paper&type=Date" />
  </picture>
</a>
