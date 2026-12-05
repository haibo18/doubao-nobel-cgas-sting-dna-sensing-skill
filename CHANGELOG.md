# Changelog / 变更日志

All notable changes to this project are documented here. This project follows Semantic Versioning.

## 0.1.0 - 2026-12-05 (Asia/Shanghai)

### Added / 新增

- Chinese README surveying the cGAS-STING cytosolic DNA sensing and type-I-interferon innate immunity pathway.
- English README aligned section by section with the Chinese version.
- Lean 4 open-proposition stub (`Topic.lean`, namespace `NobelDaily`, theorem closed by `sorry`).
- Lake configuration (`lakefile.toml`) and pinned Lean toolchain (`lean-toolchain`, `leanprover/lean4:v4.37.0-rc1`).
- `.gitignore` and this bilingual changelog.

- 中文 README，梳理 cGAS-STING 胞质 DNA 传感与 I 型干扰素先天免疫通路。
- 与中文逐条对齐的英文 README。
- Lean 4 开放命题 stub（`Topic.lean`，namespace `NobelDaily`，定理以 `sorry` 结束）。
- Lake 配置（`lakefile.toml`）与固定 Lean 工具链（`lean-toolchain`，`leanprover/lean4:v4.37.0-rc1`）。
- `.gitignore` 与本双语变更日志。

### Note / 说明

The `sorry` marks an open goal and is not a completed proof; the cloud runtime has no Lean toolchain or Mathlib cache, so a passing `lake build` is not guaranteed. The Nobel-track framing is a topic judgment and is not a prize prediction.

`sorry` 表示开放目标，不代表已完成证明；云端环境无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过。诺奖轨道定位是选题判断，不构成获奖预测。
