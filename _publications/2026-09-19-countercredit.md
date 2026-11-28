---
title: "When Should a VLM Look? Paying Only for Visual Calls That Were Needed and Used"
collection: publications
category: co-author
permalink: /publication/2026-09-19-countercredit
excerpt: 'CounterCredit rewards visual tool calls only when the model both needs the call and uses the returned evidence. Counterfactual comparisons guide reinforcement learning to improve visual reasoning while reducing spurious calls.'
date: 2026-09-19
venue: 'arXiv 2026'
paperurl: 'https://arxiv.org/pdf/2609.22910'
citation: 'Kunyu Peng, Junming Liu, Ruiqi He, Qingzhuo Wang, Jianzhong Qi, Xianhui Liu. (2026). &quot;When Should a VLM Look? Paying Only for Visual Calls That Were Needed and Used.&quot; <i>arXiv 2026</i>.'
---

**CounterCredit** evaluates whether a visual tool call was necessary and whether the model used the returned evidence. It compares calling the tool with answering immediately, and the returned crop with random patches substituted into the same call.

Calls that pass both checks receive a reward, while other calls incur a cost. A dual-channel GRPO objective separates task correctness from tool-use pricing. Evaluations on visual reasoning benchmarks show improved answer accuracy and fewer spurious visual calls.
