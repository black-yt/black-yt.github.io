# <i class="fas fa-newspaper section-icon"></i> News

{% capture news_items %}
- *2026.12:* I was invited to give a talk titled *[Environment Synthesis for Training Agents in Recursive Self-Improvement (RSI)](https://mp.weixin.qq.com/s/Y0b7bwz4oSSZgwigpqaQEw)* at the 2026 China AI Agent Conference in Beijing.

- *2026.12:* Our paper *[ResearchClawBench](https://internscience.github.io/ResearchClawBench-Home/)* was accepted at **AAAI 2027**.

- *2026.11:* We released *[Sage-S2.1-Flash](https://internlm.github.io/Sage-S2.1-Flash/)*, a frontier multimodal agent model with **<span class="highlight-red">320B parameters</span>**, built for challenging scientific research.

- *2026.11:* I was interviewed by [CCTV-13](https://tv.cctv.com/2026/11/04/VIDE4oxNZ2qi1xmzRdxa7k8B261104.shtml) about how large AI models achieve recursive self-improvement (RSI).

- *2026.09:* Introducing *[Atria Dawn Preview: From Research Questions to Verifiable Results](https://atria-asi.ai/)*. Atria Dawn Preview is an agentic foundation model built on **GLM-5.2**, with **<span class="highlight-red">744 B parameters</span>**. Designed for long-horizon tasks, it helps researchers and engineers turn open-ended questions into executable, verifiable, and reproducible outcomes.

- *2026.03:* *[ResearchClawBench](https://internscience.github.io/ResearchClawBench-Home/)* is released — an end-to-end benchmark with 40 tasks across 10 domains, evaluating whether AI coding agents can independently conduct research, from **<span class="highlight-red">Re-Discovery</span>** to **<span class="highlight-red">New-Discovery</span>**.

- *2026.01:* Four papers were accepted at ICLR 2026, including two first-author papers: *[Eigen-Agent](https://arxiv.org/pdf/2509.21193)* and *[EarthSE](https://arxiv.org/pdf/2505.17139)* 🎉.

- *2026.01:* Introducing *[Iris](https://github.com/black-yt/IrisGUI)*, a desktop GUI Agent that is simple to start but powerful enough to execute any workflow you need.

- *2025.12:* Our large-scale benchmark *[SGI-Bench](https://internscience.github.io/SGI-Page/)* is released 👏 —— a comprehensive report of over **<span class="highlight-red">150</span>** pages co-authored by more than **<span class="highlight-red">100</span>** researchers, providing the most extensive evaluation to date of LLMs and Agents on **deep research**, **idea generation**, **code generation**, **multimodal reasoning**, and more. *[SGI-Bench](https://internscience.github.io/SGI-Page/)* offers a unified and rigorous framework for measuring AI systems’ automated research capabilities, marking a major milestone toward building truly automated research agents.

- *2025.10:* Our new paper on multi-agent reasoning, *[Eigen-Agent: Adaptive Multi-Agent Refinement with Monitor-Based RAG for Scientific Reasoning](https://arxiv.org/pdf/2509.21193)* reached **<span class="highlight-red">36w views</span>** on [BiliBili](https://www.bilibili.com/video/BV1own2zFEf7/?share_source=copy_web&vd_source=7b9d898a8c3bbebf65c411956ed7f8ce)!

- *2025.10:* Our new paper on multi-agent reasoning, *[Eigen-Agent: Adaptive Multi-Agent Refinement with Monitor-Based RAG for Scientific Reasoning](https://arxiv.org/pdf/2509.21193)* achieves **<span class="highlight-red">60%+</span>** score on [Humanity's Last Exam (HLE)](https://lastexam.ai/) benchmark, establishing a **<span class="highlight-red">new SOTA on HLE</span>**.

- *2025.09:* Two papers were accepted at NeurIPS 2025.

- *2025.08:* During my first year of PhD, my personal [Google Scholar](https://scholar.google.com/citations?user=lmCL5xQAAAAJ&hl=zh-CN&oi=ao) citations exceeded 100 🎉.

- *2025.06:* *[InfGen: A Resolution-Agnostic Paradigm for Scalable Image Synthesis](https://openaccess.thecvf.com/content/ICCV2025/papers/Han_InfGen_A_Resolution-Agnostic_Paradigm_for_Scalable_Image_Synthesis_ICCV_2025_paper.pdf)* was accepted at ICCV 2025.

- *2025.06:* Our website [PrismaX](https://discovery.intern-ai.org.cn/sciprismax), an evaluation-driven platform for AI scientific discovery, is launched 🎉.

- *2024.09:* *[Generalizing Weather Forecast to Fine-grained Temporal Scales via Physics-AI Hybrid Modeling](https://proceedings.neurips.cc/paper_files/paper/2024/file/298c3e32d7d402189444be2ff5d19979-Paper-Conference.pdf)* (first author) was accepted at NeurIPS 2024.

- *2024.05:* *[CasCast: Skillful High-resolution Precipitation Nowcasting via Cascaded Modelling](https://openreview.net/pdf?id=YuNFJSEkTi)* was accepted at ICML 2024.
{% endcapture %}

<div class="news-wrapper">
  <div class="news-content" id="newsContent">
    {{ news_items | markdownify }}
  </div>
  <div class="news-toggle-container">
    <button class="seg-toggle-btn" id="newsToggleBtn">
      <span>Show More</span>
      <i class="fas fa-chevron-down news-toggle-icon"></i>
    </button>
  </div>
</div>
