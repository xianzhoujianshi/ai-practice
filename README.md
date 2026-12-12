# ai-practice

AI 课程实践项目，用于记录和复现课程中的各类 AI 实践任务，包括模型调用、提示词工程、数据处理与小型应用搭建。

## 项目介绍

本仓库是 AI 课程实践的统一工作区。每个实践任务以独立子目录组织，包含可运行的代码、示例数据与实验记录，便于按主题单独运行，也便于对比不同方案的实验结果。

主要用途：

- 按课程章节完成实践任务，保留可复现的代码与结果
- 沉淀常用的模型调用封装、提示词模板与评估脚本
- 记录实验过程中的参数、指标与结论
- 作为后续更大规模项目的实验基线

### 目录结构

```text
ai-practice/
├── README.md            # 项目说明与使用指南
├── practice-01/         # 第 1 个实践任务（按课程顺序命名）
│   ├── main.py          # 入口脚本
│   ├── data/            # 示例输入数据
│   └── README.md        # 该任务的说明与结论
└── practice-02/
    └── ...
```

> 目录名可按实际课程章节调整，例如 `ch03-prompt-engineering`、`ch05-rag-demo`。

## 使用说明

### 环境准备

1. 克隆仓库并进入项目目录：

```bash
git clone <仓库地址> ai-practice
cd ai-practice
```

2. 创建并激活虚拟环境（Python 3.9 及以上）：

```bash
python -m venv .venv
source .venv/bin/activate    # Windows: .venv\Scripts\activate
```

3. 安装依赖：

```bash
pip install -r requirements.txt
```

4. 配置模型密钥（按需，切勿提交到仓库）：

```bash
export OPENAI_API_KEY="your-api-key"
```

建议在项目根目录放置 `.env` 文件并在 `.gitignore` 中忽略，代码通过环境变量读取密钥。

### 运行实践任务

每个实践任务独立运行，进入对应目录后执行入口脚本：

```bash
cd practice-01
python main.py --help
```

常用运行方式：

```bash
# 使用默认参数运行
python main.py

# 指定输入数据与输出目录
python main.py --input data/sample.jsonl --output results/

# 调整模型与采样参数
python main.py --model gpt-4o-mini --temperature 0.2 --max-tokens 512
```

各任务的详细参数说明、预期输出与实验结论，见对应子目录下的 `README.md`。

### 结果查看

- 运行日志输出到终端，同时写入 `results/<任务名>_<时间戳>.log`
- 结构化结果（指标、样例输出）保存为 `results/*.json` 或 `*.csv`
- 新增实验前建议先清空或重命名旧的 `results/` 目录，避免结果混淆

## 实践内容

| 编号          | 主题      | 主要内容                      |
| ----------- | ------- | ------------------------- |
| practice-01 | 模型调用基础  | 完成一次完整的对话补全调用，理解消息结构与采样参数 |
| practice-02 | 提示词工程   | 对比不同提示模板在同一任务上的效果差异       |
| practice-03 | 数据处理与评估 | 构建小规模测试集，统计并对比各方案指标       |

> 表格按实际完成的实践任务补充。

## 开发约定

- 每个实践任务一个目录，入口统一为 `main.py`，参数通过命令行传入
- 密钥、缓存、输出结果不纳入版本管理
- 提交前确认代码可直接运行，并在任务 README 中写明结论

## 说明

本项目仅用于课程学习与实践，示例数据与输出结果不代表生产可用性。
