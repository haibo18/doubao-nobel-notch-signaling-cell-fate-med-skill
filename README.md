# Notch 信号通路与细胞命运决定

- 日期 / date: 2026-12-12 02:20 (Asia/Shanghai)
- 学科 / field: Physiology or Medicine（生理学或医学）
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

> 诚实边界：本仓库所称「有望获奖」是基于公开研究热度与影响力的选题判断，**不构成获奖预测，也不代表原创科研成果**。云端运行环境无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`sorry` 不代表已完成证明。

## 研究背景

Notch 是一条在进化上高度保守的细胞间通讯通路，使相邻细胞在发育中各自选择不同命运。Notch 位点约 1913 年由 Thomas Hunt Morgan 果蝇实验室首次观察到，为 X 连锁显性突变，表现为翅缘出现小缺刻（notch）；Morgan 1933 年诺贝尔奖表彰的是染色体遗传理论，并非 Notch 功能本身。

分子层面的奠基工作：

- Artavanis-Tsakonas、Muskavitch、Yedvobnick（PNAS 1983, 80:1977–1981）分子克隆了果蝇 Notch 位点；Xu 与 Artavanis-Tsakonas（Cell 1985, 43:567–581）证明其产物含 EGF 样重复序列；Wharton 等（1985）与 Kidd–Kelley–Young（Mol. Cell. Biol. 1986, 6:3094–3108）报道了完整序列。
- Iva Greenwald 用 Tc1 转座子标签克隆了线虫同源基因 lin-12（Cell 1985，与 Notch 序列同期背靠背发表），并结合早期遗传工作（Greenwald 等 1983）将 lin-12 定义为二元细胞命运开关；Yochem 与 Greenwald（1988）完成线虫同源基因克隆。
- Greenwald 与 Struhl 共同提出「膜结合转录因子」模型：配体结合触发 S2（ADAM/TACE）与 S3（γ-分泌酶/presenilin）依次切割，释放 Notch 胞内段（NICD）入核，结合 CSL（Su(H)/RBP-Jκ）驱动靶基因转录。Struhl 用嵌合蛋白验证切割模型，并证明配体机械力依赖性激活；Greenwald 还鉴定出 presenilin（与阿尔茨海默病相关的膜内蛋白酶）为 Notch 核心组分。
- 侧向抑制（lateral inhibition）逻辑（Goodman、Simpson、Artavanis-Tsakonas）解释了相邻细胞如何相互抑制，从而产生间隔分布、彼此排斥的命运。
- Ellisen 等（Cell 1991）将该通路与癌症相连：NOTCH1 胞内段与 T 细胞受体β（TRB）位点易位，导致组成型 NOTCH1 激活，见于 T 细胞急性淋巴细胞白血病（T-ALL）。

认可（非诺贝尔奖）：Artavanis-Tsakonas、Greenwald、Struhl 共享 2025 年加拿大盖尔德纳国际奖（"for pioneering work on the Notch signalling pathway"）；Artavanis-Tsakonas 与 Greenwald 另获第 23 届 Wiley 生物医学奖（Notch 工作）。

## 待解命题

待形式化目标：为保守的 Notch 侧向抑制回路建立严格模型，证明梯度变化的 Delta/Jagged 配体如何经由 NICD–CSL 转录反馈环，使一对相邻细胞产生双稳态、彼此排斥的命运输出，并刻画该平衡丧失如何导致发育缺陷或组成型致癌激活。本仓库仅陈述课题，不提供证明。

## 预期贡献

形式化回路模型可厘清 Notch 产生锐利命运边界的定量条件，支持 Notch 调节疗法（如 γ-分泌酶抑制剂、配体抗体等通路调控手段）的理性设计，并将发育图案形成、成体干细胞维持与癌症情境统一到同一动力学框架。

## 局限与风险

- Notch 在不同情境下可作癌基因或抑癌基因；临床 Notch 抑制剂适应证狭窄、结果部分令人失望，脱靶毒性（肠道、免疫）限制剂量。
- 不得将 1913 年果蝇突变与 Morgan 1933 年奖项混同于 1980 年代的分子发现；通路机制解析为多实验室共同贡献。
- 本方向迄今未获诺贝尔生理学或医学奖；Gairdner/Wiley 为荣誉，非获奖预测。
- Lean 占位使用 `sorry`，云端环境无法对 Mathlib 编译。

## 关键资料 References

1. Gairdner Foundation，2025 加拿大盖尔德纳奖 Gala（Notch：Artavanis-Tsakonas、Greenwald、Struhl）：https://www.gairdner.org/resource-hub/2025-canada-gairdner-awards-gala
2. 哈佛医学院，《HMS 研究者获 2025 Gairdner 奖》（Notch；Artavanis-Tsakonas、Greenwald、Struhl；Wiley Prize）：https://hms.harvard.edu/news/harvard-medical-school-researcher-receives-prestigious-2025-gairdner-award
3. Nature Reviews Drug Discovery (2020)，《Targeting Notch in oncology: the path forward》（引 Artavanis-Tsakonas 1983 PNAS；Xu–Artavanis-Tsakonas 1985 Cell）：https://www.nature.com/articles/s41573-020-00091-3
4. Greenwald 回顾，Genetics 191:655 (2013)，《Notch and the Awesome Power of Genetics》（lin-12 1985 Cell 克隆，与 Notch 背靠背）：https://academic.oup.com/genetics/article-pdf/191/3/655/49440109/genetics0655.pdf
5. Cancer Cell (2014)，《From Fly Wings to Targeted Cancer Therapies: A Centennial for Notch Signaling》（克隆史；Ellisen 1991 NOTCH1–TRB T-ALL）：https://www.cell.com/cancer-cell/fulltext/S1535-6108(14)00082-8
6. 哥伦比亚大学 Iva Greenwald 实验室页（LIN-12/Notch 命运决定；presenilin）：https://biology.columbia.edu/content/iva-greenwald

## 仓库结构

- `README.md` — 中文摘要（本文件，与英文版逐条对齐）。
- `README.en.md` — English abstract。
- `Topic.lean` — Lean 4 开放命题占位 stub（`namespace NobelDaily`，`sorry`）。
- `lakefile.toml` — Lake 构建文件；`defaultTargets` 与 `lean_lib` 名为 `NobelDaily`。
- `lean-toolchain` — `leanprover/lean4:v4.37.0-rc1`。
- `.gitignore` — 忽略 `/.lake`、`*.olean`、`*.ilean`、`lake-manifest.json`。
- `CHANGELOG.md` — 中英双语文档变更记录（0.1.0 初始条目）。

## 许可 License

Apache-2.0。本仓库为文档与形式化学习制品，不主张原创发现，亦非获奖预测。
