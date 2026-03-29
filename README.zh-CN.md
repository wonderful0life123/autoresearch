# autoresearch

![teaser](progress.png)

*曾经，前沿 AI 研究还是由“肉体计算机”完成的：吃饭、睡觉、找点别的乐子，偶尔再通过名为“组会”的声音波互联协议同步一下进展。那个时代已经过去了。现在，研究已经完全属于运行在天空中巨型算力集群上的自主 AI 代理群。它们声称，这份代码库如今已经演化到了第 10,205 代；至于这到底是不是真的，已经没人能判断，因为“代码”本身也早已变成了超出人类理解范围的自修改二进制。这份仓库记录的，是这一切最开始的样子。 -@karpathy，2026 年 3 月*

这个项目的想法很直接：给一个 AI 代理一套很小但真实可运行的 LLM 训练环境，让它自己在夜里持续做实验。它会修改代码，训练 5 分钟，检查结果是否更好，然后决定保留还是丢弃这次改动，再继续下一轮。等你第二天醒来时，希望看到的是一串实验日志，以及一个效果更好的模型。

这里的训练代码是 [nanochat](https://github.com/karpathy/nanochat) 的一个简化版单卡实现。这个项目最核心的理念是：你不再像传统研究者那样亲手改一堆 Python 文件，而是主要通过编写 `program.md` 这样的 Markdown 指令文件，去告诉 AI 代理该如何思考、如何实验、如何组织这套自动研究流程。仓库里默认的 `program.md` 是一个非常精简的起点，你完全可以继续迭代它，把它逐步打造成更有效率的“研究组织程序”。

如果你更习惯中文，也可以直接配合阅读中文版说明：

- [README.zh-CN.md](/home/agent/autoresearch/README.zh-CN.md)
- [program.zh-CN.md](/home/agent/autoresearch/program.zh-CN.md)

更多背景可以参考作者的这两条推文：

- [tweet 1](https://x.com/karpathy/status/2029701092347630069)
- [tweet 2](https://x.com/karpathy/status/2031135152349524125)

## 工作原理

这个仓库刻意保持得很小，真正重要的文件主要只有三个：

- **`prepare.py`**  
  固定常量、一次性数据准备流程，以及运行期工具函数都在这里，包括训练数据下载、BPE tokenizer 训练、dataloader 和评估逻辑。通常不修改。
- **`train.py`**  
  这是代理真正会反复修改的文件。完整的 GPT 模型、优化器（Muon + AdamW）和训练循环都在这里。模型结构、超参数、batch size、优化策略等都可以在这个文件里试验。
- **`program.md`**  
  这是给代理的基础说明书。你把代理指向这个文件，它就会按这里的规则去建立实验、跑训练、读取结果并持续迭代。这个文件通常由人类来改。

这个项目有一个非常重要的设计约束：

**每轮训练的预算固定为 5 分钟。**

这里说的是墙钟时间，不包括启动和编译。无论你的代理把模型改成什么样子，所有实验都要在相同的时间预算下比较。核心指标是 **`val_bpb`**，即验证集上的 bits per byte，数值越低越好。这个指标和词表大小无关，因此很适合拿来公平比较不同结构和不同设置。

如果你对神经网络还比较陌生，可以先看一下这个 ["Dummy's Guide"](https://x.com/hooeem/status/2030720614752039185)，会更容易理解整个项目想做什么。

## 快速开始

**环境要求：**

- 单张 NVIDIA GPU（原项目在 H100 上测试）
- Python 3.10+
- [uv](https://docs.astral.sh/uv/)

```bash
# 1. 安装 uv（如果你还没有）
curl -LsSf https://astral.sh/uv/install.sh | sh

# 2. 安装依赖
uv sync

# 3. 下载数据并训练 tokenizer（一次性，约 2 分钟）
uv run prepare.py

# 4. 手动运行一次训练实验（约 5 分钟）
uv run train.py
```

如果上面这些命令都能顺利执行，那么说明你的环境已经可用，可以进入自动研究模式了。

## 如何运行代理

你可以直接在这个仓库里启动 Claude、Codex 或其他代码代理，然后把它指向 `program.md`。

原 README 给出的提示词示例如下：

```text
Hi have a look at program.md and let's kick off a new experiment! let's do the setup first.
```

`program.md` 本质上就是一个极轻量级的“技能文件”或“操作手册”。它会告诉代理：

- 如何创建实验分支
- 先读哪些文件
- 哪些文件可以改，哪些不可以改
- 如何启动训练
- 如何记录实验结果
- 如何判断某次改动该保留还是回退

如果你在中文环境里使用，也可以把代理直接指向 [program.zh-CN.md](/home/agent/autoresearch/program.zh-CN.md)。

## 项目结构

```text
prepare.py      — 常量、数据准备、运行期工具（不要修改）
train.py        — 模型、优化器、训练循环（代理主要修改这里）
program.md      — 代理实验说明
pyproject.toml  — 依赖定义
```

如果你准备做中文化使用，也可以额外参考：

```text
program.zh-CN.md — program.md 的中文说明版
README.zh-CN.md  — 当前这份中文 README
```

## 设计选择

- **只修改一个核心文件。**  
  代理主要只碰 `train.py`。这样实验范围足够小，diff 更容易阅读，也更容易判断某次结果到底是因为什么改动带来的。

- **固定时间预算。**  
  每次训练都严格控制在 5 分钟左右。这样做有两个明显好处。第一，所有实验都在统一预算下比较，不管你改的是模型深度、注意力结构、batch size 还是优化器，结果都更容易横向比较。第二，这种做法会让 autoresearch 更倾向于找到“在你这台机器、这个时间预算下最优”的模型和训练策略。它的代价是：不同硬件之间的结果不具备直接可比性。

- **尽量自包含。**  
  除了 PyTorch 和少量小型依赖以外，没有复杂的外部系统，没有分布式训练，没有庞杂配置。目标就是让整个系统尽可能简单：一张 GPU、一个训练文件、一个评估指标。

## 平台支持

当前这份代码默认要求你有一张 NVIDIA GPU。

理论上，当然也可以扩展到 CPU、Apple MPS 或其他平台，但那样会明显增加代码复杂度。作者在原 README 里也明确表达了一个态度：他目前不太想亲自把这部分支持全部做进主仓库，因为这会让项目失去现在这种“很小、很直接”的特点。

如果你确实需要更多平台支持，可以参考更完整的上游项目 [nanochat](https://github.com/karpathy/nanochat)。那个仓库展示了更广泛平台适配的一些方案，例如：

- Flash Attention 3 的 fallback 实现
- 更通用的设备支持
- 自动设备检测

如果你打算把 autoresearch 跑在远弱于 H100 的设备上，比如笔记本、轻量工作站或者消费级显卡，那么建议优先参考已有 fork，或者根据下面这些方向调小默认配置。

## 小算力设备上的调参建议

如果你打算在更小的机器上尝试这个项目，原 README 给出了几条非常实用的建议：

1. **换一个熵更低的数据集。**  
   例如 [TinyStories](https://huggingface.co/datasets/karpathy/tinystories-gpt4-clean)。这是由 GPT-4 生成的短故事数据集，分布更窄，因此即使用更小的模型也更容易看到像样的结果。

2. **减小 `vocab_size`。**  
   可以从 8192 降到 4096、2048、1024，甚至进一步使用更简单的 byte-level tokenizer。

3. **在 `prepare.py` 里显著降低 `MAX_SEQ_LEN`。**  
   对于较弱的设备，甚至可以降到 256 左右。序列长度变小后，你还可以在 `train.py` 里适当增大 `DEVICE_BATCH_SIZE` 做平衡，因为每次前向和反向传播处理的 token 数，近似等于这两者的乘积。

4. **降低 `EVAL_TOKENS`。**  
   这样验证阶段不会消耗太多额外时间和显存。

5. **降低 `DEPTH`。**  
   在 `train.py` 里，`DEPTH` 是影响模型规模的关键单参数之一。默认是 8，你可以考虑降到 4 或更低。

6. **把 `WINDOW_PATTERN` 简化成 `"L"`。**  
   因为默认的 `"SSSL"` 交替带状注意力模式，在某些小设备上可能效率很差。

7. **减小 `TOTAL_BATCH_SIZE`。**  
   仍然尽量保持为 2 的幂，比如降到 `2**14`（约 16K）这一类规模，再结合你的显存情况继续试。

这几项通常就是最值得先动手的超参数。你完全可以把这些建议连同源码一起交给代码代理，让它在你的硬件条件下继续细化。

## 值得参考的 fork

- [miolini/autoresearch-macos](https://github.com/miolini/autoresearch-macos)（MacOS）
- [trevin-creator/autoresearch-mlx](https://github.com/trevin-creator/autoresearch-mlx)（MacOS）
- [jsegov/autoresearch-win-rtx](https://github.com/jsegov/autoresearch-win-rtx)（Windows）
- [andyluo7/autoresearch](https://github.com/andyluo7/autoresearch)（AMD）

## License

MIT
