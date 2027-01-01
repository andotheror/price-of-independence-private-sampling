# The Price of Independence in Private Sampling

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/the-price-of-independence-in-private-sampling.html) | [DOI](https://doi.org/10.5281/zenodo.25856578)

We observe n records from an unknown distribution P on k points and want to release m synthetic records under (ε,δ)-differential privacy. Their joint law should be within total variation α of m independent draws from P. It was asked whether approximate privacy, that is δ > 0, is necessary to avoid a cost of m²k/(αε) records. We show that the answer depends on whether the released records must be exactly independent of each other. If they may depend on each other, pure privacy needs only Θ(mk/(αε)) records, and a small δ does not help. If they must be independent, pure privacy needs Θ(m²k/(αε)) records. For 0 < δ ≤ αε/k the cost is Θ(ℓmk/(αε)), where ℓ ∈ [1,m] solves ε(α/(kℓ))^ℓ = δ or is m if there is no solution. The same holds up to constants if the independent records may have different laws. So independence costs the factor ℓ, which is of order log(ε/δ)/log(kℓ/α) and grows to m for small δ. One sampler attains this for all δ. The reason for the price is that independent records repeat a rare point ℓ times with the ℓ-th power of a small probability, which privacy can only change by a limited factor. Rare points also cause the factor 1/α. If all probabilities are at least 1/(2k) and m ≥ 20k, dependent records need only m + √(mk)/ε private records up to logarithms in k, 1/α and 1/ε, and this is optimal up to these logarithms. The sampler thins the counts of the data and changes the law of the thinned counts only where it would violate privacy.

Keywords: differential privacy, private sampling, synthetic data, multi-sampling, randomized response, sample complexity

[Code](supplement.zip)

The [first release](main_old_2026-12-26.pdf) of December 26, 2026 remains available ([DOI](https://doi.org/10.5281/zenodo.25677212)).
