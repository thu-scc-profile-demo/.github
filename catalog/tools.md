# 工具与技能

[返回测试组织首页](https://github.com/thu-scc-profile-demo) · [开源项目](projects.md) · [赛事归档](competitions.md)

## 评测与复现工具

| 资源 | 用途和入口 |
| --- | --- |
| SuperShip | THUSCC26 GPU 推理基线的[参考计时](https://github.com/thu-scc/SuperShip/blob/main/benchmark_reference.sh)和[参考评分](https://github.com/thu-scc/SuperShip/blob/main/score_reference.sh)。运行条件见[赛题说明](https://github.com/thu-scc/SuperShip/blob/main/COMPETITION.md)。 |
| SuperJUNO | [流水线运行脚本](https://github.com/thu-scc/SuperJUNO/blob/main/scripts/run.py)执行三阶段波形重建、记录耗时，可与参考结果比对。 |
| SuperMSA | THUSCC26 基线的[查询脚本](https://github.com/thu-scc/SuperMSA/blob/main/run_queries.sh)、[冒烟测试](https://github.com/thu-scc/SuperMSA/blob/main/smoke_test.sh)和[评分脚本](https://github.com/thu-scc/SuperMSA/blob/main/score.py)。 |
| SC19 NormalModes | 历史赛题的[实验运行](https://github.com/thu-scc/SC19-NormalModes/blob/master/cluster_run.py)、[Slurm 调度](https://github.com/thu-scc/SC19-NormalModes/blob/master/slurm_run.py)、[日志解析](https://github.com/thu-scc/SC19-NormalModes/blob/master/parse_output.py)和[绘图](https://github.com/thu-scc/SC19-NormalModes/blob/master/plot_result.py)。 |
| SC20 miniVite | [构建与实验说明](https://github.com/thu-scc/SC20-miniVite/blob/master/README-SC20.md)记录 SC20 图计算基准的运行配置。 |
| SC20 MemXCT | [作业提交脚本](https://github.com/thu-scc/SC20-MemXCT/blob/master/submit.sh)和[比赛复现材料](https://github.com/thu-scc/SC20-MemXCT/tree/master/ReproducibilityChallenge)。 |
| Rast 3DMHD | [输出比对脚本](https://github.com/thu-scc/Rast-3dmhd-cpp/blob/master/diff.py)将 Fortran 和 C++ 实现的调试日志对照成 HTML。 |
| TensorFlow Benchmarks | 上游 fork 中的 [CNN 基准套件](https://github.com/thu-scc/benchmarks/tree/master/scripts/tf_cnn_benchmarks)与[分布式运行器](https://github.com/thu-scc/benchmarks/blob/master/tools/run_distributed_benchmarks.py)。 |
| CP2K 工具 | 上游 fork 中的[依赖构建工具链](https://github.com/thu-scc/cp2k/tree/tsz-6.1/tools/toolchain)和[回归测试工具](https://github.com/thu-scc/cp2k/tree/tsz-6.1/tools/regtesting)。 |
| MLPerf Inference | [运行文档与 CM 自动化框架入口](https://github.com/thu-scc/cm4mlperf-inference#readme)由上游 fork 的 README 汇总。 |

## 网站与设计技能

队伍官网仓库保留以下 13 个技能定义。它们由上游 `Leonxlnx/taste-skill` 引入，来源记录在官网仓库的[技能锁文件](https://github.com/thu-scc/homepage/blob/new-website-astro/skills-lock.json)。

| 技能 | 用途 |
| --- | --- |
| [brandkit](https://github.com/thu-scc/homepage/blob/new-website-astro/.agents/skills/brandkit/SKILL.md) | 生成品牌标志、视觉规范板和展示图。 |
| [design-taste-frontend](https://github.com/thu-scc/homepage/blob/new-website-astro/.agents/skills/design-taste-frontend/SKILL.md) | 前端页面的布局、排版与视觉设计。 |
| [design-taste-frontend-v1](https://github.com/thu-scc/homepage/blob/new-website-astro/.agents/skills/design-taste-frontend-v1/SKILL.md) | 供依赖原版设计行为的项目使用。 |
| [full-output-enforcement](https://github.com/thu-scc/homepage/blob/new-website-astro/.agents/skills/full-output-enforcement/SKILL.md) | 完整代码输出与长内容分段。 |
| [gpt-taste](https://github.com/thu-scc/homepage/blob/new-website-astro/.agents/skills/gpt-taste/SKILL.md) | 布局设计和 GSAP 动效。 |
| [high-end-visual-design](https://github.com/thu-scc/homepage/blob/new-website-astro/.agents/skills/high-end-visual-design/SKILL.md) | 界面的字体、间距、组件与动画规范。 |
| [image-to-code](https://github.com/thu-scc/homepage/blob/new-website-astro/.agents/skills/image-to-code/SKILL.md) | 根据设计图实现网页。 |
| [imagegen-frontend-mobile](https://github.com/thu-scc/homepage/blob/new-website-astro/.agents/skills/imagegen-frontend-mobile/SKILL.md) | 生成移动端界面和交互流程设计图。 |
| [imagegen-frontend-web](https://github.com/thu-scc/homepage/blob/new-website-astro/.agents/skills/imagegen-frontend-web/SKILL.md) | 生成网页各区块的视觉参考图。 |
| [industrial-brutalist-ui](https://github.com/thu-scc/homepage/blob/new-website-astro/.agents/skills/industrial-brutalist-ui/SKILL.md) | 工业风界面的网格、排版与视觉风格。 |
| [minimalist-ui](https://github.com/thu-scc/homepage/blob/new-website-astro/.agents/skills/minimalist-ui/SKILL.md) | 以排版和留白组织极简界面。 |
| [redesign-existing-projects](https://github.com/thu-scc/homepage/blob/new-website-astro/.agents/skills/redesign-existing-projects/SKILL.md) | 审视并改进已有站点或应用的界面。 |
| [stitch-design-taste](https://github.com/thu-scc/homepage/blob/new-website-astro/.agents/skills/stitch-design-taste/SKILL.md) | 为 Google Stitch 生成 `DESIGN.md` 设计规范。 |
