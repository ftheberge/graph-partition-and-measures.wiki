Spectral methods are often used for tasks such as graph clustering, usually working with the adjacency matrix or some version of the graph Laplacian. One appealing reason to use such methods is their sound mathematical foundations. However, in practical applications over real or realistic graphs, spectral methods typically perform worse than other methods, except for special cases like stochastic block models with two communities.

## Spectral detectability threshold

We suppose graph $G$ is generated via a simple stochastic block model (SBM); in such a model, there are $q$ clusters, and the probability of an edges between nodes respectively in cluster $u$ and $v$ is $p(u,v)$. In its simplest form which we use here, the $n$ nodes are equally distributed between the clusters, and $p(u,v) = p(in)$ if $u=v$ while $p(u,v)=p(out)$ if $u \ne v$, with $p(in)>p(out)$.

We define $c(in)=n \cdot p(in)$ and $c(out)=n \cdot p(out)$ and let $c$ be the average degree. In the case $q=2$, the detectability threshold states that (in the limit for large $n$), if $c(in)-c(out) \le 2 \cdot \sqrt{c}$, then no algorithm can label the vertices better than chance. In the case of $q>2$, the threshold is $c(in)-c(out) \le q \cdot \sqrt{c}$ but in this case, the threshold is more of an indication to be interpreted as a boundary between _feasible_ and _hard to cluster_.

## Graph clustering on SBM Graphs

Let's test this threshold for various graph clustering algorithms, including the recently proposed Leiden algorithm, which is a variation of the Louvain algorithm. We also compared with ECG, Leading Eigenvector, Infomap and Label Propagation. In previous studies of this sort, we used LFR and ABCD benchmark graphs, so we wanted to see the results on SBM graphs.

For this experiment, we generated 1,075 graphs with the following parameters: $n=5,000$ nodes, $c(in)=250$, $5 \le c(out) \le 215$ and $2 \le q \le 50$. Results showing the AMI (Adjusted Mutual Information) score are shown below; we got very similar results with other measures (Adjusted Rand Index and Adjusted Graph-aware Rand Index). The white curve is the spectral detectability threshold.

![AMI](https://github.com/ftheberge/graph-partition-and-measures/assets/42616140/21d4d45d-24a1-433f-bbf3-19079364d388)

## Analysis

There are a few interesting observations from those results:

* Leading Eigenvectors, a spectral method, performs well for small $q$ (fair to good results above the threshold), but not so well as $q$ increases (i.e. we see more and more ‘black’ above the white threshold curve).

* Label Propagation and Infomap perform well only when $c(out)$ is small which in other words amounts to say that the _noise level_ is not too high. This is something we had already noticed with LFR and ABCD graphs, in particular with Label Propagation.

* Leiden provides a slight improvement over Louvain and both perform well above the detectability threshold, albeit with some gap. The (pleasant) surprise is how ECG remains very close to the spectral detectability threshold in terms of performance for all values of $q$.
