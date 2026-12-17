---
title: Leaderboards for Dynamic Link Property Prediction
permalink: /docs/leader_linkprop/
---

### Check leaderboards for
#### - [tgbl-wiki-v2](#tgbl-wiki-v2)
#### - [tgbl-review-v2](#tgbl-review-v2)
#### - [tgbl-coin-v2](#tgbl-coin-v2)
#### - [tgbl-comment](#tgbl-comment)
#### - [tgbl-flight-v2](#tgbl-flight-v2)

The **bold** method name indicates that the implementation is **official** (by the author of the original paper). <br/>
**Package** denotes the required package version for each dataset to be eligible for the leaderboard.


<a name="tgbl-wiki-v2"/>
-------

### Leaderboard for [tgbl-wiki-v2](../linkprop/#tgbl-wiki-v2)
##### **Please update your package >= `0.7.5`**. In version 2 of `tgbl-wiki`, we have included all possible negative destinations for each positive edge thus increasing the task difficulty.  For submissions, please submit to this version.  Previous version of the dataset leaderboard is [tgbl-wiki-v1](../leader_linkprop_old/#tgbl-wiki-v1). The MRR score on the test and validation sets. The higher, the better.

#### Package: >=0.7.5

| Rank  | Method | Test MRR | Validation MRR | Contact | References | Date 
|:----:|:-----:|:------:|:-----:|:-----:|:-----:|-----:|
|  1 |  **PagePulse [per-timestamp]**  | 0.841 ± 0.001 | 0.857 ± 0.001 |[Arnav Singh (Independent researcher)](mailto:urs.arnavsingh@gmail.com) | [Paper](https://github.com/Arnav66692/pagepulse-tgb/blob/main/REPORT.md), [Code](https://github.com/Arnav66692/pagepulse-tgb) | December 16th, 2026 |
|  2  |  **ClockRace (Hypersleep) [per-timestamp]**  | 0.835 ± 0.001 | 0.852 ± 0.001 |[Tero Keski-Valkama (Hypersleep)](mailto:tero.keski-valkama@hypersleep.ai) | [Paper](https://arxiv.org/abs/2611.35910), [Code](https://github.com/Hypersleep-ai/clockrace-tgb) | December 16th, 2026 |
|  3  |  **TRACE [per-timestamp]**  | 0.833 ± 0.001 | 0.849 ± 0.001 | [Ken Wu (Independent researcher)](mailto:wooqianghao@gmail.com) | [Paper](https://github.com/KenWuqianghao/trace-tgb/blob/main/report/TRACE-report.pdf), [Code](https://github.com/KenWuqianghao/trace-tgb) | Nov. 13th, 2026 |
|  4  |  **TPNet**  | 0.827 ± 0.001  | 0.842 ± 0.001 | [Xiaodong Lu (Beihang University)](mailto:xiaodonglu@buaa.edu.cn) | [Paper](https://proceedings.neurips.cc/paper_files/paper/2024/file/ff7bf6014f7826da531aa50f4538ee19-Paper-Conference.pdf), [Code](https://github.com/lxd99/TGB_TPNet) | August 14th, 2025 |
|  5  |  **Heuristic(LocalGlobal)**  | 0.821  | 0.842 | [King AI Labs team](mailto:ai-labs@king.com) | [Paper](https://proceedings.mlr.press/v296/cornell25a.html), [Code](https://github.com/king/graph-heuristics) | January 20th, 2026 |
|  6  |  **HyperEvent**  | 0.810 ± 0.002  | 0.824 ± 0.002 | [Jian Gao (Xidian)](mailto:gaojian@xidian.edu.cn) | [Paper](https://arxiv.org/abs/2507.11836), [Code](https://github.com/jianjianGJ/HyperEvent) | August 14th, 2025 |
|  7  |  **DyGFormer**  | 0.798 ± 0.004   | 0.816 ± 0.005 | [Le Yu (Beihang University)](mailto:yule@buaa.edu.cn) | [Paper](https://openreview.net/forum?id=xHNzWHbklj), [Code](https://github.com/yule-BUAA/DyGLib_TGB) | August 22nd, 2023 |
|  8  |  **NAT**  | 0.749 ± 0.010   | 0.773 ± 0.011 | [TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://openreview.net/pdf?id=EPUtNe7a9ta), [Code](https://github.com/shenyangHuang/TGB) | August 22nd, 2023 |
|  9  |  **Base3**  | 0.743 | 0.727 | [Emma Kondrup (Mila)](mailto:emmakndp@gmail.com) | [Paper](https://www.arxiv.org/abs/2506.12764), [Code](https://github.com/ekmpa/Base3) | August 14th, 2025 |
|  10  |  **DyGMamba**  | 0.739 ± 0.009   | 0.763 ± 0.010 | [Zifeng Ding (University of Cambridge)](mailto:zd320@cam.ac.uk) | [Paper](https://arxiv.org/pdf/2408.04713), [Code](https://github.com/hdghdAFS/TGB_Baselines) | August 14th, 2025 |
|  11 |  **TNCN**  | 0.718 ± 0.001   | 0.741 ± 0.001 | [Xiaohui Zhang (PKU)](mailto:huihuang@stu.pku.edu.cn) | [Paper](https://arxiv.org/pdf/2406.07926), [Code](https://github.com/GraphPKU/TNCN) | August 25th, 2024 |
|  12  |  **CAWN**  | 0.711 ± 0.006   | 0.743 ± 0.004 | [TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](http://snap.stanford.edu/caw/), [Code](https://github.com/shenyangHuang/TGB) | July 27th, 2023 |
|  13  |  **CTAN**  | 0.668 ± 0.007 | - | [Alessio Gravina (University of Pisa)](mailto:alessio.gravina@di.unipi.it) | [Paper](https://proceedings.mlr.press/v235/gravina24a.html), [Code](https://github.com/gravins/non-dissipative-propagation-CTDGs/tree/main?tab=readme-ov-file) | May 26th, 2025 |
|  14  |  **EdgeBank(tw)**  | 0.571   | 0.600 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://openreview.net/forum?id=1GVpwr2Tfdg), [Code](https://github.com/shenyangHuang/TGB) | July 27th, 2023 |
|  15  |  **EdgeBank(unlimited)**  |  0.495   |  0.527 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://openreview.net/forum?id=1GVpwr2Tfdg), [Code](https://github.com/shenyangHuang/TGB) | July 27th, 2023 |
|  16  |  **HTGN(UTG)**  |  0.464 ± 0.005 |  0.523 ± 0.005 |[Shenyang Huang (McGill University)](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://openreview.net/forum?id=ZKHV6Cpsxg), [Code](https://github.com/shenyangHuang/UTG) | Feb 27th, 2025 |
|  17  |  **EGCNo(UTG)**  |  0.398 ± 0.007 |  0.453 ± 0.006  |[Shenyang Huang (McGill University)](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://openreview.net/forum?id=ZKHV6Cpsxg), [Code](https://github.com/shenyangHuang/UTG) | Feb 27th, 2025 |
|  18  |  **TGN**  | 0.396 ± 0.060   | 0.435 ± 0.069 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://arxiv.org/abs/2006.10637), [Code](https://github.com/shenyangHuang/TGB) | August 7th, 2023 |
|  19  |  **GCLSTM(UTG)**  |  0.374 ± 0.010 |  0.421 ± 0.003  |[Shenyang Huang (McGill University)](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://openreview.net/forum?id=ZKHV6Cpsxg), [Code](https://github.com/shenyangHuang/UTG) | Feb 27th, 2025 |
|  20  |  **GCN(UTG)**  |  0.336 ± 0.009 |  0.404 ± 0.008  |[Shenyang Huang (McGill University)](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://openreview.net/forum?id=ZKHV6Cpsxg), [Code](https://github.com/shenyangHuang/UTG) | Feb 27th, 2025 |
|  21  |  **TCL**  | 0.207 ± 0.025   | 0.198 ± 0.016 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://arxiv.org/abs/2105.07944), [Code](https://github.com/shenyangHuang/TGB) | July 27th, 2023 |
|  22  |  **TGAT**  | 0.141 ± 0.007   | 0.131 ± 0.008 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://arxiv.org/pdf/2002.07962.pdf), [Code](https://github.com/shenyangHuang/TGB) | August 22th, 2023 |
|  23  |  **GraphMixer**  | 0.118 ± 0.002   | 0.113 ± 0.003 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://openreview.net/forum?id=ayPPc0SyLv1), [Code](https://github.com/shenyangHuang/TGB) | August 7th, 2023 |
|  24  |  **DyRep**  | 0.050 ± 0.017   | 0.072 ± 0.009 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://openreview.net/forum?id=HyePrhR5KX), [Code](https://github.com/shenyangHuang/TGB) | July 27th, 2023 |

<!-- |  6  |  **TGR-TGN**  | 0.589 ± 0.048  | 0.642 ± 0.047 |[Katarina Petrović (University of Oxford)](mailto:katarina.petrovic@st-hildas.ox.ac.uk) | [Paper](https://arxiv.org/abs/2406.02362), [Code](https://github.com/kpetrovicc/TGR) | October 23rd, 2024 -->
<!-- |  3  |  **TGR-TNCN**  | 0.724 ± 0.011  | 0.751 ± 0.005 |[Katarina Petrović (University of Oxford)](mailto:katarina.petrovic@st-hildas.ox.ac.uk) | [Paper](https://arxiv.org/abs/2406.02362), [Code](https://github.com/kpetrovicc/TGR) | October 23rd, 2024 -->



<a name="tgbl-review-v2"/>
-------

### Leaderboard for [tgbl-review-v2](../linkprop/#tgbl-review-v2)
##### **Please update your package >= `0.7.5`**. In version 2 of `tgbl-review`, we have included 100 negative destinations for each positive edge thus increasing the task difficulty. For submissions, please submit to this version.  Previous version of the dataset leaderboard is [tgbl-review-v1](../leader_linkprop_old/#tgbl-review-v1). The MRR score on the test and validation sets. The higher, the better. 

#### Package: >=0.7.5

| Rank  | Method | Test MRR | Validation MRR | Contact | References | Date 
|:----:|:-----:|:------:|:-----:|:-----:|:-----:|-----:|
|  1  |  **ClockRace (Hypersleep) [per-timestamp]**  | 0.540 ± 0.001 | 0.488 ± 0.001 |[Tero Keski-Valkama (Hypersleep)](mailto:tero.keski-valkama@hypersleep.ai) | [Paper](https://arxiv.org/abs/2611.35910), [Code](https://github.com/Hypersleep-ai/clockrace-tgb) | December 16th, 2026 |
|  2  |  **GraphMixer**  | 0.521 ± 0.015   | 0.428 ± 0.019 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://openreview.net/forum?id=ayPPc0SyLv1), [Code](https://github.com/shenyangHuang/TGB) | July 27th, 2023 |
|  3  |  **CTAN**  | 0.405 ± 0.004 | - | [Alessio Gravina (University of Pisa)](mailto:alessio.gravina@di.unipi.it) | [Paper](https://proceedings.mlr.press/v235/gravina24a.html), [Code](https://github.com/gravins/non-dissipative-propagation-CTDGs/tree/main?tab=readme-ov-file) | May 26th, 2025 |
|  4 |  **TNCN**  | 0.377 ± 0.010   | 0.325 ± 0.003 | [Xiaohui Zhang (PKU)](mailto:huihuang@stu.pku.edu.cn) | [Paper](https://arxiv.org/pdf/2406.07926), [Code](https://github.com/GraphPKU/TNCN) | August 25th, 2024 |
|  5  |  **TGAT**  | 0.355 ± 0.012   | 0.324 ± 0.006 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://arxiv.org/pdf/2002.07962.pdf), [Code](https://github.com/shenyangHuang/TGB) | August 22th, 2023 |
|  6  |  **TGN**  | 0.349 ± 0.020   | 0.313 ± 0.012 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://arxiv.org/abs/2006.10637), [Code](https://github.com/shenyangHuang/TGB) | July 27th, 2023 |
|  7  |  **NAT**  | 0.341 ± 0.020   | 0.302 ± 0.011 | [TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://openreview.net/pdf?id=EPUtNe7a9ta), [Code](https://github.com/shenyangHuang/TGB) | August 22nd, 2023 |
|  8  |  **DyGFormer**  | 0.224 ± 0.015   | 0.219 ± 0.017 | [Le Yu (Beihang University)](mailto:yule@buaa.edu.cn) | [Paper](https://openreview.net/forum?id=xHNzWHbklj), [Code](https://github.com/yule-BUAA/DyGLib_TGB) | September 21st, 2023 |
|  9  |  **DyRep**  | 0.220 ± 0.030   | 0.216 ± 0.031 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://openreview.net/forum?id=HyePrhR5KX), [Code](https://github.com/shenyangHuang/TGB) | July 27th, 2023 |
|  10  |  **EGCNo(UTG)**  |  0.195 ± 0.001 |  0.156 ± 0.001  |[Shenyang Huang (McGill University)](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://openreview.net/forum?id=ZKHV6Cpsxg), [Code](https://github.com/shenyangHuang/UTG) | Feb 27th, 2025 |
|  11  |  **CAWN**  | 0.193 ± 0.001   | 0.200 ± 0.001 | [TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](http://snap.stanford.edu/caw/), [Code](https://github.com/shenyangHuang/TGB) | July 27th, 2023 |
|  12  |  **TCL**  | 0.193 ± 0.009   | 0.199 ± 0.007 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://arxiv.org/abs/2105.07944), [Code](https://github.com/shenyangHuang/TGB) | July 27th, 2023 |
|  13  |  **GCN(UTG)**  |  0.186 ± 0.002 |  0.200 ± 0.002  |[Shenyang Huang (McGill University)](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://openreview.net/forum?id=ZKHV6Cpsxg), [Code](https://github.com/shenyangHuang/UTG) | Feb 27th, 2025 |
|  14  |  **Base3**  | 0.108 | 0.101 | [Emma Kondrup (Mila)](mailto:emmakndp@gmail.com) | [Paper](https://www.arxiv.org/abs/2506.12764), [Code](https://github.com/ekmpa/Base3) | August 14th, 2025 |
|  15  |  **HTGN(UTG)**  |  0.104 ± 0.002 |  0.097 ± 0.002 |[Shenyang Huang (McGill University)](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://openreview.net/forum?id=ZKHV6Cpsxg), [Code](https://github.com/shenyangHuang/UTG) | Feb 27th, 2025 |
|  16  |  **GCLSTM(UTG)**  |  0.095 ± 0.002 |  0.098 ± 0.002  |[Shenyang Huang (McGill University)](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://openreview.net/forum?id=ZKHV6Cpsxg), [Code](https://github.com/shenyangHuang/UTG) | Feb 27th, 2025 |
|  17  |  **EdgeBank(tw)**  | 0.025   | 0.024 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://openreview.net/forum?id=1GVpwr2Tfdg), [Code](https://github.com/shenyangHuang/TGB) | July 27th, 2023 |
|  18  |  **EdgeBank(unlimited)**  | 0.023   | 0.023 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://openreview.net/forum?id=1GVpwr2Tfdg), [Code](https://github.com/shenyangHuang/TGB) | July 27th, 2023 |


<!-- 
<a name="tgbl-review-v3"/>
-------

### Leaderboard for [tgbl-review-v2](../linkprop/#tgbl-review-v2)
##### **Please update your package >= `0.7.5`**. In version 2 of `tgbl-review`, we have included 100 negative destinations for each positive edge thus increasing the task difficulty. For submissions, please submit to this version.  Previous version of the dataset leaderboard is [tgbl-review-v1](../leader_linkprop_old/#tgbl-review-v1). The MRR score on the test and validation sets. The higher, the better. 

#### Package: >=0.7.5

| Rank  | Method | Test MRR | Validation MRR | Contact | References | Date 
|:----:|:-----:|:------:|:-----:|:-----:|:-----:|-----:|
|  1  |  **Heuristic(WindowedGlobalPopularity)**  | 0.427  | 0.350 | [Oleg Smirnov (Microsoft)](mailto:oleg.smirnov@microsoft.com) | [Paper](https://proceedings.mlr.press/v296/cornell25a.html), [Code](https://github.com/king/graph-heuristics) | January 20th, 2026 |
|  2  |  **TPNet**  | 0.359 ± 0.005  | 0.219 ± 0.012 | [Xiaodong Lu (Beihang University)](mailto:xiaodonglu@buaa.edu.cn) | [Paper](https://proceedings.neurips.cc/paper_files/paper/2024/file/ff7bf6014f7826da531aa50f4538ee19-Paper-Conference.pdf), [Code](https://github.com/lxd99/TGB_TPNet
) | August 14th, 2025 |

 -->



<a name="tgbl-coin-v2"/>
-------

### Leaderboard for [tgbl-coin-v2](../linkprop/#tgbl-coin-v2)
##### **Please update your package >= `0.9.0`**. In version 2 of `tgbl-coin`, we fixed an error where a small portion of edges are not sorted chronologically. For submissions, please submit to this version.  Previous version of the dataset leaderboard is [tgbl-coin-v1](../leader_linkprop_old/#tgbl-coin-v1). The MRR score on the test and validation sets. The higher, the better. 


#### Package: >=0.9.0

| Rank  | Method | Test MRR | Validation MRR | Contact | References | Date 
|:----:|:-----:|:------:|:-----:|:-----:|:-----:|-----:|
|  1  |  **ClockRace (Hypersleep) [per-timestamp]**  | 0.869 ± 0.001 | 0.854 ± 0.001 |[Tero Keski-Valkama (Hypersleep)](mailto:tero.keski-valkama@hypersleep.ai) | [Paper](https://arxiv.org/abs/2611.35910), [Code](https://github.com/Hypersleep-ai/clockrace-tgb) | December 16th, 2026 |
|  2  |  **TPNet**  | 0.832 ± 0.001  | 0.796 ± 0.0035 | [Xiaodong Lu (Beihang University)](mailto:xiaodonglu@buaa.edu.cn) | [Paper](https://proceedings.neurips.cc/paper_files/paper/2024/file/ff7bf6014f7826da531aa50f4538ee19-Paper-Conference.pdf), [Code](https://github.com/lxd99/TGB_TPNet) | August 14th, 2025 |
|  3  |  **Heuristic(LocalRecencyLocalPopularity)**  | 0.774  | 0.743 | [King AI Labs team](mailto:ai-labs@king.com) | [Paper](https://proceedings.mlr.press/v296/cornell25a.html), [Code](https://github.com/king/graph-heuristics) | January 20th, 2026 |
|  4  |  **HyperEvent**  | 0.773 ± 0.002  | 0.750 ± 0.002 | [Jian Gao (Xidian)](mailto:gaojian@xidian.edu.cn) | [Paper](https://arxiv.org/abs/2507.11836), [Code](https://github.com/jianjianGJ/HyperEvent) | August 14th, 2025 |
|  5  |  **TNCN**  | 0.762 ± 0.004   | 0.740 ± 0.002 | [Xiaohui Zhang (PKU)](mailto:huihuang@stu.pku.edu.cn) | [Paper](https://arxiv.org/pdf/2406.07926), [Code](https://github.com/GraphPKU/TNCN) | August 25th, 2024 |
|  6  |  **DyGFormer**  | 0.752 ± 0.004   | 0.730 ± 0.002 | [Le Yu (Beihang University)](mailto:yule@buaa.edu.cn) | [Paper](https://openreview.net/forum?id=xHNzWHbklj), [Code](https://github.com/yule-BUAA/DyGLib_TGB) | November 2nd, 2023 |
|  7  |  **CTAN**  | 0.748 ± 0.004 | - | [Alessio Gravina (University of Pisa)](mailto:alessio.gravina@di.unipi.it) | [Paper](https://proceedings.mlr.press/v235/gravina24a.html), [Code](https://github.com/gravins/non-dissipative-propagation-CTDGs/tree/main?tab=readme-ov-file) | May 26th, 2025 |
|  8  |  **TGN**  | 0.586 ± 0.037   | 0.607 ± 0.014 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://arxiv.org/abs/2006.10637), [Code](https://github.com/shenyangHuang/TGB) | September 27th, 2023 |
|  9  |  **EdgeBank(tw)**  | 0.580   |   0.492 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://openreview.net/forum?id=1GVpwr2Tfdg), [Code](https://github.com/shenyangHuang/TGB) | September 27th, 2023 |
|  10  |  **DyRep**  | 0.452 ± 0.046   | 0.512 ± 0.014 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://openreview.net/forum?id=HyePrhR5KX), [Code](https://github.com/shenyangHuang/TGB) | September 27th, 2023 |
|  11  |  **EdgeBank(unlimited)**  | 0.359   |  0.315 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://openreview.net/forum?id=1GVpwr2Tfdg), [Code](https://github.com/shenyangHuang/TGB) | September 27th, 2023 |

<!-- |  1  |  **TGR-TNCN**  | 0.783 ± 0.033  | 0.769 ± 0.025 |[Katarina Petrović (University of Oxford)](mailto:katarina.petrovic@st-hildas.ox.ac.uk) | [Paper](https://arxiv.org/abs/2406.02362), [Code](https://github.com/kpetrovicc/TGR) | October 23rd, 2024 -->

<!-- |  3  |  **TGR-TGN**  | 0.755 ±  0.088  | 0.734 ± 0.082 |[Katarina Petrović (University of Oxford)](mailto:katarina.petrovic@st-hildas.ox.ac.uk) | [Paper](https://arxiv.org/abs/2406.02362), [Code](https://github.com/kpetrovicc/TGR) | October 23rd, 2024 -->


<a name="tgbl-comment"/>
-------

### Leaderboard for [tgbl-comment](../linkprop/#tgbl-comment)
##### The MRR score on the test and validation sets. The higher, the better.

#### Package: >=0.7.5

| Rank  | Method | Test MRR | Validation MRR | Contact | References | Date 
|:----:|:-----:|:------:|:-----:|:-----:|:-----:|-----:|
|  1  |  **TPNet**  | 0.825 ± 0.006  | 0.769 ± 0.011 | [Xiaodong Lu (Beihang University)](mailto:xiaodonglu@buaa.edu.cn) | [Paper](https://proceedings.neurips.cc/paper_files/paper/2024/file/ff7bf6014f7826da531aa50f4538ee19-Paper-Conference.pdf), [Code](https://github.com/lxd99/TGB_TPNet) | August 14th, 2025 |
|  2  |  **HyperEvent**  | 0.760 ± 0.002  | 0.715 ± 0.003 | [Jian Gao (Xidian)](mailto:gaojian@xidian.edu.cn) | [Paper](https://arxiv.org/abs/2507.11836), [Code](https://github.com/jianjianGJ/HyperEvent) | August 14th, 2025 |
|  3  |  **Heuristic(GlobalRecency)**  | 0.723  | 0.684 | [King AI Labs team](mailto:ai-labs@king.com) | [Paper](https://proceedings.mlr.press/v296/cornell25a.html), [Code](https://github.com/king/graph-heuristics) | January 20th, 2026 |
|  4  |  **TNCN**  | 0.697 ± 0.006   | 0.643 ± 0.003 | [Xiaohui Zhang (PKU)](mailto:huihuang@stu.pku.edu.cn) | [Paper](https://arxiv.org/pdf/2406.07926), [Code](https://github.com/GraphPKU/TNCN) | August 25th, 2024 |
|  5  |  **CTAN**  | 0.671 ± 0.067 | - | [Alessio Gravina (University of Pisa)](mailto:alessio.gravina@di.unipi.it) | [Paper](https://proceedings.mlr.press/v235/gravina24a.html), [Code](https://github.com/gravins/non-dissipative-propagation-CTDGs/tree/main?tab=readme-ov-file) | May 26th, 2025 |
|  6  |  **DyGFormer**  | 0.670 ± 0.001   | 0.613 ± 0.003 | [Le Yu (Beihang University)](mailto:yule@buaa.edu.cn) | [Paper](https://openreview.net/forum?id=xHNzWHbklj), [Code](https://github.com/yule-BUAA/DyGLib_TGB) | September 21st, 2023 |
|  7  |  **Base3**  | 0.4492 | 0.4257 | [Emma Kondrup (Mila)](mailto:emmakndp@gmail.com) | [Paper](https://www.arxiv.org/abs/2506.12764), [Code](https://github.com/ekmpa/Base3) | August 14th, 2025 |
|  8  |  **TGN**  | 0.379 ± 0.021  | 0.356 ± 0.019 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://arxiv.org/abs/2006.10637), [Code](https://github.com/shenyangHuang/TGB) | June 7th, 2023 |
|  9  |  **DyRep**  | 0.289 ± 0.033   | 0.291 ± 0.028 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://openreview.net/forum?id=HyePrhR5KX), [Code](https://github.com/shenyangHuang/TGB) | June 7th, 2023 |
|  10  |  **EdgeBank(tw)**  | 0.149   |  0.124 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://openreview.net/forum?id=1GVpwr2Tfdg), [Code](https://github.com/shenyangHuang/TGB) | June 7th, 2023 |
|  11  |  **EdgeBank(unlimited)**  | 0.129  |  0.109 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://openreview.net/forum?id=1GVpwr2Tfdg), [Code](https://github.com/shenyangHuang/TGB) | June 7th, 2023 |




<!-- |  1  |  **TGR-TNCN**  | 0.891 ± 0.056  | 0.899 ± 0.014 |[Katarina Petrović (University of Oxford)](mailto:katarina.petrovic@st-hildas.ox.ac.uk) | [Paper](https://arxiv.org/abs/2406.02362), [Code](https://github.com/kpetrovicc/TGR) | October 23rd, 2024
|  2  |  **TGR-TGN**  | 0.836 ±  0.079  | 0.826 ± 0.091 |[Katarina Petrović (University of Oxford)](mailto:katarina.petrovic@st-hildas.ox.ac.uk) | [Paper](https://arxiv.org/abs/2406.02362), [Code](https://github.com/kpetrovicc/TGR) | October 23rd, 2024 -->



<a name="tgbl-flight-v2"/>
-------

### Leaderboard for [tgbl-flight-v2](../linkprop/#tgbl-flight-v2)
##### **Please update your package >= `0.9.2`**. In version 2 of `tgbl-flight`, we fixed an error where a small portion of edges are not sorted chronologically. For submissions, please submit to this version.  Previous version of the dataset leaderboard is [tgbl-flight-v1](../leader_linkprop_old/#tgbl-flight-v1). The MRR score on the test and validation sets. The higher, the better. 

#### Package: >=0.9.2

| Rank  | Method | Test MRR | Validation MRR | Contact | References | Date 
|:----:|:-----:|:------:|:-----:|:-----:|:-----:|-----:|
|  1 |  **Route Memory**  | 0.916 ± 0.001 | 0.919 ± 0.001 |[Arnav Singh (Independent researcher)](mailto:urs.arnavsingh@gmail.com) | [Paper](https://github.com/Arnav66692/tgbl-flight-route-memory/blob/0d92eb8b5794a94ed31e4ddaf39215f826594f90/REPORT.md), [Code](https://github.com/Arnav66692/tgbl-flight-route-memory) | December 16th, 2026 |
|  2  |  **ClockRace (Hypersleep) [per-timestamp]**  | 0.909 ± 0.001 | 0.915 ± 0.001 |[Tero Keski-Valkama (Hypersleep)](mailto:tero.keski-valkama@hypersleep.ai) | [Paper](https://arxiv.org/abs/2611.35910), [Code](https://github.com/Hypersleep-ai/clockrace-tgb) | December 16th, 2026 |
|  3  |  **TPNet**  | 0.884 ± 0.001  | 0.892 ± 0.001 | [Xiaodong Lu (Beihang University)](mailto:xiaodonglu@buaa.edu.cn) | [Paper](https://proceedings.neurips.cc/paper_files/paper/2024/file/ff7bf6014f7826da531aa50f4538ee19-Paper-Conference.pdf), [Code](https://github.com/lxd99/TGB_TPNet) | August 14th, 2025 |
|  4  |  **Heuristic(LocalRecencyLocalPopularity)**  | 0.878  | 0.884 | [King AI Labs team](mailto:ai-labs@king.com) | [Paper](https://proceedings.mlr.press/v296/cornell25a.html), [Code](https://github.com/king/graph-heuristics) | January 20th, 2026 |
|  5  |  **HyperEvent**  | 0.877 ± 0.003  | 0.885 ± 0.003 | [Jian Gao (Xidian)](mailto:gaojian@xidian.edu.cn) | [Paper](https://arxiv.org/abs/2507.11836), [Code](https://github.com/jianjianGJ/HyperEvent) | August 14th, 2025 |
|  6  |  **TNCN**  | 0.820 ± 0.004   | 0.831 ± 0.003 | [Xiaohui Zhang (PKU)](mailto:huihuang@stu.pku.edu.cn) | [Paper](https://arxiv.org/pdf/2406.07926), [Code](https://github.com/GraphPKU/TNCN) | August 25th, 2024 |
|  7  |  **TGN**  | 0.705 ± 0.020  | 0.731 ± 0.010 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://arxiv.org/abs/2006.10637), [Code](https://github.com/shenyangHuang/TGB) | September 27th, 2023 |
|  8  |  **DyRep**  | 0.556 ± 0.014   | 0.573 ± 0.013 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://openreview.net/forum?id=HyePrhR5KX), [Code](https://github.com/shenyangHuang/TGB) | September 27th, 2023 |
|  9  |  **EdgeBank(tw)**  | 0.387   |  0.363 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://openreview.net/forum?id=1GVpwr2Tfdg), [Code](https://github.com/shenyangHuang/TGB) | September 27th, 2023 |
|  10  |  **EdgeBank(unlimited)**  | 0.167  |  0.166 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://openreview.net/forum?id=1GVpwr2Tfdg), [Code](https://github.com/shenyangHuang/TGB) | September 27th, 2023 |


<!-- |  1  |  **TGR-TNCN**  | 0.851 ± 0.011  | 0.854 ± 0.014 |[Katarina Petrović (University of Oxford)](mailto:katarina.petrovic@st-hildas.ox.ac.uk) | [Paper](https://arxiv.org/abs/2406.02362), [Code](https://github.com/kpetrovicc/TGR) | October 23rd, 2024 -->
<!-- |  3  |  **TGR-TGN**  | 0.814 ±  0.023  | 0.818 ± 0.018 |[Katarina Petrović (University of Oxford)](mailto:katarina.petrovic@st-hildas.ox.ac.uk) | [Paper](https://arxiv.org/abs/2406.02362), [Code](https://github.com/kpetrovicc/TGR) | October 23rd, 2024 -->

