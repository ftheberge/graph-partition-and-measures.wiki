# Adding refuse to cluster score in ECG

ECG is a consensus clustering method and one of the output we get are edge scores that provide a measure of strength of community association. We can use those edge scores, we assign some **refusal to cluster** scores for each node.
For each node $v$, let $N(v)$ be its set of neighbors, and $C(v)$ its community found with ECG.
For each edge $e=(u,v)$, let $0 \le s(e) \le 1$ be its ECG edge score.
We define two refusal to cluster scores for vertex $v$:
* 'overall' score: $1 - \frac{\sum_{u \in N(v)} s((u,v))}{|N(v)|}$
* $1 - \sum_{u \in N(v)} s((u,v)) / |N(v)|$
* 'community'-based score: $\sum_{u \in N(v) ; C(u) \ne C(v)} s(e)$ / $\sum_{u \in N(v)} s(e)$
(total score over inter-community edges) / (total score over all edges)