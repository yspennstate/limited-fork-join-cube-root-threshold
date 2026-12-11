# Asymptotic independence of stationary workloads in limited fork–join queues: the cube-root threshold

Yitzchak Shmalo

Einstein Institute of Mathematics and the Rachel and Selim Benin School of Computer Science and Engineering, The Hebrew University of Jerusalem, Jerusalem, Israel. Work done while in research partnership with Axia (BRAG Research Partnership).

In a limited fork–join system, jobs arrive as a Poisson process, and each job chooses k of n unit-speed queues uniformly at random and brings an independent service requirement to each of them. Harchol-Balter asked how fast k may grow with n while the stationary workloads of the chosen queues remain asymptotically independent. Wang, Harchol-Balter, Jiang, Scheller-Wolf and Srikant proved independence in total variation for k = o(n^{1/4}). We show that, at fixed load below one and with a finite second service moment, the total variation distance between the joint stationary workload of k queues and the product of its marginals is at most Ck³/n, so independence holds for k = o(n^{1/3}). The exponent cannot be improved for the whole class: when the difference of two independent positive service requirements has a nonzero singular component, as for deterministic service, the distance is at least c·min{1, k³/n}. For every service law the distance is at least c·min{1, k⁴/n²}, so no law gives independence beyond k = o(n^{1/2}). When k³/n → α, the distance converges to 1 − exp(−λασ*/2), where σ* measures the singular part of the response of two queues to one shared job. When k/√n → ∞, the distance tends to 1 for every service law: averages of a bounded function of the workloads over blocks of m ~ βn/k queues have a Gaussian limit whose variance carries an extra term proportional to β.

The paper is `main.pdf`; its LaTeX source is `main.tex`.

DOI: [10.5281/zenodo.25081634](https://doi.org/10.5281/zenodo.25081634) (version 4; earlier versions [10.5281/zenodo.25080474](https://doi.org/10.5281/zenodo.25080474), [10.5281/zenodo.25079682](https://doi.org/10.5281/zenodo.25079682) and [10.5281/zenodo.25079154](https://doi.org/10.5281/zenodo.25079154))
