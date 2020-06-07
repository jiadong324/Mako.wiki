# Parameter settings
### Graph quality control parameters

**minAf:** the minimum ratio between abnormal reads and all reads, estimating the minimum allele frequency of signal node.

**minWeight:** the minimum number of abnormal reads used to create a node.

**maxD:** this is used cluster signal nodes produced by abnormal paired-end alignment. And split or clipped is restricted to the same position.

For discordant read-pairs created nodes, Mako requires both threshold satisfied (>=minAf && >=minWeight).

For clipped reads and split reads created nodes, Mako only require either one of these two threshold satisfied (>=minAf || >= minWeight).

### Maximal subgraph detection parameters

**minFreq:** for whole genome detection, we would expect one subgraph appears at least on the half number of genomes for saving time. But for more effective detection, it is recommend to use minFreq=1 and filter the results with CXS value.

**pMax:** constrains the pattern growth through adjacent edges (E_pe). The actual distance on genome is calculated as pMax * fragMean. Typically, SV size is enriched at 300bp and 1000bp. Thus the distance is recommended to be larger than 1000bp. Mako uses pMax=4 as default value if the estimated average fragment size is 500-600bp.

