# Statistical Representation

Given an index, you can create its **statistical representation**, later to be used by [Taily](#taily).

```bash
java edu.nyu.tandon.shard.ranking.taily.StatisticalShardRepresentation <basename>
```

Only single indexes and indexes of `DocumentalCluster` type are supported.

The following files will be created, each containing a list of values associated with consecutive terms in the index (in the same order as `<basename>.terms`:
* `<basename>.exp`: the expected value (mean) of terms unigram model score (with Dirichlet smoothing, as described in [the paper](http://dl.acm.org/citation.cfm?id=2484033)),
* `<basename>.var`: the variance,
* `<basename>.minscore`: the minimum score value.

## Script for Clusters

To calculate statistical representation of a `DocumentalCluster` along with each individual shard, run the following script:

```bash
$MG4J_NYU_SCRIPTS/experiments/clustering/statistical-representation.sh <cluster-basename>
```

# Taily

> [Taily: shard selection using the tail of score distributions](http://dl.acm.org/citation.cfm?id=2484033)