The following needs to be done to produce the results and training data.

The features are stored in separate files in the following format: each line contains the value of the feature of the corresponding query. Furthermore, the naming convention is the following: `*.<feature-name>[.<cluster/tier>]`

_Italic_ font indicates that the given element has been implemented.
__Bold__ font indicates that the given element has been executed.

# Each Training Query
* __Length__

# Original Index
* _Execution time_
* _Top-N results_
* Lengths of inverted lists

# Each Cluster (unordered)
* _Execution time_
* _Top-N results_
* Lengths of inverted lists

# Each Cluster (ordered)
* _Execution time_
* _Top-N results_
* ReDDE score
* Lengths of inverted lists
* ???

# Each Tier
* _Execution time_
* _Top-N results_
