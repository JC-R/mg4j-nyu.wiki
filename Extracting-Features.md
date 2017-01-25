```bash
$MG4J_NYU_SCRIPTS/experiments/clustering/run-queries-for-clusters.sh \
    <cluster-dir> <input-query-file> <output-dir> <csi>
```

# Shard scores

## Rank-S/ReDDE

```bash
java -Xmx3g edu.nyu.tandon.experiments.cluster.ExtractShardScores \
        -s|--selector redde|shrkc \
        -i|--input <input-query-file> \
        -o|--output <output-files-basename> \
        -c|--clusters <number-of-clusters> \
        -L|--csi-max-output <how-many-top-csi-results-to-take-into-account> \
        <index-basename> \
        <csi-basename>
```

## Taily

```bash
java edu.nyu.tandon.experiments.cluster.ExtractTailyScores \
        -i|--input <input-query-file> \
        -o|--output <output-files-basename> \
        -c|--clusters <number-of-clusters> \
        <basename>
```

# Shard features