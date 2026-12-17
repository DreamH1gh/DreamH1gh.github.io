---
permalink: /zh/
title: "关于我"
excerpt: "陈卉垚的个人主页"
author_profile: true
lang: zh-CN
---

我目前是[哈尔滨工业大学（深圳）](https://www.hitsz.edu.cn/index.html)计算机科学博士研究生。

我的研究主要关注利用**结构化信息**（如语义角色标注等语义结构，以及篇章层次结构）增强大语言模型，应用方向包括检索增强生成（RAG）、情感与观点分析，以及语音等多模态理解。我也关注构建**大语言模型驱动的智能体**，用于手写笔记排版、科研图表优化等任务。

欢迎就相关研究交流与探讨合作。

最新动态
======
+ 🏆 **获奖 · 2026.11** · <span title="由腾讯集团捐赠支持，在教育部科学技术与信息化司指导下，由中国教育发展基金会设立并管理，奖励博士研究生的科研创新成果。">**深圳河套学院创新突破臻益奖学金**</span>（**全学院仅三名获奖者之一**）。
+ 🎉 **论文 · 2026.11** · [SkillStrata](#paper-skillstrata) 被 **KDD 2027** 录用。
+ 🎉 **论文 · 2026.08** · [虚假评论检测综述](#paper-infofus2026) 发表于 **Information Fusion（IF 17.4）**。
+ 🎉 **论文 · 2026.07** · [语义角色标注综述](#paper-air2026) 发表于 **Artificial Intelligence Review（IF 18.8）**。
+ 🎉 **论文 · 2026.07** · [DISRetrieval](#paper-acl2026) 被 **ACL 2026** 主会长文录用，<strong style="color:darkred">Oral</strong>。
+ 🏆 **获奖 · 2026.05** · ACMMM AVI Challenge（Track 1）**第二名**。
+ 🏆 **获奖 · 2026.01** · CCF-SLAI 腾讯青云博士生论坛 **Best Research Honor**。

教育经历
======
+ 2025.09 — 至今，[深圳河套学院](https://www.slai.edu.cn/)（国家人工智能学院），LIMA 博士研究生。导师：[张民](https://zhangmin-nlp-ai.github.io/)。
+ 2025.03 — 至今，[哈尔滨工业大学（深圳）](https://www.hitsz.edu.cn/index.html)，计算机科学博士研究生。导师：[张梅山](https://zhangmeishan.github.io/)、[张民](https://zhangmin-nlp-ai.github.io/)。
+ 2021.09 — 2024.03，[天津大学](https://www.tju.edu.cn/english/index.htm)，计算机科学硕士。导师：[孙越恒](https://yhstju.github.io/Yueheng_Sun/)、[张梅山](https://zhangmeishan.github.io/)。
+ 2017.09 — 2021.06，[中南大学](https://en.csu.edu.cn/)，智能科学与技术学士。

研究与实习经历
======
+ 2025.11 — 至今，[阿里巴巴控股·爱橙科技](https://ali-home.alibaba.com/)企业智能事业部，研究实习生。
+ 2024.06 — 2024.09，浙江大学 [CAD&CG 国家重点实验室](http://www.cad.zju.edu.cn/zhongwen.html)，访问学生。
+ 2023.10 — 2025.02，哈尔滨工业大学（深圳）计算与智能研究院，研究助理。导师：[张梅山](https://zhangmeishan.github.io/)、[张民](https://zhangmin-nlp-ai.github.io/)。
+ 2023.04 — 2023.10，[阿里巴巴控股·爱橙科技](https://ali-home.alibaba.com/)企业智能事业部，研究实习生。

开源项目
======
1. **Scholar Citation Monitor** — 自动追踪 Google Scholar 引用量的 Chrome 扩展。无需打开标签页，即可在后台监控多位研究者的引用量，支持多域名，设计轻量，帮助研究者减少反复查看指标的干扰。[[GitHub]](https://github.com/DreamH1gh/Scholar-Citation-Monitor) [[Chrome 应用商店]](https://chromewebstore.google.com/detail/scholar-citation-monitor/hcmmccenfdomniepffcngceogeaajigc)
   [![GitHub Stars](https://badgen.net/github/stars/DreamH1gh/Scholar-Citation-Monitor)](https://github.com/DreamH1gh/Scholar-Citation-Monitor) [![Chrome Users](https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fchromewebstore.google.com%2Fdetail%2Fscholar-citation-monitor%2Fhcmmccenfdomniepffcngceogeaajigc%3Fhl%3Den&search=(%5B0-9%5D%5B0-9%2C.KMkm%2B%5D*)%3C%2Fspan%3E%3Cspan%5B%5E%3E%5D*%3Eusers%3C%2Fspan%3E&replace=%241&label=Chrome%20Users&logo=googlechrome&logoColor=white&color=2e7d32&cacheSeconds=86400)](https://chromewebstore.google.com/detail/scholar-citation-monitor/hcmmccenfdomniepffcngceogeaajigc)

代表性论文
======
<!-- Reuse canonical publication records; keep official titles and author names. -->
{% assign english_home = site.pages | where: 'permalink', '/' | first %}
{% assign publications = english_home.content | split: 'Selected Publications' | last | split: 'Service' | first | remove_first: '======' %}
{{ publications | replace: 'Equal Contribution.', '共同贡献。' | replace: '**Preprints**', '**预印本**' | replace: '**Conference Papers**', '**会议论文**' | replace: '**Journal Articles**', '**期刊论文**' }}

学术服务
======
**程序委员会 / 审稿人**
{% assign service = english_home.content | split: '**Program Committee / Reviewer**' | last | split: 'Awards' | first %}
{{ service }}

荣誉与奖励
======
+ 2026，<span title="由腾讯集团捐赠支持，在教育部科学技术与信息化司指导下，由中国教育发展基金会设立并管理，奖励博士研究生的科研创新成果。" style="cursor:help">深圳河套学院创新突破臻益奖学金</span>（**<span style="color:darkred">全学院仅三名获奖者之一</span>**）。
+ 2026，ACMMM AVI Challenge（Track 1）**<span style="color:darkred">第二名</span>**。
+ 2026，CCF-SLAI 腾讯青云博士生论坛 **<span style="color:darkred">Best Research Honor</span>**。
+ 2021，天津大学特等奖学金。
+ 2021，湖南省优秀毕业生。
+ 2020，山河英才奖学金（32000 余人中前 30 名）。
+ 2019，格林美创新实践奖学金（32000 余人中前 80 名）。
