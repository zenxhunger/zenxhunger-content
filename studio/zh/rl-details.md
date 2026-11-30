---
title: "哪些代码细节会影响训练结果？"
description: "归一化、初始化和梯度裁剪，各自影响了什么？"
pubDate: 2026-11-29
status: "起"
locale: "zh"
tags: ["AI", "工程"]
translationKey: "studio/rl-details"
seriesId: "rl-fundamentals"
series: "强化学习实验"
seriesOrder: 5
draft: true
---

[上一篇](/studio/rl-ppo-clip)讲了 PPO 怎么用 Clip 减少继续大幅改变策略的动力。但只有算法还不够，怎么实现也会影响结果。这一篇是**实验四**，讲概念 10 里的[**实现细节**](/studio/rl-concepts#10-实现细节与统计复现性)；另一部分「统计复现性」见[第 2 篇](/studio/rl-evidence)，环境换回[第 3 篇](/studio/rl-gae)的 Pendulum：得分都是负数，越接近 0 越好。最后是整个系列的小结。

## 逐个关掉保护开关

最后一组实验在 `Pendulum-v1` 上把 PPO 37 个工程细节里最常被提起的几个保护开关逐一拔掉。

## 先拆公式：三个保护开关分别改了什么？

**观测归一化**，改的是策略网络和 Critic 的输入：

<!-- LaTeX: \hat s = \mathrm{clip}\left(\frac{s-\mu}{\sigma},\ -10,\ 10\right) -->
<div class="formula"><math display="block"><mover accent="true"><mi>s</mi><mo stretchy="false">^</mo></mover><mo>=</mo><mi mathvariant="normal">clip</mi><mrow><mo>(</mo><mfrac><mrow><mi>s</mi><mo>−</mo><mi>μ</mi></mrow><mi>σ</mi></mfrac><mo>,</mo><mrow><mo>−</mo><mn>10</mn></mrow><mo>,</mo><mn>10</mn><mo>)</mo></mrow></math></div>

`s` 是观测里的一个数，`μ` 和 `σ` 是目前为止它的平均值和标准差。这样，角度和角速度的数值范围会更接近；`clip` 再把结果限制在 −10 到 10 之间。

**奖励归一化**，改的是 Critic 要学的目标有多大：

<!-- LaTeX: \hat r_t = \mathrm{clip}\left(\frac{r_t}{\sigma_R},\ -10,\ 10\right) -->
<div class="formula"><math display="block"><msub><mover accent="true"><mi>r</mi><mo stretchy="false">^</mo></mover><mi>t</mi></msub><mo>=</mo><mi mathvariant="normal">clip</mi><mrow><mo>(</mo><mfrac><msub><mi>r</mi><mi>t</mi></msub><msub><mi>σ</mi><mi>R</mi></msub></mfrac><mo>,</mo><mrow><mo>−</mo><mn>10</mn></mrow><mo>,</mo><mn>10</mn><mo>)</mo></mrow></math></div>

`σ_R` 不是单步奖励的标准差。代码先从前往后累计 `C = γ × 上一步的 C + 这一步的奖励`，再算目前所有 `C` 的标准差；每局结束后，`C` 回到 0。这里**只除以标准差，不减平均值**，所以不会把负奖励整体平移成正奖励。比如奖励是 −8，`σ_R = 40`，归一化后就是 −0.2。

**梯度裁剪**，改的是交给 Adam 的梯度：

<!-- LaTeX: g \leftarrow g \cdot \min\left(1,\ \frac{0.5}{\|g\|_2}\right) -->
<div class="formula"><math display="block"><mi>g</mi><mo>←</mo><mi>g</mi><mo>·</mo><mi mathvariant="normal">min</mi><mrow><mo>(</mo><mn>1</mn><mo>,</mo><mfrac><mn>0.5</mn><msub><mrow><mo stretchy="false">‖</mo><mi>g</mi><mo stretchy="false">‖</mo></mrow><mn>2</mn></msub></mfrac><mo>)</mo></mrow></math></div>

梯度大小不超过 0.5 时，保持不变；超过 0.5 时，整体按比例缩小，**方向不变**。比如某次梯度大小是 195.34，所有数都乘以约 0.00256，裁剪后的大小就是 0.5。

**所以，下表的 `0.46` 和 `195.34` 都是裁剪前的梯度。** 关掉观测和奖励归一化时，梯度裁剪仍然开着，交给 Adam 的梯度最多约为 0.5，不是 195。只有 `no_grad_clip_advnorm` 那组关掉了裁剪，同时还关掉了优势归一化，也就是实验二里把 `A` 变成 `Â` 的那一步。

## 再看结果

> **草稿备注（发布前删除）：下面都是旧结果，要修正后重跑。** 这些实验把「满 200 步」当成了失败。只修正这一处，`full_ppo` 的平均分就从 −1052 升到 −203（都是 10 个种子、80k 步），所以下面的排名、图、动图和系列小结都可能改变。动图说明里的「80k 步尚在爬坡初期」也不再成立。

| 消融方案（5 seeds，80k 步） | 最终 10 轮均分 | 裁剪前梯度范数中位数 | 核心观察 |
|---|---:|---:|---|
| `full_ppo`（全开） | **`-1057.3 ± 92.3`** | `0.46` | 旧设置，待重跑 |
| `default_init`（去掉正交 `0.01` 初始化） | `-1067.0 ± 115.9` | `0.64` | 方差略变宽 |
| `no_grad_clip_advnorm`（去掉梯度裁剪与优势归一化） | `-1097.6 ± 43.8` | `0.21` | 爬坡变慢 |
| **`no_obs_rew_norm`（去掉观测与奖励归一化）** | **`-1171.9 ± 85.7`** | **`195.34`** | **裁剪前的梯度约为 425 倍**，平均得分最低 |

![PPO 工程细节消融与 10 种子分叉](../_assets/rl-fundamentals/04_details_and_seeds.png "Module 04（纯 JAX）：Pendulum-v1 工程细节逐项消融与同一 PPO 跑 10 个随机种子的分叉（Welch p=0.0146）|full|natural")

![实验四细节消融策略物理回放对比](../_assets/rl-fundamentals/demo_exp04_details.gif "实验四 80k 步早期爬坡策略回放：左为关掉观测与奖励归一化，右为完整 PPO（80k 步尚在爬坡初期，彻底甩起立稳见第 3 篇开头的 160k 步实录）|full|natural")

**归一化明显改变了梯度大小，但 425 倍不等于参数多走了 425 倍**：关掉观测和奖励归一化后，裁剪前的梯度中位数从 `0.46` 升到 `195.34`，平均得分从 `-1057.3` 降到 `-1171.9`。这两个开关是同时关掉的，所以分不清各自影响多大；梯度交给 Adam 前又会被裁剪，也不能说得分下降就是这 425 倍造成的。

## 系列小结

把这四组实验从头串一遍，强化学习不再是一堆吓人的数学名词，而是一条极度务实的排错链：先用 **Baseline** 减掉权重里共同的部分，让更新方向更一致，再用 **Critic + GAE** 解决局内状态差异与偏差-方差权衡，接着用 **PPO Clip** 给数据复用系上防跳崖的安全绳，最后靠**归一化保护和多随机种子纪律**把算法真正按在地上跑稳。把每个开关拆开对比着跑一遍，比光看公式清楚得多。
