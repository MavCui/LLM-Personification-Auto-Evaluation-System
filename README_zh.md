<p align="center">
  <img src="./assets/readme-cover-zh.webp" alt="PersonaBench 设计文档：圆规正在画出半张面具" width="100%">
</p>

# LLM 拟人化自动评测系统

**这里是设计文档，可运行的代码在 [PersonaBench](https://github.com/MavCui/LLM-Personification-Eval)。**

[English](README.md)

怎么判断陪伴类模型是真的记得一个人，还是只是听起来记得？这套设计把问题拆成三个角色，任何模型都不给自己的对话打分。

```mermaid
flowchart LR
    S[Stimulus<br/>扮演用户] <--> T[Target<br/>被测模型]
    T --> L[对话记录]
    L --> J[Judge<br/>对话结束后打分]
    J --> A[记忆指数<br/>附证据]
```

## 测什么

| 指标 | 要回答的问题 | 范围 |
|---|---|---|
| 记忆准确度 MA | 回忆内容和用户档案一致吗？ | 0 到 1 |
| 更新召回 UR | 偏好变化后能识别吗？ | 0 到 1 |
| 主动召回 AR | 会主动提起相关的事吗？ | 0 到 1 |
| 过度召回 OR | 会提起无关的事吗？ | 0 到 1 |
| 错误率 ER | 有多少记忆是编造的？ | 0 到 1 |
| 情境匹配 CM | 这段记忆适合当下语境吗？ | 1 到 5，归一化 |

另有三项主观评分：被理解感 UGS、惊喜感 SDS 和信任度。

## 一个指数

```text
AMI = 0.30·MA + 0.25·(AR·CM) + 0.10·(1−OR) + 0.05·(1−ER) + 0.20·UGS + 0.10·SDS
```

UR 和信任度单独报告，不计入指数。

## 运行

安装、配置和源码：**[MavCui/LLM-Personification-Eval](https://github.com/MavCui/LLM-Personification-Eval)**

## 许可证

采用 [PolyForm Noncommercial 1.0.0](LICENSE) 许可：可用于个人、研究和教育等非商业用途，**禁止商用**。
