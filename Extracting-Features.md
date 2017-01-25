```bash
$MG4J_NYU_SCRIPTS/experiments/clustering/run-queries-for-clusters.sh \
    <cluster-dir> <input-query-file> <output-dir> <csi>
```

# Shard scores

## ReDDE

```bash
java -Xmx3g edu.nyu.tandon.experiments.cluster.ExtractShardScores \
        -s|--selector redde \
        -i|--input <input-query-file> \
        -o|--output <output-files-basename> \
        -c|--clusters <number-of-clusters> \
        -L|--csi-max-output <how-many-top-csi-results-to-take-into-account> \
        <index-basename> \
        <csi-basename>
```

## Rank-S

```
java -Xmx3g edu.nyu.tandon.experiments.cluster.ExtractShardScores \
    -s shrkc \
    -i ${input} \
    -o "${outputDir}/${inputBase}" \
    -c `ls ${dir}/*-*titles | wc -l` \
    -L 50 \
    ${base} \
    ${csiBase}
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