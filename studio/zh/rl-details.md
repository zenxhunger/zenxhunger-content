---
title: "差之毫厘：哪些细节会左右训练结果"
description: "归一化、初始化、梯度裁剪和随机种子，各自影响了什么？"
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

[上一篇](/studio/rl-ppo-clip)讲了 PPO 怎么用 Clip 减少继续大幅改变策略的动力。但只有算法还不够，怎么实现也会影响结果。这一篇是**实验四**，讲实现细节和随机种子（概念 10），环境换回[第 3 篇](/studio/rl-gae)的 Pendulum：得分都是负数，越接近 0 越好。最后还有两个 JAX 性能问题，以及整个系列的小结。

## 逐个关掉保护开关

最后一组实验在 `Pendulum-v1` 上把 PPO 37 个工程细节里最常被提起的几个保护开关逐一拔掉，同时用**完全相同的 `full_ppo` 代码和超参**一口气跑 10 个随机种子，复现 Henderson et al. (2017) 的随机种子陷阱。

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

| 消融方案（5 seeds，80k 步） | 最终 10 轮均分 | 裁剪前梯度范数中位数 | 核心观察 |
|---|---:|---:|---|
| `full_ppo`（全开） | **`-1057.3 ± 92.3`** | `0.46` | 稳步爬坡（注：单环境彻底立稳约需 200k–300k 步，此处看早期爬坡信号） |
| `default_init`（去掉正交 `0.01` 初始化） | `-1067.0 ± 115.9` | `0.64` | 方差略变宽 |
| `no_grad_clip_advnorm`（去掉梯度裁剪与优势归一化） | `-1097.6 ± 43.8` | `0.21` | 爬坡变慢 |
| **`no_obs_rew_norm`（去掉观测与奖励归一化）** | **`-1171.9 ± 85.7`** | **`195.34`** | **裁剪前的梯度约为 425 倍**，平均得分最低 |

![PPO 工程细节消融与 10 种子分叉](../_assets/rl-fundamentals/04_details_and_seeds.png "Module 04（纯 JAX）：Pendulum-v1 工程细节逐项消融与同一 PPO 跑 10 个随机种子的分叉（Welch p=0.0146）|full|natural")

![实验四细节消融策略物理回放对比](../_assets/rl-fundamentals/demo_exp04_details.gif "实验四 80k 步早期爬坡策略回放：左为关掉观测与奖励归一化，右为完整 PPO（80k 步尚在爬坡初期，彻底甩起立稳见第 3 篇开头的 160k 步实录）|full|natural")

两个直接对应概念 10 的硬核结论：
1. **归一化明显改变了梯度大小，但 425 倍不等于参数多走了 425 倍**：关掉观测和奖励归一化后，裁剪前的梯度中位数从 `0.46` 升到 `195.34`，平均得分从 `-1057.3` 降到 `-1171.9`。这两个开关是同时关掉的，所以分不清各自影响多大；梯度交给 Adam 前又会被裁剪，也不能说得分下降就是这 425 倍造成的。
2. **同一份代码跑 10 个随机种子，挑前 5 名 vs 后 5 名就能造出“显著突破”**：把 `full_ppo` 的 10 个种子按成绩一分为二，最好 5 个均值 **`-964.9`**，最差 5 个均值 **`-1138.3`**，Welch 独立样本 t 检验直接测出 **`t = 3.34, p = 0.0146 < 0.05`**；而按奇偶随机不挑种子拆分则是 `p = 0.6740`（无差异）。在 RL 里不报多随机种子区间，单次漂亮曲线几乎没有说服力。

## 顺手踩到的两堂 JAX 实战课

这次为了顺便学习 JAX，实验代码没有套现成的神经网络框架，结果第一天就撞上了 JAX 最著名的两个性能坑：
1. **动态形状触发 XLA 反复重编译**：最初在 REINFORCE 里直接把长度不固定的 5 局轨迹送进 `@jax.jit`，每轮长度一变就重新编译一次，60 秒都没跑完；改成**固定容量 `padding + mask`** 后，XLA 全程只编译 1 次。
2. **Python 单步循环里的标量 dispatch 税**：在 `while not done` 里每帧把一个 4 维向量塞进 JAX，几十万步全耗在 Python↔XLA 的 ~0.2ms 过路费上；改成**每轮更新前 snapshot 一份 NumPy 参数做环境交互、批量梯度更新和 GAE `lax.scan` 全走 `@jax.jit`**，5 个种子总耗时从 >120 秒直接降到 ~20 秒。

## 系列小结

把这四组实验从头串一遍，强化学习不再是一堆吓人的数学名词，而是一条极度务实的排错链：先用 **Baseline** 减掉权重里共同的部分，让更新方向更一致，再用 **Critic + GAE** 解决局内状态差异与偏差-方差权衡，接着用 **PPO Clip** 给数据复用系上防跳崖的安全绳，最后靠**归一化保护和多随机种子纪律**把算法真正按在地上跑稳。把每个开关拆开对比着跑一遍，比光看公式清楚得多。
