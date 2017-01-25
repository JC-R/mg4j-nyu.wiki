In order to use global statistics (term global frequencies and such) when scoring documents within shards, you first need to extract global statistics for a `DocumentalCluster`. To do it, simply run:

```bash
java edu.nyu.tandon.tool.cluster.ClusterGlobalStatistics \
    [--skip-occurrencies|-s] <cluster-basename>
```

It will produce the following files for each shard `i`:
* `<cluster-basename>-i.globfreq`,
* `<cluster-basename>-i.globocc`,
* `<cluster-basename>-i.globstat`.