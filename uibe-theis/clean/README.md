# 清洗后数据说明

> **注意**：由于原始数据量较大（总计 33,672,484 条，部分文件达数十 GB），本目录仅摘录每个数据集的 **前 100,000 行**（不足 10 万行则保留全部），供快速预览与验证使用。完整数据请参见 `/data3/data/cluser/dialog-dataset/clean/`。

本目录存放 12 个中文对话数据集清洗后的标准化数据，每个数据集一个 JSONL 文件，每行一条样本（`schema.Sample`）。

## 存储位置

```
clean/
├── <数据集名>.jsonl        # 每个数据集一个文件，每行一条 JSON 样本
├── clean_report.json       # 各数据集清洗状态（handler、条数、错误数）
├── clean_stats.json        # 各数据集统计（task_type/语言/轮数分布/特征覆盖等）
└── README.md               # 本文件
```

各文件与规模（共 **33,672,484** 条）：

| 文件 | 样本数 | 大小 |
|------|-------:|-----:|
| `BAAI_Infinity-Instruct.jsonl` | 14,512,410 | 31G |
| `BELLE.jsonl` | 8,515,941 | 9.8G |
| `BrightMart (Xu Liang).jsonl` | 5,715,057 | 6.3G |
| `FNLP_moss.jsonl` | 2,587,364 | 14G |
| `pCLUE.jsonl` | 1,430,261 | 1.3G |
| `Toyhom.jsonl` | 792,092 | 708M |
| `Alpaca Instruction Tuning.jsonl` | 51,151 | 25M |
| `RedGPT.jsonl` | 50,000 | 187M |
| `Profile Consistency dataset for Dialog.jsonl` | 11,000 | 4.1M |
| `kdConv.jsonl` | 4,500 | 20M |
| `Thu-CoAI.jsonl` | 1,400 | 537K |
| `Deep Utterance (e-Shop).jsonl` | 1,308 | 869K |

数据模型定义见仓库根目录 `schema.py`。

## 样本结构

每行是一个 JSON 对象。`id` / `source` / `turns` / `metadata` 始终存在，其余可选字段仅在有值时出现。

```json
{
  "id": "样本唯一 id，形如 <来源标签>#<序号>",
  "source": "数据集名",
  "lang": "zh",
  "task_type": "sft",
  "system": "可选，系统/元指令（如 MOSS 的 meta_instruction）",
  "turns": [
    {"role": "user", "content": "……"},
    {"role": "assistant", "content": "……"}
  ],
  "grounding": {
    "references": ["可选，外部知识文本（RedGPT 参考文档 / kdConv 知识）"],
    "persona": {"可选，人设键值（KvPI 星座/地点/性别）": "……"}
  },
  "preference": {"chosen": "可选，偏好胜出回复", "rejected": "可选，偏好落败回复"},
  "candidates": [{"content": "可选，候选回复", "label": 1}],
  "metadata": {"来源特有字段": "如 domain / subset / split / category 等"}
}
```

### 字段说明

| 字段 | 是否必填 | 说明 |
|------|:---:|------|
| `id` | 必填 | 全局唯一标识 |
| `source` | 必填 | 数据集名称 |
| `turns` | 必填 | 对话轮列表，至少 1 轮 |
| `metadata` | 必填 | 保留原始信息的字典（可能为空 `{}`） |
| `lang` | 可选 | 语言码，如 `zh` / `en` / `zh-cn` |
| `task_type` | 可选 | `sft` / `qa` / `classification` / `retrieval` / `preference`（默认 `sft`） |
| `system` | 可选 | 系统/元指令 |
| `grounding` | 可选 | 会话级 grounding：`references`（知识文本）、`persona`（人设） |
| `preference` | 可选 | RLHF 偏好对 `chosen` / `rejected` |
| `candidates` | 可选 | 回复选择任务的候选列表，每项 `content` + 可选 `label`（1=正例，0=负例） |

### turns[] 每一轮

| 字段 | 是否必填 | 说明 |
|------|:---:|------|
| `role` | 必填 | `system` / `user` / `assistant` / `tool` |
| `content` | 必填 | 文本内容（工具调用轮可为空串） |
| `name` | 可选 | `role="tool"` 时的工具名 |
| `thought` | 可选 | 思维链 / inner thoughts（MOSS） |
| `tool_calls` | 可选 | 工具调用列表，每项 `name` + 可选 `arguments` |
| `knowledge` | 可选 | 轮级知识三元组列表，每项 `name`（实体）/ `relation` / `value`（kdConv） |

## task_type 分布

- `sft` 25,722,766 — 通用指令 / 多轮对话
- `qa` 6,850,172 — 单轮问答（Toyhom 医疗、BrightMart 百科/社区问答）
- `classification` 1,098,238 — pCLUE 分类类任务、KvPI 一致性
- `retrieval` 1,308 — Deep Utterance 回复选择

## 读取示例

```python
import json

with open("clean/Alpaca Instruction Tuning.jsonl", encoding="utf-8") as f:
    for line in f:
        sample = json.loads(line)
        for turn in sample["turns"]:
            print(turn["role"], turn["content"][:50])
```

或用数据模型往返：

```python
from schema import Sample
s = Sample.from_json(line)   # 解析并可 s.validate()
```
