**ANN-SoLo** (**A**pproximate **N**earest **N**eighbor **S**pectral **L**ibrary) is a spectral library search engine for fast and accurate open modification searching. ANN-SoLo uses approximate nearest neighbor indexing to speed up open modification searching by selecting only a limited number of the most relevant library spectra to compare to an unknown query spectrum. This is combined with a cascade search strategy to maximize the number of identified unmodified and modified spectra while strictly controlling the false discovery rate and the shifted dot product score to sensitively match modified spectra to their unmodified counterpart.

# User's guide

- [Installing ANN-SoLo](Install)
- [Quickstart](Quickstart)
- [Running ANN-SoLo](Search)
- [mzTab output](Output)
- [Plotting SSMs](Plot)
- [ANN-SoLo parameters](Parameters)

# References

- Wout Bittremieux, Pieter Meysman, William Stafford Noble, Kris Laukens. **Fast Open Modification Spectral Library Searching through Approximate Nearest Neighbor Indexing.** _Journal of Proteome Research_ (2018). [doi:10.1021/acs.jproteome.8b00359](https://doi.org/10.1021/acs.jproteome.8b00359)

- Wout Bittremieux, Kris Laukens, William Stafford Noble. **Extremely fast and accurate open modification spectral library searching of high-resolution mass spectra using feature hashing and graphics processing units.** _bioRxiv_ (2019). [doi:10.1101/627497](https://doi.org/10.1101/627497)
