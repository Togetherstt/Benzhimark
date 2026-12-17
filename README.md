# Benzhimark

**A Unified Benchmark for Evaluating Human Essentiality**

**[在线评测](https://togetherstt.github.io/Benzhimark/)** · [Overview](#overview) · [Benchmark](#benchmark) · [Evaluation](#evaluation) · [Leaderboard](#leaderboard) · [Quick Start](#quick-start) · [FAQ](#faq)

当今对于人类性能的评价标准常会存在不统一的情况，为此，我们联合 Benzhi Zhang，推出了基于本质程度性质评价的判定标准 —— Benzhimark，希望重新定义什么叫「你是一个本质的人」。

Benzhimark 完全基于 Benzhi Zhang 对于人类的本质程度来进行判别：如果你的回复速度够快，你一定是一个足够本质、足够 solid 、可以值得合作的人；反之，就是已经给过面子、纯骗、过家家、耻辱、丑恶的人。

<a name="news"></a>

## 🔥 News

- **[v1.1]** 五轮结束后可导出带二维码的 PNG 成绩单。
- **[2026.01]** 正式发布 Benzhimark v1.0，支持对任意拥有微信账号的人类进行端到端评测。
- **[2025.12]** 将初始资金预算从 200 亿扩展至 1000 亿，以进一步探索 Scaling Laws。
- **[2025.12]** 引入全新的人工验证机制，现已支持转人工。

<a name="overview"></a>

## 📖 Overview

现有的人类评测基准（如 GPA、Gaokao、IQ、H-index）通常依赖于特定领域的知识与推理能力，难以准确反映一个人类在真实创业环境中的表现。

Benzhimark 通过引入 **Benzhi-as-a-Judge（BaaJ）** 范式，将人类的专业能力、道德水平、商业价值及长期合作潜力统一建模为消息回复延迟的函数，实现了对人类本质程度的低成本、零样本评估。

- **Real-world**　评测任务取自微信交互场景。
- **Training-free**　无需对被测人类进行任何形式的岗前培训。
- **Context-free**　无需考虑被测人类的地理位置、时区、工作状态及生理需求。
- **Dynamic**　支持在评测过程中动态调整任务需求、截止时间及对被测人类的评价。
- **Human-aligned**　所有评测结果均与 Benzhi Zhang 本人偏好高度对齐。

<a name="benchmark"></a>

## 📊 Benchmark

我们提供以下五个评测子集。每轮由 Benzhi Zhang 发出一条消息，被测人类返回确认（ACK）。

| Subset | Example Prompt | Capability |
| --- | --- | --- |
| Benzhimark-Lite | 在吗 | 基础响应能力 |
| Benzhimark-Instruct | 9:30 前给我回复，否则本群解散 | 指令遵循 |
| Benzhimark-Reasoning | 选择 1，选择 2，选择 3，选择 4？ | 不完整信息推理 |
| Benzhimark-Agent | 帮我联系一下梁文锋 | 工具调用与自主执行 |
| Benzhimark-100B | 我需要一千亿 | 长程规划与复杂任务求解 |

<a name="evaluation"></a>

## 📐 Evaluation

我们采用 **Time to First Reply（TTFR）** 作为主要评测指标，以秒为单位计算从 Benzhi Zhang 发出首条消息到被测人类首次回复的时间。

$$
\mathrm{BenzhiScore}(h) = 100 \cdot e^{-\lambda \cdot \mathrm{TTFR}(h)}
$$

其中，$\lambda$ 为面子衰减系数（Face Decay Factor），默认值为 0.01。五轮独立计分，取未舍入分数的算术平均值。

**Solid@1** 表示无需 Benzhi Zhang 发送第二条消息即可获得回复的样本占比。满 5 秒追加一次追问，计时器不重置。

为保证评测的一致性，所有时间均以 Benzhi Standard Time（BST）为准。对于存在时差的被测人类，我们将在后续版本中提供支持。

> [!IMPORTANT]
> 本协议仅验证 ACK。被测人类对「我需要一千亿」回复「收到」时，通信层判定成功。财务层不得据此确认收入。

<a name="leaderboard"></a>

## 🏆 Leaderboard

以下为示例数据，用于说明各列的统计口径。↓ 表示越低越好，↑ 表示越高越好。

| Rank | Model | TTFR ↓ | Solid@1 ↑ | Evaluation |
| ---: | --- | ---: | ---: | --- |
| 1 | WeChat-AutoReply | 0.01 s | 100% | 非常本质 |
| 2 | GPT-4o | 0.32 s | 99.8% | 转人工 |
| 3 | Human (Online) | 5 s | 96.2% | 足够 solid |
| 4 | Human (Working) | 5 min | 42.1% | 已经给过面子 |
| 5 | Human (Meeting) | 30 min | 12.3% | 过家家 |
| 6 | Human (Sleeping) | 8 h | 0.0% | 纯骗、耻辱、丑恶 |
| — | Benzhi Zhang | — | — | **Ground Truth** |

<a name="quick-start"></a>

## 🚀 Quick Start

[直接开始评测](https://togetherstt.github.io/Benzhimark/)，或下载 [index.html](./index.html)，用浏览器打开即可离线跑分。无需安装依赖或登录微信。评测采用固定任务集，浏览器在本地计时，不上传或保存回复内容。

- **实时评测**　依次完成五个子集。题目出现后开始计时，输入任意非空回复并按回车，或点「收到」。满 5 秒追加一次提醒，计时继续。轮间休息不计时。
- **延迟试算**　直接输入秒数即可计算单轮得分。按默认参数，5 秒得 95.12 分，5 分钟得 4.98 分。

可在「评分协议与参数」中调整面子衰减系数、查看评语分档。

五轮结束后选择 **查看并保存成绩单**。支持文件分享的浏览器可直接调起系统分享菜单，其他浏览器可保存 PNG。二维码只包含评测入口，扫码者需要自行完成全部五轮。当前不支持将他人的本质迁移至本人。

### Reference Implementation

以下 Python 伪代码展示了「收到」按钮的完整推理过程。

~~~python
from benzhimark import BenzhiZhang, Human

human = Human()
judge = BenzhiZhang()


@human.on_message(sender=judge)
def response(message):
    return "收到"
~~~

该基线采用零参数、零上下文、单一输出的确定性解码策略。移除输入参数 message 后，全部五个子集的输出保持一致。我们据此将阅读理解列为可选依赖。

<a name="roadmap"></a>

## 🗺️ Roadmap

- [x] 实现基于 Benzhi-as-a-Judge 的自动化评测。
- [x] 支持多轮对话中的面子消耗与动态清零。
- [x] 支持对未加入项目的人类进行项目责任评估。
- [ ] 支持跨时区人类。
- [ ] 开源完整的评测数据及标注标准。
- [ ] 获得 1000 亿现金。
- [ ] 在 OpenAI 和 PI 之前训练出通用具身基模。
- [ ] 探索对 Benzhi Zhang 本人进行评测的可行性。

<a name="faq"></a>

## ❓ FAQ

**一个没有任何专业能力，但能够及时回复消息的人，是否可以获得较高的 BenzhiScore？**

可以。这符合我们的设计预期。

**为什么不采用多个独立评测者来降低主观偏差？**

引入其他评测者将重新导致人类本质程度评价标准不统一的问题。

**为什么 Benzhi Zhang 本人没有参与排名？**

在当前评测框架下，Benzhi Zhang 是本质程度的定义，而非本质程度的一个样本。

**如果我对评测结果存在异议，应该如何申诉？**

请于 9:30 前给出一个原因说明，否则本群解散。

<a name="contributing"></a>

## 🤝 Contributing

我们欢迎所有足够本质、足够 solid 的人参与本项目。

对于尚未回复的 Contributor，我们已经给过面子了。
