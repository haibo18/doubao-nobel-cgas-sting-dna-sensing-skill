# cGAS-STING 胞质 DNA 传感与 I 型干扰素先天免疫通路：cGAS DNA 受体、cGAMP 第二信使与 STING-TBK1-IRF3 信号

- 日期（Asia/Shanghai）：2026-12-05 11:08
- 学科：生理学或医学
- 状态：Open — formal statement, NOT proved（开放命题，尚未完成证明）
- 仓库类型：诺奖前沿候选课题梳理 + Lean 4 开放命题 stub（非原创科研成果）

## 1. 研究背景

真核细胞的 DNA 通常被隔离在细胞核与线粒体中；一旦 DNA 出现在胞质，即提示病毒或细菌入侵、线粒体损伤、基因组不稳定或微核破裂等危险状态。cGAS-STING 通路是哺乳动物细胞感知胞质 DNA 并启动先天免疫的核心分子轴：环鸟苷酸-腺苷酸合成酶（cGAS，cyclic GMP-AMP synthase）直接结合胞质 DNA，以 ATP 与 GTP 为底物合成第二信使环二核苷酸 2'3'-cGAMP；cGAMP 结合并激活衔接蛋白 STING（stimulator of interferon genes）；STING 经 TBK1 磷酸化激活转录因子 IRF3，诱导 I 型干扰素及其他细胞因子，并桥接先天免疫与适应性免疫。

里程碑事实（均可追溯到下方 References）：

- 2013 年，Sun、Wu、Du、Chen 与 Chen（陈志坚实验室）在 *Science* 背靠背发表两篇论文。第一篇鉴定出 cGAS 为胞质 DNA 传感器，属于核苷酸转移酶家族；cGAS 结合 DNA 后催化 cGAMP 合成，过表达 cGAS 以 STING 依赖方式激活 IRF3 并诱导干扰素-β（Sun et al., *Science* 339:786–791, 2013, DOI 10.1126/science.1232458）。
- 同期第二篇证明，cGAMP 是多细胞动物中首个被鉴定的内源环二核苷酸第二信使；DNA 转染或 DNA 病毒感染触发细胞产生 cGAMP，cGAMP 结合 STING，导致 IRF3 激活与干扰素-β 诱导（Wu et al., *Science* 339:826–830, 2013, DOI 10.1126/science.1229963）。
- 2013 年同期多项研究（Ablasser 等、Diner 等、Gao 等）进一步揭示，内源 cGAMP 具有独特的 2'5'/3'5' 混合磷酸二酯连接化学，使其能强效激活人 STING，区别于微生物来源的环二核苷酸。
- 关键研究者与机构（截至公开资料）：Zhijian “James” Chen（陈志坚），美国得克萨斯大学西南医学中心（UT Southwestern Medical Center, Dallas, Texas）生物医学科学讲席教授、霍华德·休斯医学研究所（HHMI）研究员，2014 年当选美国国家科学院院士；Andrea Ablasser，瑞士洛桑联邦理工学院（École Polytechnique Fédérale de Lausanne, EPFL）；Glen N. Barber，美国俄亥俄州立大学（The Ohio State University）先天免疫与炎症中心。
- 前哨认可：Chen 因发现 DNA 传感酶 cGAS 及其激活先天免疫的通路获 2019 年生命科学突破奖（Breakthrough Prize in Life Sciences）；因发现 cGAS 酶及其在 DNA 刺激免疫与炎症反应中的直接作用获 2024 年拉斯克基础医学研究奖（Albert Lasker Basic Medical Research Award）；另获 2023 年 Louisa Gross Horwitz Prize；2025 年与 Barber、Ablasser 共享 Paul Ehrlich and Ludwig Darmstaedter Prize；2025 年三人共同入选 Clarivate 引文桂冠奖（生理医学），理由为“阐明 cGAS-STING 通路这一先天免疫的基本机制”。

与已获奖及已覆盖方向的区分：

- 与本仓库已覆盖的“炎症小体与焦亡”不同：cGAS-STING 是胞质 DNA 传感分支，下游经 TBK1-IRF3 诱导 I 型干扰素；炎症小体则由胞质 PAMP/DAMP 激活炎症 caspase，成熟 IL-1β/IL-18 并经 gasdermin D 成孔导致焦亡。二者是并行的两条胞质危险感知通路。
- 2011 年诺贝尔生理学或医学奖授予 Beutler、Hoffmann 与 Steinman，表彰先天免疫感知（Toll 样受体）与树突状细胞方面的贡献；cGAS-STING 是其后发展起来的胞质 DNA 传感独立子领域，本仓库不把二者混为一谈。
- Chen 实验室另一项关于线粒体抗病毒信号蛋白 MAVS 与 RNA 病毒传感的发现，不属于本课题范围；本仓库聚焦 DNA 传感的 cGAS-STING 轴。

## 2. 待解命题（开放目标）

本仓库的 Lean 4 文件仅提供一个开放命题 stub，不代表对下列科学问题已有形式化证明：

- cGAS 如何区分自身 DNA、外源 DNA 与受损自身 DNA，其在染色体/线粒体/微核 DNA 暴露下的激活阈值与免疫静默如何维持；
- cGAMP 合成、转运与降解（含多细胞动物间第二信使传播）如何被调控；
- STING 激活后如何在抗病毒防御、抗肿瘤免疫、自身免疫/自身炎症、代谢性炎症与衰老相关炎症之间取得平衡；
- 胞质 DNA 来源（病毒、细菌、损伤线粒体、基因组不稳定与微核）与下游疾病表型之间的因果链条如何定量刻画。

## 3. 预期贡献与应用场景

- 抗感染防御：理解 DNA 病毒与胞质细菌如何被识别，为疫苗佐剂与抗病毒免疫策略提供分子基础。
- 肿瘤免疫：STING 激动剂是肿瘤免疫治疗的候选方向，旨在激活先天免疫并增强适应性抗肿瘤反应；cGAS-STING 信号也参与辐射、化疗与免疫检查点治疗后的免疫原性细胞死亡。
- 自身免疫与自身炎症：cGAS-STING 过度激活与 Aicardi-Goutières 综合征类疾病、部分红斑狼疮等自身炎症/自身免疫表型相关，通路抑制是候选治疗思路。
- 衰老与炎症生物学：基因组不稳定、损伤线粒体与微核释放的 DNA 可经该通路放大衰老相关炎症，是衰老机制研究的一条线索。
- 基础免疫学：把胞质核酸感知、环二核苷酸第二信使、转录因子激活与先天—适应性免疫桥接连接为一条可定量研究的分子通路。

## 4. 局限与风险

- 本仓库是公开资料的领域梳理，“有望获奖”是基于公开研究热度、影响力与既有前哨奖项的选题判断，不构成获奖预测，也不代表原创科研结论；优先权与并行发表不做排名或裁决。
- 许多机制仍在研究中：cGAS 的 DNA 序列与长度偏好、核膜/线粒体膜对 DNA 暴露的调控、人源与鼠源通路差异、STING 激动剂在人体中的成药窗口与副作用，尚未完全定论。
- 本仓库不把任何在世学者列为确定获奖者；未检索到专门授予 cGAS-STING 方向的诺贝尔奖记录，因此不作获奖归属表述。
- 云端环境没有 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`sorry` 不代表已完成证明。
- 不臆测未核实的机构归属、年份或数据；参考文献以 References 所列原始论文与官方来源为准。

## 5. 关键资料 References

- Sun L, Wu J, Du F, Chen X, Chen ZJ. Cyclic GMP-AMP Synthase Is a Cytosolic DNA Sensor That Activates the Type I Interferon Pathway. *Science* 339(6121):786–791 (2013). DOI: 10.1126/science.1232458. https://www.science.org/doi/10.1126/science.1232458
- Wu J, Sun L, Chen X, Du F, Shi H, Chen C, Chen ZJ. Cyclic GMP-AMP Is an Endogenous Second Messenger in Innate Immune Signaling by Cytosolic DNA. *Science* 339(6121):826–830 (2013). DOI: 10.1126/science.1229963. https://www.science.org/doi/10.1126/science.1229963
- Clarivate. Clarivate Unveils Citation Laureates 2025（Physiology or Medicine: Ablasser, Barber, Chen, cGAS-STING pathway）. https://clarivate.com/news/clarivate-unveils-citation-laureates-2025/
- HHMI. Zhijian “James” Chen Receives 2024 Albert Lasker Basic Medical Research Award. https://www.hhmi.org/news/zhijian-james-chen-receives-2024-albert-lasker-basic-medical-research-award
- UT Southwestern / Simmons Cancer Center. Biochemist Zhijian ‘James’ Chen earns Lasker Award; Paul Ehrlich Prize shared with Barber and Ablasser. https://www.simmonscancercenter.org/newsroom/articles/year-2024/sept-lasker-award.html
- A billion-year-old mechanism of innate immunity uncovered. *Nature Reviews Immunology* (2021). https://www.nature.com/articles/s41577-021-00613-z

## 6. 仓库结构

- `README.md`：本中文摘要。
- `README.en.md`：与中文章节逐条对齐的英文版。
- `Topic.lean`：Lean 4 开放命题 stub（namespace `NobelDaily`，定理以 `sorry` 结束）。
- `lakefile.toml`：Lake 配置，默认目标与 lean_lib 名为 `NobelDaily`。
- `lean-toolchain`：固定工具链 `leanprover/lean4:v4.37.0-rc1`。
- `.gitignore`：忽略 `/.lake`、`*.olean`、`*.ilean`、`lake-manifest.json`、`/.lakebuild`。
- `CHANGELOG.md`：0.1.0 初始条目（中英双语）。

## 7. 许可

本仓库内容按 Apache-2.0 许可提供；Lean stub 与文档为形式化整理骨架，引用他人研究时以 References 所列原始论文为准。
