# iNatviz <img src="https://img.shields.io/badge/status-development-orange" align="right"/>

Completely useless but really fun R package to visualize and analyse the observations of any [iNaturalist](https://www.inaturalist.org) user or datasheet!!!

* Radial (sunburst) plot and taxonomic tree of the lineages you have observed, with `root =` to zoom into **any clade** you are interested in. `root = NULL` englobes all tree of life.
* Table + figure of the **taxonomic rank** at which your observations were identified.
* **Research-grade** statistics, per taxon, with a `TOTAL` row and Wilson confidence intervals.
* **Rarity** of your observations compared with the regional record (smoothed multinomial model, surprisal, rarity percentile and a Monte Carlo test).
* Species accumulation curve and your own spatio-temporal species observation heatmap. **Important**: This says nothing about the spatio-temporal distribution of a taxon. This count only reflects observation effort. Since observer data is not collected "randomly" and carry a lot of different biases (e.g better weather in summer, taxa that are more easy to find than others...), apparent seasonal patterns observed do not necessarily say anything about the phenology of a taxon.  
* Every analysis returns tables + figures + the **parameters used**, and can be exported to an **R Markdown / HTML report**.

All analyses accept `res.grade = TRUE` to use research-grade observations only.
Change it to `FALSE` if you want all your observations to count.

## Installation

```r
# install.packages("remotes")
remotes::install_github("claubae/iNatviz")
install.packages("rinat")   # Needed to download data by user name using `get_inat_obs_user()` function
```


