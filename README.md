# The Price of Independence in Private Sampling

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/the-price-of-independence-in-private-sampling.html) | [DOI](https://doi.org/10.5281/zenodo.25856578)

We observe $n$ records from an unknown distribution $P$ on $k$ points and want to release $m$ synthetic records under $(\varepsilon,\delta)$-differential privacy. Their joint law should be within total variation $\alpha$ of $m$ independent draws from $P$. It was asked whether approximate privacy, that is $\delta>0$, is necessary to avoid a cost of $\frac{m^2k}{\alpha\varepsilon}$ records. We show that the answer depends on whether the released records must be exactly independent of each other. If they may depend on each other, pure privacy needs only $\Theta(\frac{mk}{\alpha\varepsilon})$ records, and a small $\delta$ does not help. If they must be independent, pure privacy needs $\Theta(\frac{m^2k}{\alpha\varepsilon})$ records. For $0<\delta\le\frac{\alpha\varepsilon}k$ the cost is $\Theta(\frac{\ell mk}{\alpha\varepsilon})$, where $\ell\in[1,m]$ solves $\varepsilon(\frac\alpha{k\ell})^\ell=\delta$ or is $m$ if there is no solution. The same holds up to constants if the independent records may have different laws. So independence costs the factor $\ell$, which is of order $\log\frac\varepsilon\delta/\log\frac{k\ell}\alpha$ and grows to $m$ for small $\delta$. One sampler attains this for all $\delta$. The reason for the price is that independent records repeat a rare point $\ell$ times with the $\ell$-th power of a small probability, which privacy can only change by a limited factor. Rare points also cause the factor $\frac1\alpha$. If all probabilities are at least $\frac1{2k}$ and $m\ge20k$, dependent records need only $m+\frac{\sqrt{mk}}\varepsilon$ private records up to logarithms in $k$, $\frac1\alpha$ and $\frac1\varepsilon$, and this is optimal up to these logarithms. The sampler thins the counts of the data and changes the law of the thinned counts only where it would violate privacy.

Research question: Does private synthetic data generation require exact independence between released records? Approximating the joint law of independent draws in total variation can cost much less than imposing exact independence as an additional constraint.

Keywords: differential privacy, private sampling, synthetic data, multi-sampling, randomized response, sample complexity

[Code](supplement.zip)

The [first release](main_old_2026-12-26.pdf) of December 26, 2026 remains available ([DOI](https://doi.org/10.5281/zenodo.25677212)).
