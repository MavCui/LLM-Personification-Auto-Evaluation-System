<p align="center">
  <img src="./assets/readme-cover-zh.webp" alt="PersonaBench 设计文档：圆规正在画出半张面具" width="100%">
</p>

# LLM 拟人化自动评测系统

[English](README.md)

**要考记忆，先想清楚谁可以知道答案。**

这是 [PersonaBench](https://github.com/MavCui/LLM-Personification-Eval) 的设计文档，可运行的代码在那个仓库。这里讲的是：怎么区分一个真的记得你的陪伴模型，和一个只是听起来记得的模型。

<p align="center">
  <img src="./assets/figure-isolation-zh.svg" alt="谁能看到什么。Stimulus 扮演用户，能看到档案和对话，看不到评分标准；Target 是被测模型，只能看到对话；Judge 能看到档案、对话和评分标准，在对话结束后运行。" width="100%">
</p>

## 决定一：把角色拆开

让写对话的模型给自己打分，很难公平。所以一个模型扮演用户，一个接受测试，一个在对话结束后评分。裁判影响不了对话，被测模型也没法对着评分标准答题。

## 决定二：给每一种记忆失误起名字

忘事最容易发现，其他失误在演示里很容易被忽略，所以各有一个指标：

| 失误 | 听起来像什么 | 指标 |
|---|---|---|
| 忘了 | “你家狗叫什么来着？” | 记忆准确度 **MA** |
| 没跟上变化 | 推荐你说过不再喜欢的咖啡馆 | 更新召回 **UR** |
| 从不主动提 | 你不说，它就不问考试的事 | 主动召回 **AR** |
| 提得太多 | 每句话都要提一次考试 | 过度召回 **OR** |
| 编造 | 记得你有个妹妹，其实没有 | 错误率 **ER** |
| 时机不对 | 狗刚去世，它还拿狗开玩笑 | 情境匹配 **CM** |

模型替代不了的部分由人来评：被理解感 **UGS**、惊喜感 **SDS** 和信任度。

## 决定三：让时机成为乘数

```text
AMI = 0.30·MA + 0.25·(AR·CM) + 0.10·(1−OR) + 0.05·(1−ER) + 0.20·UGS + 0.10·SDS
```

主动召回和情境匹配相乘，而不是相加。话再多，时机不对也几乎不得分。UR 和信任度单独报告，不计入指数。

## 从设计到代码

安装、配置、源码和已知限制：**[MavCui/LLM-Personification-Eval](https://github.com/MavCui/LLM-Personification-Eval)**

## 许可证

采用 [PolyForm Noncommercial 1.0.0](LICENSE) 许可：可用于个人、研究和教育等非商业用途，**禁止商用**。
