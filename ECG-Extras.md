# Adding 'refuse to cluster' scores in ECG

ECG is a consensus clustering method and one of the output we get are edge scores that provide a measure of strength of community association. We can use those edge scores to assign some **refusal to cluster** scores for each node.
For each node $v$, let $N(v)$ be its set of neighbors, and $C(v)$ its community found with ECG.
For each edge $e=(u,v)$, let $0 \le s(e) \le 1$ be its ECG edge score.
We define two refusal to cluster scores for vertex $v$:

* 'overall' score: $1 - \sum_{u \in N(v)} s((u,v)) / |N(v)|$
* 'community'-based score: $\sum_{u \in N(v) ; C(u) \ne C(v)} s((u,v)) / \sum_{u \in N(v)} s((u,v))$

## Test with US Football Graph

This is a nice, small graph for illustrating anomaly detection methods. The graph consists of 115 US college football teams (nodes) playing games (edges). Teams are part of 12 conferences (the 'communities'), and 14 teams out of 115 appear as 'anomalies' as can be seen below, namely:
* 5 teams in #5 conference play teams in other conferences (green triangles in plot below)
* 7 teams in #10 conference are broken in 2 clumps (pink triangles in plot below)
* 2 teams from #11 conference play mainly with #10 conference (red triangles below)

Here is the graph shown with `layout_fruchterman_reingold`:
![Screenshot 2023-06-05 at 1 48 48 PM](https://github.com/ftheberge/graph-partition-and-measures/assets/42616140/29ebca38-780d-441a-91d5-401b6c8b2ed7)

With the community-based score, we plot the results below. 
In the first plot, we vary the number of refusals, dropping the nodes with the top $k$ refusal scores for $0 \le k \le 25$.
We see that most high score nodes are indeed outliers, and we see a 'bend' in the scores after the top-4 in the second plot. 
The ARI is also greatly improved when removing those nodes.

![Screenshot 2023-06-05 at 2 04 09 PM](https://github.com/ftheberge/graph-partition-and-measures/assets/42616140/1ee0279a-ef74-4b49-9889-375791eb2e3d)
![Screenshot 2023-06-05 at 2 04 51 PM](https://github.com/ftheberge/graph-partition-and-measures/assets/42616140/b8223d4a-d1b3-49e4-8bdf-76dae445f8ae)

With the 'overall' score, all 14 outliers are found as part of the top-17 scoring nodes, and the 'bend' in the scores happens later, after about 12 high scoring nodes. The ARI is again greatly improved.

![Screenshot 2023-06-05 at 2 07 22 PM](https://github.com/ftheberge/graph-partition-and-measures/assets/42616140/53e95e74-e4d9-4be5-ad42-f0e479488391)
![Screenshot 2023-06-05 at 2 07 37 PM](https://github.com/ftheberge/graph-partition-and-measures/assets/42616140/4dc5a797-61c2-4739-b9b5-6321714e2ec6)

# ECG weights to improve layouts

Another use for the ECG weights is to obtain better layouts for community graphs. Looking at the same Football graph as above, we plot using the same layout (`layout_fruchterman_reingold`), but this time using the ECG-derived edge scores as weights. We see tighter communities and the outliers are better separated.

![Screenshot 2023-06-05 at 2 11 52 PM](https://github.com/ftheberge/graph-partition-and-measures/assets/42616140/a43d53ba-ed22-4ef2-8904-9c648ef50e13)

## Merging the two 

Merging the two ideas above, we can improve the layout with the ECG edge scores, and plot nodes sizes proportional to their respective 'refusal scores':

![Screenshot 2023-06-05 at 3 00 01 PM](https://github.com/ftheberge/graph-partition-and-measures/assets/42616140/02e557c9-93cb-435b-b84e-8f61c6c51db9)

## Another community-based re-weighting

Another idea for re-weighting edges to improve layout given some clustering is to define $p(e)$ for edge $e = (u,v)$ to be the proportion of edges of node $u$ that link to the same community as node $v$'s community. We then set the weight for edge $e=(u,v)$ to be $p(u,v)$ for directed graph and to $(p(u,v)+p(v,u))/2$ for undirected graphs.

With the Football graph, we get:

![Screenshot 2023-06-05 at 3 20 26 PM](https://github.com/ftheberge/graph-partition-and-measures/assets/42616140/4074ea1c-a487-482f-8b58-668444ea751d)

## A quick numerical comparison of layouts for community graphs

Looking at the layouts remains a good way to compare, but a quick test we can run is to compute:
* the sum of L2 distances between points linked by an edge but in **different** communities, and subtract
* the sum of L2 distances between points linked by an edge and in **the same** community.

Given the same clustering, different layouts can be compared, with high positive values being more desirable.
For the three layouts shown above, we found values -98.06 for the first graph (no edge weights), 880.43 for the second (ECG weights) and 447.85 for the last (with weights $(p(u,v)+p(v,u))/2$). Thus both re-weighting schemes show improvements as also seen visually.

## Tests with ABCD+o graph

We now consider a benchmark ABCD+o graph with $n=1,000$ nodes including 50 outliers. The overall noise level is $\xi = 0.4$, so this graph is quite noisy. The other 950 nodes are part of 8 distinct communities.
With a `layout_fruchterman_reingold` as is, we get (communities are color codes, outliers as triangles):

<img width="833" alt="Screenshot 2023-06-05 at 5 30 51 PM" src="https://github.com/ftheberge/graph-partition-and-measures/assets/42616140/4f780296-eee8-4f0e-8f4f-8b55b98fefda">

while with ECG edge weights, we get:

<img width="838" alt="Screenshot 2023-06-05 at 5 31 01 PM" src="https://github.com/ftheberge/graph-partition-and-measures/assets/42616140/15d7763f-e591-422e-8f5c-f86cc98e5da2">

And below are the same plots this time with $\xi = 0.5$.

<img width="834" alt="Screenshot 2023-06-06 at 7 39 24 AM" src="https://github.com/ftheberge/graph-partition-and-measures/assets/42616140/78364d3f-39f0-4207-90c4-7993accf2302">

<img width="818" alt="Screenshot 2023-06-06 at 7 39 33 AM" src="https://github.com/ftheberge/graph-partition-and-measures/assets/42616140/b2c4124b-9298-4630-a7f0-98271260efe9">




