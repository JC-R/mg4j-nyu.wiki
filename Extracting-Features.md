```bash
$MG4J_NYU_SCRIPTS/experiments/clustering/run-queries-for-clusters.sh \
    <cluster-dir> <input-query-file> <output-dir> <csi>
```

# Shard scores

## Taily

```bash
java edu.nyu.tandon.experiments.cluster.ExtractTailyScores \
        -i|--input <input-query-file> \
        -o|--output <output-files-basename> \
        -c|--clusters <number-of-clusters> \
        <basename>
```

# Shard features