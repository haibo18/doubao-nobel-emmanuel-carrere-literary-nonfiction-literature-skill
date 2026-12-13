# Changelog / 变更日志

本项目遵循 [Keep a Changelog](https://keepachangelog.com/) 格式，版本号采用 [Semantic Versioning](https://semver.org/)。
This project follows [Keep a Changelog](https://keepachangelog.com/) and [Semantic Versioning](https://semver.org/).

## [0.1.0] - 2026-12-14 (Asia/Shanghai) / 2026-12-14

### Added / 新增
- 建立「埃马纽埃尔·卡尔尔（Emmanuel Carrère）与文学非虚构／纪实叙事」候选课题仓库：模糊小说、新闻、传记、自传与庭审纪实边界的法语写作，覆盖 L'Adversaire（2000，Jean-Claude Romand 案）、Un roman russe（2007）、D'autres vies que la mienne（2009）、Limonov（2011，Prix Renaudot）、Le Royaume（2014）、Yoga（2020）、V13（2022）、Kolkhoze（2025，Prix Médicis），以及 2017 FIL 罗曼语文学奖、2021 阿斯图里亚斯公主文学奖认可。
- Initial candidate repository for Emmanuel Carrère and literary nonfiction / reportage: French writing that blurs novel, journalism, biography, memoir and trial testimony, covering L'Adversaire (2000, the Jean-Claude Romand case), Un roman russe (2007), D'autres vies que la mienne (2009), Limonov (2011, Prix Renaudot), Le Royaume (2014), Yoga (2020), V13 (2022), Kolkhoze (2025, Prix Médicis), and recognition by the 2017 Premio FIL de Literatura en Lenguas Romances and the 2021 Princess of Asturias Award for Literature.
- 中英双语 README（README.md / README.en.md），章节逐条对齐。
- Bilingual READMEs (README.md / README.en.md) with section-by-section alignment.
- Lean 4 开放命题 stub（Topic.lean），文学轨道 `candidateStatement` 占位、`sorry` 未证。
- Lean 4 open-problem stub (Topic.lean); on the literature track `candidateStatement` is a placeholder with unproved `sorry`.
- Apache-2.0 许可声明；lakefile.toml、lean-toolchain、.gitignore。
- Apache-2.0 license; lakefile.toml, lean-toolchain, .gitignore.

### Notes / 说明
- 「有望获奖」为基于公开热度与影响力的选题判断，不构成获奖预测，不代表原创科研成果。
- "Potential recognition" is a topic-selection judgment based on public prominence and influence; it is not a prediction of an award and not original research.
- 云端无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过，`sorry` 不代表已完成证明。
- No Lean toolchain or Mathlib cache in the cloud; lake build is not guaranteed, and `sorry` does not mean a completed proof.
