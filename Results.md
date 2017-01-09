## NAPA Result Files

NAPA constructs network to represent protein adaptive evolution by linking functionally associated mutations in the evolving protein. NAPA also produces a variety of analytical products from the network.

### Network File
Pairs of functionally associated mutations, based on evolutionary history of an adapting protein, are arranged in a network representation. The network file is a tab delimited file, where the first two columns represent the two connected nodes (mutations), and the third is the weight of the link, i.e. the estimated strength of the functional association between the two mutations, for example:
 ```
E104K   G238S   0.062283
E104K   R164S   0.017652
E104K   M182T   0.029707
A237T   E240K   0.015209
G238S   E240K   0.036027
```
Networks in this format can be visualized in [CytoScape](http://www.cytoscape.org/what_is_cytoscape.html) or [Gephi](https://gephi.org/features/), for example. In CytoScape, the network can be [directly imported](http://wiki.cytoscape.org/Cytoscape_User_Manual/Creating_Networks) from the table above. The [yFiles organic automatic layout](http://wiki.cytoscape.org/Cytoscape_User_Manual/Navigation_Layout) could then be used.

<!---
[Description of content and meaning of network file]
[Example of a few lines from a network file?]
[Describe how to view network in cytoscape]
[Note: the network file from multi seq alignment is different from the phylo network file in format (two columns vs three)  Both seem to work OK for Network Analysis.  Explain the difference or change so the produced networks are the same.] 
-->

<br>
### Network Analysis

#### Network node community assignment
Communities are densely connected sets of nodes in the network. In our network, communities of functionally associated mutations tend to come from sets of divergent evolutionary trajectories, during a protein's adaptation. The NetworkX implementation of the [Louvain community detection algorithm](https://arxiv.org/abs/0803.0476) was used to generate the assignment of each node to a community partition. 

| Node  | comm.res_0.5.mod_0.020 | comm.res_1.0.mod_0.156 | comm.res_10.0.mod_0.015 | comm.res_100.0.mod_0.015 | comm.res_2.0.mod_0.025 | comm.res_5.0.mod_0.015 |
|-------|------------------------|------------------------|-------------------------|--------------------------|------------------------|------------------------|
| A237T | 5                      | 0                      | 0                       | 0                        | 0                      | 0                      |
| E240K | 0                      | 0                      | 0                       | 0                        | 0                      | 0                      |
| I173V | 1                      | 1                      | 0                       | 0                        | 0                      | 0                      |
| R164H | 1                      | 1                      | 0                       | 0                        | 0                      | 0                      |
| E104K | 3                      | 2                      | 0                       | 0                        | 0                      | 0                      |
| G238S | 2                      | 2                      | 0                       | 0                        | 0                      | 0                      |
| M182T | 3                      | 2                      | 0                       | 0                        | 0                      | 0                      |
The community partition was computed at different resolutions, and the resulting modularity is also given in the column name. For example, `comm.res_0.5.mod_0.020` means that a resolution of 0.5 was used and the resulting modularity is 0.020. In general, the community assignment with the highest modularity should be used, in this case `comm.res_1.0.mod_0.156`

In CytoScape 3, network nodes (mutations) can be colored by their community assignment, by importing the table above as an [attribute table](http://wiki.cytoscape.org/Cytoscape_3/UserManual/Attributes) and setting visual node attributes with a [discrete mapper](http://wiki.cytoscape.org/Cytoscape_User_Manual/Visual_Styles).

#### Network node centralities

NAPA calculates several standard node centrality metrics (measures of node importance in the network) as implemented in [NetworkX](https://networkx.github.io/documentation/development/reference/algorithms.centrality.html). The local centrality metrics, measure the immediate connectivity of a node and include degree centrality and strength. Global centralities include betweenness, closeness, and eigenvalue. Every row in the centrality table is a node (mutation), every column represents a given centrality.

| node.or.path | glob.betw | glob.close | glob.eigen | glob.kpath | glob.pagerank | loc.deg | loc.strength |
|--------------|-----------|------------|------------|------------|---------------|---------|--------------|
| E104K        | 0.2709    | 1.1751     | 0.4710     | 0.3096     | 0.1244        | 0.6562  | 0.143        |
| G238S        | 0.1896    | 1.1660     | 0.3852     | 0.2543     | 0.1009        | 0.5312  | 0.1133       |
| M182T        | 0.0758    | 1.1393     | 0.3431     | 0.2189     | 0.0826        | 0.4375  | 0.0931       |
| R164H        | 0.0484    | 1.0486     | 0.1276     | 0.0995     | 0.0375        | 0.2812  | 0.0386       |
| E240K        | 0.0112    | 1.1219     | 0.3194     | 0.2103     | 0.0865        | 0.3750  | 0.1053       |
| I173V        | 0.0077    | 0.5071     | 0.0055     | 0.0055     | 0.0063        | 0.0625  | 0.0023       |
| A237T        | 0.0067    | 1.0916     | 0.2750     | 0.1328     | 0.0565        | 0.2500  | 0.0719       |

#### Network absolute path centralities

Shortest path betweenness and k-path centralities.

#### Network relative path centralities

Local and global path relative centralities.





