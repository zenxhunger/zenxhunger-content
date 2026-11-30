---
title: "适可而止：PPO 为什么要限制每次更新"
description: "同一批数据多用几次，策略为什么可能突然变差？"
pubDate: 2026-11-29
status: "起"
locale: "zh"
tags: ["AI", "工程"]
translationKey: "studio/rl-ppo-clip"
seriesId: "rl-fundamentals"
series: "强化学习实验"
seriesOrder: 4
draft: true
---

[上一篇](/studio/rl-gae)结尾留了一个问题：每批数据只用来更新一次策略，太浪费了；多用几次，又会怎么样？这一篇是**实验三**，讲 PPO 的 Clip（概念 8–9），环境换回[第 1 篇](/studio/rl-fundamentals)的 CartPole：每撑住一步得 1 分，满分 500 分。

下面是训练前后的真实对比，右边是用 PPO 训练出来的策略。

![CartPole-v1 训练前后对比动图](../_assets/rl-fundamentals/demo_cartpole.gif "CartPole-v1 真实物理回放：左侧随机策略约 16 帧歪倒，右侧纯 JAX PPO 稳稳撑满 500 帧满分|full|natural")

## 同一批数据，反复用 10 轮

第三组实验回到 `CartPole-v1`，把同一批 512 步采样数据**复用刷 `K = 10` 轮小批量更新**，只动 PPO 的核心安全绳 `--clip-eps`（概念 8–9），同时拉一份 CleanRL 风格的 PyTorch PPO 做跨框架对账。

## 先拆公式：Clip 到底限制了什么？

**第 1 步：新策略变了多少？**

<!-- LaTeX: \rho_i = \frac{\pi_{\mathrm{new}}(a_i \mid s_i)}{\pi_{\mathrm{old}}(a_i \mid s_i)} -->
<div class="formula"><math display="block"><msub><mi>ρ</mi><mi>i</mi></msub><mo>=</mo><mfrac><mrow><msub><mi>π</mi><mi mathvariant="normal">new</mi></msub><mrow><mo stretchy="false">(</mo><msub><mi>a</mi><mi>i</mi></msub><mo stretchy="false">|</mo><msub><mi>s</mi><mi>i</mi></msub><mo stretchy="false">)</mo></mrow></mrow><mrow><msub><mi>π</mi><mi mathvariant="normal">old</mi></msub><mrow><mo stretchy="false">(</mo><msub><mi>a</mi><mi>i</mi></msub><mo stretchy="false">|</mo><msub><mi>s</mi><mi>i</mi></msub><mo stretchy="false">)</mo></mrow></mrow></mfrac></math></div>

采样时，先记下旧策略选这个动作的概率。之后每次更新，都用新概率除以旧概率，得到比值 `ρ`。比如从 50% 变成 65%，`ρ = 1.3`；第一次更新前，新旧策略相同，`ρ = 1`。

**第 2 步：改得太多时，去掉继续改的好处。**

<!-- LaTeX: c_i = \mathrm{clip}(\rho_i,\ 1-\varepsilon,\ 1+\varepsilon) -->
<div class="formula"><math display="block"><msub><mi>c</mi><mi>i</mi></msub><mo>=</mo><mi mathvariant="normal">clip</mi><mrow><mo stretchy="false">(</mo><msub><mi>ρ</mi><mi>i</mi></msub><mo>,</mo><mn>1</mn><mo>−</mo><mi>ε</mi><mo>,</mo><mn>1</mn><mo>+</mo><mi>ε</mi><mo stretchy="false">)</mo></mrow></math></div>

<!-- LaTeX: L_{\mathrm{clip}} = -\frac{1}{N}\sum_{i=1}^{N}\min(\rho_i \hat A_i,\ c_i \hat A_i) -->
<div class="formula"><math display="block"><msub><mi>L</mi><mi mathvariant="normal">clip</mi></msub><mo>=</mo><mo>−</mo><mfrac><mn>1</mn><mi>N</mi></mfrac><munderover><mo>∑</mo><mrow><mi>i</mi><mo>=</mo><mn>1</mn></mrow><mi>N</mi></munderover><mi mathvariant="normal">min</mi><mrow><mo stretchy="false">(</mo><msub><mi>ρ</mi><mi>i</mi></msub><msub><mover accent="true"><mi>A</mi><mo stretchy="false">^</mo></mover><mi>i</mi></msub><mo>,</mo><msub><mi>c</mi><mi>i</mi></msub><msub><mover accent="true"><mi>A</mi><mo stretchy="false">^</mo></mover><mi>i</mi></msub><mo stretchy="false">)</mo></mrow></math></div>

`clip` 把 `ρ` 限制在 `1 − ε` 到 `1 + ε` 之间，得到 `c`。`min` 再从 `ρÂ` 和 `cÂ` 里选**较小的一个**。当 `ε = 0.1` 时：

| 情况 | 比较后选较小的 | 结果 |
| --- | --- | --- |
| Â 为 +1，ρ 为 1.3 | `ρÂ` 是 1.3，`cÂ` 是 1.1，选 **`cÂ`** | 好动作已经提高很多，这一项不再推它继续提高 |
| Â 为 −1，ρ 为 0.7 | `ρÂ` 是 −0.7，`cÂ` 是 −0.9，选 **`cÂ`** | 差动作已经降低很多，这一项不再推它继续降低 |
| Â 为 −1，ρ 为 1.3 | `ρÂ` 是 −1.3，`cÂ` 是 −1.1，选 **`ρÂ`** | 差动作反而提高了，仍要把它拉回来 |

看前两行：选中的 `cÂ` 已经是固定的数，`ρ` 再变，它也不变，所以这一项的梯度是 0。**Clip 不是硬性限制概率最多变 10%。** 各个状态共用参数，其他样本的更新仍可能让这个 `ρ` 超出范围。`no_clip` 那组则始终直接用 `ρÂ`。

总损失还要加上 Critic 的误差，并减去一小项**熵**，也就是鼓励策略不要太早只选同一个动作。这两项不受 Clip 限制。

**最后看两个监控数。** `Clip Fraction` 是 `ρ` 超出 `1 ± ε` 的样本比例。`Approx KL` 估计新旧策略差了多少：

<!-- LaTeX: \mathrm{KL} \approx \frac{1}{N}\sum_{i=1}^{N}(\rho_i - 1 - \log\rho_i) -->
<div class="formula"><math display="block"><mi mathvariant="normal">KL</mi><mo>≈</mo><mfrac><mn>1</mn><mi>N</mi></mfrac><munderover><mo>∑</mo><mrow><mi>i</mi><mo>=</mo><mn>1</mn></mrow><mi>N</mi></munderover><mrow><mo stretchy="false">(</mo><msub><mi>ρ</mi><mi>i</mi></msub><mo>−</mo><mn>1</mn><mo>−</mo><mi mathvariant="normal">log</mi><msub><mi>ρ</mi><mi>i</mi></msub><mo stretchy="false">)</mo></mrow></math></div>

`ρ = 1` 时，它是 0；`ρ` 离 1 越远，它越大。比如某个样本的 `ρ = 1.3`，它贡献 `0.3 − log 1.3 ≈ 0.038`。图里的数是所有样本和小批量更新的平均。

## 再看结果

| 方案（5 seeds，50k 步，`K=10`） | 峰值 → 最终均分 | `max_KL` 中位数 | 平均 `clipfrac` | 核心观察 |
|---|---:|---:|---:|---|
| `no_clip`（JAX，不加刹车） | `448.4 → 348.0 ± 152.9` | **`0.932`** | `0.0%` | **第 19k 步断崖暴跌**：从 ~350 直接砸回 ~100 |
| `clip_0.1`（JAX，紧安全绳） | `495.2 →` **`472.4 ± 7.9`** | **`0.003`** | `4.2%` | 漂移压低 **300 倍**，5 个种子拧成一股绳 |
| `clip_0.2`（JAX，论文默认） | `487.2 → 407.2 ± 67.6` | `0.011` | `2.6%` | `K=10` 较激进时，后期方差高于 `0.1` |
| `clip_0.5`（JAX，松安全绳） | `483.4 → 391.5 ± 140.1` | `0.058` | `1.6%` | 绳子越松，标准差严格单调扩大（`7.9 → 67.6 → 140.1 → 152.9`） |
| **CleanRL PyTorch `ε = 0.2`** | **`471.8 ± 15.5`** | — | — | 与纯 JAX 实现走势重合，跨框架对账通过 |

![PPO Clip 跳崖与三大诊断表盘](../_assets/rl-fundamentals/03_ppo_clip.png "Module 03（纯 JAX vs CleanRL PyTorch）：PPO Clip 对策略跳崖、Approx KL 漂移与 Clip Fraction 的影响（5 seeds）|full|natural")

![实验三无 Clip 与有 Clip 策略物理回放对比](../_assets/rl-fundamentals/demo_exp03_ppo_clip.gif "实验三最终策略物理回放（seed 1）：左侧不加 Clip 跳崖后仅撑 38 帧就倒，右侧加上 ε=0.1 安全绳稳拿 500 帧满分|full|natural")

三张子图合起来看，就是一线 RL 工程师每天排错盯的核心仪表盘：
- **左图（Return）**：红线 `no_clip` 在 16k 步明明已经学会，19k 步一步迈太大直接跌下悬崖；白色虚线（CleanRL PyTorch）与我们的纯 JAX `clip_0.1` 几乎重合。
- **中图（`Approx KL` 对数轴）**：四条线按刹车松紧排成完美阶梯，`no_clip` 的策略漂移比 `clip_0.1` 大了 **300 倍**。工程经验上，`approx_kl` 一旦飙过 `0.05–0.1`，通常就是跳崖前兆。
- **右图（`Clip Fraction`）**：有多少样本的 `ρ` 超出了 `1 ± ε`。`clip_0.1` 在前 30% 的训练里，约有 `4%–14%` 的样本超出范围；但像上表第三行那样，超出范围也不一定会被截断。这组最终得分的标准差最小，为 `± 7.9`。
