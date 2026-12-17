---
title: Leaderboards for Dynamic Node Property Prediction
permalink: /docs/leader_nodeprop/
---

#### Check leaderboards for
#### - [tgbn-trade](#tgbn-trade)
#### - [tgbn-genre](#tgbn-genre)
#### - [tgbn-reddit](#tgbn-reddit)
#### - [tgbn-token](#tgbn-token)


The **bold** method name indicates that the implementation is **official** (by the author of the original paper). <br/>
**Package** denotes the required package version for each dataset to be eligible for the leaderboard.

**Note that the evaluation metric computation has been updated in versioin `0.8.0`, please refer to the [`examples/nodeproppred/`](https://github.com/shenyangHuang/TGB/tree/main/examples/nodeproppred) folder to see corrected metric computations.**

For previous version of leaderboards, please see [the link](../leader_nodeprop_old/)

<a name="tgbn-trade"/>
-------

### Leaderboard for [tgbn-trade](../nodeprop/#tgbn-trade)
##### The MRR score on the test and validation sets. The higher, the better.

#### Package: >=0.8.0

| Rank  | Method | Test NDCG@10  | Validation NDCG@10  | Contact | References | Date 
|:----:|:-----:|:------:|:-----:|:-----:|:-----:|-----:|
|  1 |  **Trade Residual Ranker**  | 0.870 ± 0.001 | 0.877 ± 0.001 |[Arnav Singh (Independent researcher)](mailto:urs.arnavsingh@gmail.com) | [Paper](https://github.com/Arnav66692/tgbn-trade-residual/blob/e715efcb837ad7009716daf1db7194f51ec90016/REPORT.md), [Code](https://github.com/Arnav66692/tgbn-trade-residual) | December 16th, 2026 |
|  2  |  **ClockRace (Hypersleep)**  | 0.869 ± 0.001 | 0.875 ± 0.001 |[Tero Keski-Valkama (Hypersleep)](mailto:tero.keski-valkama@hypersleep.ai) | [Paper](https://arxiv.org/abs/2611.35910), [Code](https://github.com/Hypersleep-ai/clockrace-tgb) | December 16th, 2026 |
|  3  |  **NAVIS**  | 0.863  | 0.860 |[Or Feldman (BGU)](mailto:orfel@post.bgu.ac.il) | [Paper](https://arxiv.org/abs/2510.06940), [Code](https://github.com/orfeld415/NAVIS) | October 20th, 2025 |
|  4  |  **Persistent Forecast**  | 0.855  | 0.860 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://arxiv.org/abs/2307.01026), [Code](https://github.com/shenyangHuang/TGB) | August 6th, 2023 |
|  5  |  **Moving Average**  | 0.823  | 0.841 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://arxiv.org/abs/2307.01026), [Code](https://github.com/shenyangHuang/TGB) | August 6th, 2023 |
|  6  |  **TGNv2**  | 0.735  | 0.807 |[Benedict Aaron Tjandra(University of Oxford)](mailto:aaron_tjandra@yahoo.com) | [Paper](https://arxiv.org/pdf/2411.03596), [Code](https://github.com/batjandra/TGNv2-NeurReps) | November 15th, 2024 |
|  7  |  **DyGFormer**  | 0.388 ± 0.006   | 0.408 ± 0.006 | [Le Yu (Beihang University)](mailto:yule@buaa.edu.cn) | [Paper](https://openreview.net/forum?id=xHNzWHbklj), [Code](https://github.com/yule-BUAA/DyGLib_TGB) | August 22nd, 2023 |
|  8  |  **TGN**  | 0.374 ± 0.001  | 0.395 ± 0.002 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://arxiv.org/abs/2006.10637), [Code](https://github.com/shenyangHuang/TGB) | August 6th, 2023 |
|  9  |  **DyRep**  | 0.374 ± 0.001   | 0.394 ± 0.001 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://openreview.net/forum?id=HyePrhR5KX), [Code](https://github.com/shenyangHuang/TGB) | August 6th, 2023 |



<a name="tgbn-genre"/>
-------

### Leaderboard for [tgbn-genre](../nodeprop/#tgbn-genre)
##### The MRR score on the test and validation sets. The higher, the better.

#### Package: >=0.8.0

| Rank  | Method | Test NDCG@10 | Validation NDCG@10 | Contact | References | Date 
|:----:|:-----:|:------:|:-----:|:-----:|:-----:|-----:|

|  1  |  **ClockRace (Hypersleep)**  | 0.547 ± 0.001| 0.539 ±  0.001 |[Tero Keski-Valkama (Hypersleep)](mailto:tero.keski-valkama@hypersleep.ai) | [Paper](https://arxiv.org/abs/2611.35910), [Code](https://github.com/Hypersleep-ai/clockrace-tgb) | December 16th, 2026 |
|  2  |  **Genre Memory Ranker**  | 0.538 ± 0.001 | 0.530 ± 0.001 |[Arnav Singh (Independent researcher)](mailto:urs.arnavsingh@gmail.com) | [Paper](https://github.com/Arnav66692/tgbn-genre-memory/blob/50e6f2596b3b11e57132c7fbb31723187431daf8/REPORT.md), [Code](https://github.com/Arnav66692/tgbn-genre-memory) | December 16th, 2026 |
|  3  |  **NAVIS**  | 0.528  | 0.517 |[Or Feldman (BGU)](mailto:orfel@post.bgu.ac.il) | [Paper](https://arxiv.org/abs/2510.06940), [Code](https://github.com/orfeld415/NAVIS) | October 20th, 2025 |
|  4  |  **Moving Average**  | 0.509  |  0.499 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://arxiv.org/abs/2307.01026), [Code](https://github.com/shenyangHuang/TGB) | August 6th, 2023 |
|  5  |  **TGNv2**  | 0.469  | 0.481 |[Benedict Aaron Tjandra(University of Oxford)](mailto:aaron_tjandra@yahoo.com) | [Paper](https://arxiv.org/pdf/2411.03596), [Code](https://github.com/batjandra/TGNv2-NeurReps) | November 15th, 2024 |
|  6  |  **TGN**  | 0.367 ± 0.058  | 0.403 ± 0.010 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://arxiv.org/abs/2006.10637), [Code](https://github.com/shenyangHuang/TGB) | August 6th, 2023 |
|  7  |  **DyGFormer**  | 0.365 ± 0.002   | 0.371 ± 0.001 | [Le Yu (Beihang University)](mailto:yule@buaa.edu.cn) | [Paper](https://openreview.net/forum?id=xHNzWHbklj), [Code](https://github.com/yule-BUAA/DyGLib_TGB) | August 22nd, 2023 |
|  8  |  **Persistent Forecast**  | 0.357  | 0.350 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://arxiv.org/abs/2307.01026), [Code](https://github.com/shenyangHuang/TGB) | August 6th, 2023 |
|  9  |  **DyRep**  | 0.351 ± 0.001   | 0.357 ± 0.001 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://openreview.net/forum?id=HyePrhR5KX), [Code](https://github.com/shenyangHuang/TGB) | August 6th, 2023 |




<a name="tgbn-reddit"/>
-------

### Leaderboard for [tgbn-reddit](../nodeprop/#tgbn-reddit)
##### The MRR score on the test and validation sets. The higher, the better.

#### Package: >=0.8.0

| Rank  | Method | Test NDCG@10 | Validation NDCG@10 | Contact | References | Date 
|:----:|:-----:|:------:|:-----:|:-----:|:-----:|-----:|
|  1 |  **Habit Memory Ranker**  | 0.591 ± 0.001 | 0.605 ± 0.001 |[Arnav Singh (Independent researcher)](mailto:urs.arnavsingh@gmail.com) | [Paper](https://github.com/Arnav66692/tgbn-reddit-habit-memory/blob/main/REPORT.md), [Code](https://github.com/Arnav66692/tgbn-reddit-habit-memory) | December 16th, 2026 |
|  2  |  **ClockRace (Hypersleep)**  | 0.587 ± 0.001 | 0.601 ± 0.001 |[Tero Keski-Valkama (Hypersleep)](mailto:tero.keski-valkama@hypersleep.ai) | [Paper](https://arxiv.org/abs/2611.35910), [Code](https://github.com/Hypersleep-ai/clockrace-tgb) | December 16th, 2026 |
|  3  |  **NAVIS**  | 0.569  | 0.584 |[Or Feldman (BGU)](mailto:orfel@post.bgu.ac.il) | [Paper](https://arxiv.org/abs/2510.06940), [Code](https://github.com/orfeld415/NAVIS) | October 20th, 2025 |
|  4  |  **Moving Average**  | 0.559  |  0.574  |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://arxiv.org/abs/2307.01026), [Code](https://github.com/shenyangHuang/TGB) | August 6th, 2023 |
|  5  |  **TGNv2**  | 0.507  | 0.544 |[Benedict Aaron Tjandra(University of Oxford)](mailto:aaron_tjandra@yahoo.com) | [Paper](https://arxiv.org/pdf/2411.03596), [Code](https://github.com/batjandra/TGNv2-NeurReps) | November 15th, 2024 |
|  6  |  **Persistent Forecast**  |  0.369 |   0.380 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://arxiv.org/abs/2307.01026), [Code](https://github.com/shenyangHuang/TGB) | August 6th, 2023 |
|  7  |  **DyGFormer**  | 0.316 ± 0.001   | 0.348 ± 0.001 | [Le Yu (Beihang University)](mailto:yule@buaa.edu.cn) | [Paper](https://openreview.net/forum?id=xHNzWHbklj), [Code](https://github.com/yule-BUAA/DyGLib_TGB) | August 22nd, 2023 |
|  8  |  **TGN**  | 0.315 ± 0.020  | 0.379 ± 0.004 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://arxiv.org/abs/2006.10637), [Code](https://github.com/shenyangHuang/TGB) | August 6th, 2023 |
|  9  |  **DyRep**  | 0.312 ± 0.001   | 0.344 ± 0.001 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://openreview.net/forum?id=HyePrhR5KX), [Code](https://github.com/shenyangHuang/TGB) | August 6th, 2023 |






<a name="tgbn-token"/>
-------

### Leaderboard for [tgbn-token](../nodeprop/#tgbn-token)
##### The MRR score on the test and validation sets. The higher, the better.

#### Package: >=0.9.0

| Rank  | Method | Test NDCG@10 | Validation NDCG@10 | Contact | References | Date 
|:----:|:-----:|:------:|:-----:|:-----:|:-----:|-----:|
|  1  |  **ClockRace (Hypersleep)**  | 0.516 ± 0.001 | 0.502 ± 0.001 |[Tero Keski-Valkama (Hypersleep)](mailto:tero.keski-valkama@hypersleep.ai) | [Paper](https://arxiv.org/abs/2611.35910), [Code](https://github.com/Hypersleep-ai/clockrace-tgb) | December 16th, 2026 |
|  2  |  **NAVIS**  | 0.513  | 0.493 |[Or Feldman (BGU)](mailto:orfel@post.bgu.ac.il) | [Paper](https://arxiv.org/abs/2510.06940), [Code](https://github.com/orfeld415/NAVIS) | October 20th, 2025 |
|  3  |  **Moving Average**  | 0.508  |  0.491   |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://arxiv.org/abs/2307.01026), [Code](https://github.com/shenyangHuang/TGB) | September 27th, 2023 |
|  4  |  **Persistent Forecast**  |  0.430 |   0.403 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://arxiv.org/abs/2307.01026), [Code](https://github.com/shenyangHuang/TGB) | September 27th, 2023 |
|  5  |  **TGNv2**  | 0.294  | 0.321 |[Benedict Aaron Tjandra(University of Oxford)](mailto:aaron_tjandra@yahoo.com) | [Paper](https://arxiv.org/pdf/2411.03596), [Code](https://github.com/batjandra/TGNv2-NeurReps) | November 15th, 2024 |
|  6  |  **TGN**  | 0.169 ± 0.006  | 0.189 ±  0.005 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://arxiv.org/abs/2006.10637), [Code](https://github.com/shenyangHuang/TGB) | September 27th, 2023 |
|  7  |  **DyRep**  | 0.141 ±  0.006   | 0.151 ±  0.006 |[TGB team](mailto:shenyang.huang@mail.mcgill.ca) | [Paper](https://openreview.net/forum?id=HyePrhR5KX), [Code](https://github.com/shenyangHuang/TGB) | September 27th, 2023 |
