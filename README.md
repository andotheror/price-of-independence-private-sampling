# The Price of Independence in Private Sampling

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/the-price-of-independence-in-private-sampling.html) | [DOI](https://doi.org/10.5281/zenodo.25677212)

How many private records are needed to release m synthetic records under differential privacy, and what does it cost to make them independent of each other?

The joint law of the released records must be within total variation α of m fresh draws from an unknown distribution on k points. If the records may depend on each other, pure ε-differential privacy needs of order mk/(αε) private records, and a small δ does not help. If they must be exactly independent, pure privacy needs of order m²k/(αε) records. Under approximate privacy the cost is ℓmk/(αε), where ℓ grows from 1 to m as δ decreases.

Keywords: differential privacy, private sampling, synthetic data, multi-sampling, randomized response, sample complexity
