---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>
# About me
Weikang (Zachary) is a third-year Ph.D. candidate (2023-) at [SMULL Group](https://cszhengzhang.cn/SMULL/) of [HITsz CS](http://cs.hitsz.edu.cn) advised by Prof. [Zheng Zhang](https://cszhengzhang.cn/). He received his B.S. degree in Information and Computational Science at [Harbin Institute of Technology](https://www.hit.edu.cn/) in 2023. His research interests lie in efficient training and inference algorithms for large-scale foundation models, particularly linear attentions.


# News
- *2026.12*: &nbsp;🎉🎉 Three papers are accepted to **ICLR'27**.
- *2026.09*: &nbsp;🎉🎉 "[STILL: Selecting Tokens for Intra-Layer Hybrid Attention to Linearize LLMs](https://arxiv.org/abs/2602.02180)" is accepted to **NeurIPS'26**.
- *2026.08*: &nbsp;🎉🎉 "[PolaFormer++: Polarity-Aware Linear Attention with Channel-wise Spikiness](https://ieeexplore.ieee.org/abstract/document/11657470/)" is accepted to 
IEEE Transactions on Pattern Analysis and Machine Intelligence (**TPAMI**).
- *2026.05*: &nbsp;🎉🎉 "[Norm×Direction: Restoring the Missing Query Norm in Vision Linear Attention](https://arxiv.org/abs/2506.21137)" is accepted to **ICML'26**.
- *2026.01*: &nbsp;📮📮 Our new work "[STILL: Selecting Tokens for Intra-Layer Hybrid Attention to Linearize LLMs](https://arxiv.org/abs/2602.02180)" has been uploaded to arXiv.
- *2026.01*: &nbsp;📮📮 Our new work "[MirrorLA: Reflecting Feature Map for Vision Linear Attention](https://arxiv.org/abs/2602.04346)" has been uploaded to arXiv.
- *2025.01*: &nbsp;🎉🎉 "[PolaFormer: Polarity-aware Linear Attention for Vision Transformers](https://arxiv.org/abs/2501.15061)" is accepted to **ICLR'25**. 

# Publications 

<div class='paper-box'><div class='paper-box-image'><div><div class="badge_accept">TPAMI 2026</div><img src='../images/polaTPAMI.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**PolaFormer++: Polarity-Aware Linear Attention with Channel-wise Spikiness.** [[paper](https://ieeexplore.ieee.org/abstract/document/11657470/)][[code](https://github.com/ZacharyMeng/PolaFormerPP)]

***Weikang Meng***, *Yadan Luo*, *Liangyu Huo*, *Yingjian Li*, *Yaowei Wang*, *Zheng Zhang*, *Heng Tao Shen*

This work extends our previous PolaFormer by further improving the expressiveness of polarity-aware linear attention. While PolaFormer recovers both same- and opposite-polarity query–key interactions, PolaFormer++ further addresses the overly smooth attention distributions of linear attention by introducing a **Polarity-aware Channel-wise Spiky (PaCS) feature map**, which learns channel-specific temperatures for the dual polarity flows to adaptively control attention spikiness. We further provide a theoretical analysis of how channel-wise feature mappings affect attention entropy, establishing conditions for preserving entropy-reducing behavior. Extensive experiments across image classification, detection, segmentation, super-resolution, diffusion generation, and 3D novel-view synthesis demonstrate that PolaFormer++ achieves a stronger accuracy–efficiency trade-off across diverse vision tasks.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge_accept">NeurIPS 2026</div><img src='../images/stillmainfig.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**STILL: Selecting Tokens for Intra-Layer Hybrid Attention to Linearize LLMs.** [[paper](https://arxiv.org/pdf/2602.02180)][[code](https://github.com/ZacharyMeng/STILL)]

***Weikang Meng***, *Liangyu Huo*, *Yadan Luo*, *Jiawen Guan*, *Jingyi Zhang*, *Yingjian Li*, *Zheng Zhang*

This work proposes STILL, an intra-layer hybrid attention framework to efficiently linearize pretrained LLMs while preserving their original capabilities. STILL introduces a Self-Saliency Score with strong local–global consistency to select a small set of globally important tokens for sparse softmax attention, while summarizing the remaining context with linear attention. To mitigate distribution shift during linearization, it further proposes a Norm-Preserved Feature Map (NP-Map) that decouples direction from magnitude and reinjects the pretrained norms, and adopts a unified chunk-wise (delayed) selection strategy to improve training and inference efficiency for long-context generation.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge_preprint">New Work</div><img src='../images/mirrorlamainfig.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**MirrorLA: Reflecting Feature Map for Vision Linear Attention.** [[paper](https://arxiv.org/pdf/2602.04346)]

***Weikang Meng***, *Liangyu Huo*, *Yadan Luo*, *Yaowei Wang*, *Yingjian Li*, *Zheng Zhang*

This work proposes MirrorLA, a linear attention framework that improves the expressivity of non-negative kernel feature maps by replacing passive truncation with active geometric reorientation. It introduces learnable Householder reflections to rotate informative components into the non-negative region while preserving inner-product structure, reducing information loss and stabilizing long-context behavior. MirrorLA further extends this idea with block-wise and cross-head geometric modulations, achieving stronger performance without sacrificing linear-time attention.
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge_accept">ICML 2026</div><img src='../images/nalaformermainfig.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**Norm×Direction: Restoring the Missing Query Norm in Vision Linear Attention.** [[paper](https://arxiv.org/abs/2506.21137)][[code](https://github.com/ZacharyMeng/NaLaFormer)]

***Weikang Meng***, *Yadan Luo*, *Liangyu Huo*, *Yaowei Wang*, *Xin Li*, *Zheng Zhang*

This work introduced a linear attention mechanism for Transformer-based models, called NaLaFormer. Based on the Positive Sequence Entropy (PSE), this work theoretically analysed the dynamic entropy reduction of softmax attention controlled by query norm and proposed the norm-aware kernel function. In addition, NaLaFormer utilized the Ptolemy's theorem to keep the non-negative constrain of the attention weight.
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge_accept">ICLR 2025</div><img src='../images/ICLR25mainfig.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**PolaFormer: Polarity-aware Linear Attention for Vision Transformers.** [[paper](https://arxiv.org/abs/2501.15061)][[code](https://github.com/ZacharyMeng/PolaFormer)]

***Weikang Meng***, *Yadan Luo*, *Xin Li*, *Dongmei Jiang*, *Zheng Zhang*

This work presented a novel attention mechanism with linear complexity called PolaFormer. Our PolaFormer computed the similarity in a polarity-aware form to avoid neglecting negatives, at the same time, we theoretically proposed a familty of element-wise functions to make the attention weight more spiky and employ a learnable power function for simplicity and rescaling.
</div>
</div>

# Talks
- *2025.10*: Invited interview by Vitalbridge(绿洲资本) on our ICLR 2025 paper **PolaFormer** and efficient architectures. [[Link](https://mp.weixin.qq.com/s/GHoGj-mwUYzSAdCt_Jt8eA)]

# Honors and Awards
- *2018.09*, National High School Mathematics League, Provincial first prize

# Educations
- *2023.08 - now*, Ph.D student, Harbin Institute of Technology, Shenzhen, School of Computer Science and Technology, Computer Science and Technology
- *2019.08 - 2023.07*, Undergrauate student, Harbin Institute of Technology, School of Mathematics, Information and Computational Science
- *2016.08 - 2019.07*, Harbin NO.3 High School

<div style="max-width: 320px; margin: 20px auto;">
<script src="https://statable.com/js/c5l8faaeF9/t/mw.js" data-id="3245937" data-theme="light" data-primary-color="#E11D48" data-ocean-color="#F5F6FF" data-display-mode="cities" data-stats-text-color="#3F3F46"></script>
</div>


