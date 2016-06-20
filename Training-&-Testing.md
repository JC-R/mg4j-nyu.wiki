The following needs to be done to produce the results and training data.

The features are stored in separate files in the following format: each line contains the value of the feature of the corresponding query. Furthermore, the naming convention is the following: `*.<feature-name>[.<cluster/tier>]`

# Each Training Query
* Length

# Original Index
* Execution time
* Top-N results

# Each Cluster (unordered)
* Execution time
* Top-N results

# Each Cluster (ordered)
* Execution time
* Top-N results
* ReDDE score

# Each Tier
* Execution time
* Top-N results
