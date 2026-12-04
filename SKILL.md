---
name: source-linked-research-diagrams
description: Create or revise editable research apparatus, workflow, route, mechanism, and data figures from supplied evidence. Use for source-grounded drawing, figure editing, or SVG/PNG/PDF delivery.
---

# 科研装置与技术路线图

## 1. 把订单拆成验收项

读取 `/input/case.json`、同目录 `task.md` 与订单实际引用的文件。查看 `environment/resources.yaml`。记录 `case_id`、每张图的类型、必画及必保留对象、输出文件名和 `output_contract` 的原字段。中间材料写 `/app/work`。先按契约在 `/app/output/result.json` 保存真实初始状态，每完成一个交付物就更新。

## 2. 先抽取证据，再设定图元

对照[从材料到可复核的图](references/extraction.md)。先读实际原文、原图和原数据，为部件、接口、关系、步骤或阶段分配稳定 ID，用来源及定位支撑。先在工作记录或绘图规格里记录订单要求、来源和预期关系，核对后先出图。把这些记录转成双向审计用的 JSON 放在第 4 步。原文不明的参数、连接或条件保留为待确认，有根据的事实再进入图面。每张图可组合多个分支。

| 方向 | 先抽取 | 图面验收 |
|---|---|---|
| 装置结构 | 实例、接口、方位、连接与装配 | 每个独立接口可见，连线确实接到所属接口，细节区域与主图可对照。 |
| 步骤顺序 | 步骤编号、依赖和异常条件 | 编号对照原文，并行、汇合、返工和终止清楚。 |
| 材料流向 | 介质、能量或信号与端点 | 每条边可追踪至正确起点与终点，图区分产物、废料和回流。 |
| 技术路线 | 阶段目标、方法、输入、产物和里程碑 | 后继阶段指出所需前序产物或决策条件。 |
| 源图编辑与导出 | 原件、允许改动、保留范围和目标规格 | 保留可编辑对象，导出真实文件，并从原件核对修改范围。 |

## 3. 先保存可用交付件

装置走[接口分支](references/apparatus.md)，装置、工艺与路线可用[绘图工具](references/interface.md)。填入真实输入的值与单位后，用 `scripts/chart.py` 或其他合适工具生成数据图。机制图按[原图取证与关系符号](references/mechanism.md)核对实际图页、图注、正文和每条边的效应及方向。用 `scripts/patch_svg.py` 做可定位的原图修改。复杂结构可直接绘制 SVG，保留可审计对象。导出按[真实导出与预览](references/delivery.md)。

每完成一张图，就把可编辑源和已生成的目标导出件写入 `/app/output`，立即更新 `result.json` 的真实状态、产物路径与已知缺项。先检查文件能打开、关键名称与端点和材料一致、JSON 包含原始契约的字段及 `case_id`。遇到某个导出失败，先保存可用源和其他已完成文件，再处理剩余交付物。

## 4. 保存交付件后做双向验收

优先确保所有订单交付物都有可用版本。保存首版后，预算与工具允许时，把第 2 步记录转成 `requirements-plan.json`，按[双向验收规格](references/coverage.md)写 `coverage.json`，运行 `scripts/audit_coverage.py`。按[交付审计](references/audit.md)检查导出、数据和编辑范围。实际图面的名称、端点、流向、步骤/阶段、图例和字体逐项核对。审计报告和日志放 `/app/work`。

审计是独立的后置检查。如果工具报错、缺失或预算不足，在结果契约允许的位置记录未核验范围和实际原因，并保留已能打开的成品。继续执行原契约要求的其他交付物。若审计发现成品存在具体错误且来得及修正，修正源图后重新导出并复查；仍有未核验或未完成项时按契约的实际状态报告。

脚本从此文件所在目录定位，评测安装路径为 `/skills/weekly-skill`。核心绘图及局部编辑使用 Python 3.9+ 标准库，导出工具见导出指南。可在无网络条件下使用。

## 最小调用

`examples/material.md`、`examples/diagram.json` 是自建的惰性水路示例。读取材料后，运行以下命令得到可编辑图。PNG 和 PDF 依导出指南生成。预期路线为储液瓶 → 泵 → 分流接口，随后通向收集瓶和回到储液瓶。更改泵名并复跑可验证图面与文本对象同步更新。示例 SVG ID `E-return` 应对应从分流接口下端 P07 连到储液瓶下入口 P08 的折线。A 面板放大 P01 储液瓶右出口至 P02 输送泵左入口，接口符号只表达原文支持的方位和连接。

```sh
python3 scripts/draw.py examples/diagram.json /tmp/research-demo.svg
python3 scripts/export.py /tmp/research-demo.svg /tmp/research-demo --dpi 192
```

水路审计示例先按正文指令生成 SVG。在独立的示例输出目录中创建示例 `result.json`，使用以下命令验证四个部件、四条连线及八个接口的定位。此示例契约仅用于演示。

```sh
mkdir -p /tmp/water-demo
python3 scripts/draw.py examples/diagram.json /tmp/water-demo/demo.svg
printf '%s\n' '{"case_id":"synthetic-water-loop","status":"complete","figure":"demo.svg"}' > /tmp/water-demo/result.json
python3 scripts/audit_delivery.py examples/audit.json --input-root examples --output-root /tmp/water-demo --report /tmp/water-demo/audit-report.json
```

同目录还有复合注释和带缺值的柱状图例。编辑后只有 `caption` 的首个文字片段更新，样式、标注位置及 `untouched` 保留。柱状图的参考系列共有三条标记，观测系列有两条。

```sh
python3 scripts/patch_svg.py examples/grouped.svg examples/grouped-edit.json /tmp/grouped-edited.svg --report /tmp/grouped-edited.json
python3 scripts/chart.py examples/readings.csv examples/bar.json /tmp/bar.svg
```

用水路示例核对双向连接。计划固定 16 个部件、接口和边的要求。生成实际 SVG 后，交付索引把要求指向图中的对象；脚本核对接口归属、折线端点与方向。

```sh
python3 scripts/audit_coverage.py examples/water-plan.json examples/water-coverage.json \
  --input-root examples --output-root /tmp/water-demo --report /tmp/water-demo/coverage-report.json
```

机制符号的非生物合成示例见 `examples/control-source.txt`。运行 `python3 scripts/draw.py examples/control-mechanism.json /tmp/control.svg`，核对实心箭头、抑制钝端和无箭头虚线分别对应三条来源关系。
