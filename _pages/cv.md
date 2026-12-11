---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

## Education

* Ph.D. in Computer Science, Hong Kong University of Science and Technology (HKUST), 2024-Present (HKUST NLP Group; supervisor: Professor Junxian He)
* B.Eng., Shanghai Jiao Tong University (SJTU), 2020-2024 (graduated June 2024; previously advised by Professor Junxian He during undergraduate studies at SJTU)
* Zhiyuan Honor Scholarship, Shanghai Jiao Tong University

## Research Experience

* February 2025 - Present: Research Intern, MINIMAX
* June 2024 - September 2024: Research Intern, Tencent WXG (advisor: Zifei Shan)
* June 2023 - December 2023: Research Intern, Shanghai AI Lab (advisor: Prof. Yu Cheng)

## Research Skills and Interests

* Natural language processing
* Machine learning
* LLM reasoning and reinforcement learning
* Hallucination in vision-language models (VLM)
* LLM truthfulness and interpretability

## Publications

<ul>{% assign sorted_cv_publications = site.publications | sort: "date" | reverse %}{% for post in sorted_cv_publications %}
  {% include archive-single-cv.html %}
{% endfor %}</ul>

## Contact

* Email: jliugi@connect.ust.hk
* GitHub: [Vicent0205](https://github.com/Vicent0205)
* Google Scholar: [Google Scholar profile](https://scholar.google.com/citations?hl=en&user=tbK9jl4AAAAJ&view_op=list_works&sortby=pubdate)
* X (Twitter): @junteng88716710
