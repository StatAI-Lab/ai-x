---
title: "基础模型的数学原理"
titleEn: "Mathematical Principles of Foundation Models"
speaker: "池越洁"
speakerEn: "Yuejie Chi"
speakerImage: "/talks/2026-12-03-yuejie-chi/speaker.png"
speakerImageWidth: 1255
speakerImageHeight: 1263
affiliation: "耶鲁大学"
affiliationEn: "Yale University"
date: "2026-12-03T10:00:00+08:00"
semester: "2026"
episode: 2
status: "completed"
summary: "池越洁教授从 Transformer 的组合推理与扩散模型的逆问题两个场景出发，探讨基础模型学习与推断的数学机制，分析其能力、局限及训练与推断算法的设计。"
summaryEn: "Professor Yuejie Chi examines the mathematical principles underlying foundation models through compositional reasoning in Transformers and posterior sampling with diffusion priors, connecting learning and inference dynamics to the design of training and inference algorithms."
abstract: |-
  基础模型在推理与生成方面展现出卓越能力，但其成功背后的数学原理仍有待深入理解。本报告将通过两个便于理论分析的场景，研究学习与推断的动态过程，揭示 Transformer 与扩散模型中的关键机制。

  首先，报告将介绍 Transformer 通过监督微调与强化学习掌握组合推理的理论，刻画基于短推理链的训练在何种条件下能够泛化至更长的推理链，并揭示注意力集中程度对这一能力的影响。同时，报告将说明，显式或隐式的课程学习如何克服学习长推理链的障碍。

  其次，报告将探讨扩散模型在何种条件下能够为逆问题提供兼具统计效率与计算效率的先验。尽管后验采样在最坏情况下存在计算障碍，但对于采用伯努利–高斯先验与随机测量矩阵的压缩感知问题，我们能够为基于似然引导的退火朗之万动力学建立近似后验采样的多项式时间保证。

  这两个案例表明，恰当选取的数学模型能够帮助我们理解基础模型的能力与局限，并为训练与推断算法的设计提供指导。
abstractEn: |-
  Foundation models demonstrate remarkable capabilities in reasoning and generation, yet the mathematical principles behind their success remain incompletely understood. This talk examines the dynamics of learning and inference in two theoretically tractable settings to uncover key mechanisms in Transformers and diffusion models.

  First, the talk presents a theory of how Transformers acquire compositional reasoning through supervised fine-tuning and reinforcement learning. It characterizes the conditions under which training on short reasoning chains generalizes to longer ones and reveals the role of attention concentration in this capability. It also explains how explicit or implicit curriculum learning can overcome barriers to learning long reasoning chains.

  Second, the talk investigates when diffusion models can provide statistically and computationally efficient priors for inverse problems. Although posterior sampling faces computational barriers in the worst case, for compressed sensing with Bernoulli–Gaussian priors and random measurement matrices, polynomial-time guarantees for approximate posterior sampling can be established using likelihood-guided annealed Langevin dynamics.

  Together, these two examples demonstrate how carefully chosen mathematical models can help us understand the capabilities and limitations of foundation models and guide the design of training and inference algorithms.
bio: "池越洁现任耶鲁大学统计学与数据科学 Charles C. and Dorothea S. Dilley 讲席教授，同时兼任计算机科学系教授，也是耶鲁大学数据科学基础研究所成员。她在清华大学获得电子工程荣誉工学学士学位，并在普林斯顿大学获得电子工程硕士及博士学位。受科学与工程领域应用的启发，她的研究兴趣主要集中在数据科学、生成式人工智能、强化学习和信号处理的理论与算法基础。池越洁教授曾获多项殊荣，包括 Presidential Early Career Award for Scientists and Engineers (PECASE)、SIAM Activity Group on Imaging Science Best Paper Prize、IEEE Signal Processing Society Young Author Best Paper Award，并因在高维结构化信号处理方面的贡献荣获首届 IEEE Signal Processing Society Early Career Technical Achievement Award。此外，由于在低维结构统计信号处理方面的贡献，她于 2023 年当选为 IEEE 会士（IEEE Fellow）。"
bioEn: "Yuejie Chi is the Charles C. and Dorothea S. Dilley Professor of Statistics and Data Science at Yale University. She is also a Professor of Computer Science and a member of Yale’s Institute for Foundations of Data Science. She received her bachelor’s degree in electronic engineering with honors from Tsinghua University and her master’s and doctoral degrees in electrical engineering from Princeton University. Motivated by applications in science and engineering, her research focuses on the theoretical and algorithmic foundations of data science, generative AI, reinforcement learning, and signal processing. Her honors include the Presidential Early Career Award for Scientists and Engineers (PECASE), the SIAM Activity Group on Imaging Science Best Paper Prize, and the IEEE Signal Processing Society Young Author Best Paper Award. She also received the inaugural IEEE Signal Processing Society Early Career Technical Achievement Award for her contributions to high-dimensional structured signal processing. She was elected an IEEE Fellow in 2023 for her contributions to statistical signal processing with low-dimensional structures."
talkInfoUrl: "https://mp.weixin.qq.com/s/-frSbw4igngytMaslsUOQw"
recordings: [{"platform":"bilibili","url":"https://www.bilibili.com/video/BV1RZkCz6EBG/"},{"platform":"youtube","url":"https://youtu.be/5fWf--SA6Es"}]
tags: ["Foundation Models","Transformers","Diffusion Models","Mathematical Theory"]
---
