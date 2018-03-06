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
Networks in this format can be visualized in [CytoScape](http://www.cytoscape.org/what_is_cytoscape.html) or [Gephi](https://gephi.org/features/), for example. In CytoScape, the network can be [directly imported](http://wiki.cytoscape.org/Cytoscape_User_Manual/Creating_Networks) from the table above. The [yFiles organic automatic layout](http://wiki.cytoscape.org/Cytoscape_User_Manual/Navigation_Layout) could then be applied.



<!---
![test2](https://www.dropbox.com/s/fb7dzy7184tc64j/NAPA-TEM-aln-for-github.jpg?dl=1)
![test3](https://github.com/KarchinLab/NAPA/wiki/images/TEM-aln-for-wiki.png)
[Description of content and meaning of network file]
[Example of a few lines from a network file?]
[Describe how to view network in cytoscape]
[Note: the network file from multi seq alignment is different from the phylo network file in format (two columns vs three)  Both seem to work OK for Network Analysis.  Explain the difference or change so the produced networks are the same.] 
-->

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

NAPA calculates several standard node centrality metrics (measures of node importance in the network) as implemented in [NetworkX](https://networkx.github.io/documentation/development/reference/algorithms.centrality.html). The local centrality metrics, measure the immediate connectivity of a node and include degree centrality and strength. Global centralities include shortest path based metrics, such as betweenness and closeness centralities, as well as eigenvalue and pagerank centralities. Additionally, in NAPA we implemented the k-path centrality, which is a random walk approximation to shortest path betweenness centrality. Every row in the centrality table is a node (mutation), every column is a centrality value. 

| node.or.path | glob.betw | glob.close | glob.eigen | glob.kpath | glob.pagerank | loc.deg | loc.strength |
|--------------|-----------|------------|------------|------------|---------------|---------|--------------|
| E104K        | 0.2709    | 1.1751     | 0.4710     | 0.3096     | 0.1244        | 0.6562  | 0.1430       |
| G238S        | 0.1896    | 1.1660     | 0.3852     | 0.2543     | 0.1009        | 0.5312  | 0.1133       |
| M182T        | 0.0758    | 1.1393     | 0.3431     | 0.2189     | 0.0826        | 0.4375  | 0.0931       |
| R164H        | 0.0484    | 1.0486     | 0.1276     | 0.0995     | 0.0375        | 0.2812  | 0.0386       |
| E240K        | 0.0112    | 1.1219     | 0.3194     | 0.2103     | 0.0865        | 0.3750  | 0.1053       |
| I173V        | 0.0077    | 0.5071     | 0.0055     | 0.0055     | 0.0063        | 0.0625  | 0.0023       |
| A237T        | 0.0067    | 1.0916     | 0.2750     | 0.1328     | 0.0565        | 0.2500  | 0.0719       |

#### Network absolute path centralities

The path betweenness centrality is an extension of the node betweenness centrality to multiple nodes connected in a path, as described in [previous work](http://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1002184#s4). Both the shortest path and the k-path node betweenness centrality can be extended to path betweenness centralities. A centrality table is output here, in which every row represents a path and there are columns for the shortest path and k-path betweenness centralities. 

| Path              | betw_kpath | betw_shortest_path |
|-------------------|------------|--------------------|
| E240K_T265M_R164H | 0.028      | 0.000              |
| T265M_R164H_E104K | 0.021      | 0.000              |
| R164H_E104K_G238S | 0.014      | 0.000              |
| A237T_E240K_T265M | 0.012      | 0.000              |
| G238S_E240K_T265M | 0.011      | 0.022              |
| E104K_G238S_M182T | 0.011      | 0.000              |
| E104K_M182T_G238S | 0.011      | 0.000              |
| E240K_R164S_E104K | 0.010      | 0.000              |
| G238S_E104K_M182T | 0.010      | 0.022              |
| E240K_G238S_E104K | 0.010      | 0.074              |
| R164H_E104K_M182T | 0.009      | 0.000              |
| E104K_G238S_E240K | 0.008      | 0.051              |
| R164S_A237T_E240K | 0.008      | 0.000              |
| A237T_E240K_G238S | 0.008      | 0.000              |
| M182T_G238S_E240K | 0.007      | 0.000              |

#### Network relative path centralities

The relative path centralities are the based on the node centralities above. When a node gets added to the path, the previous links in the path get removed from the network, and the node's centrality in the new network is reported as the centrality of the current path. We hypothesize that, if a given centrality during a path increases as nodes are added, then the path corresponds to a favorable adaptive trajectory.

| node.or.path |       |       | glob.betw | glob.close | glob.eigen | glob.kpath | glob.pagerank | loc.in.deg | loc.in.strength | loc.out.deg | loc.out.strength | num.net.nodes |
|--------------|-------|-------|-----------|------------|------------|------------|---------------|------------|-----------------|-------------|------------------|---------------|
| G238S        | ----  | ----  | 0.5       | 0.235      | 0.2857     | 0.1821     | 0.0922        | 0.0714     | 0.6058          | 1.8605      | 0.0561           | 15            |
| G238S        | E104K | ----  | 0.5714    | 0.2827     | 0.3571     | 0.2526     | 0.1081        | 0.0989     | 0.6842          | 2.035       | 0.0817           | 15            |
| G238S        | E104K | M182T | 0.0769    | 0.0381     | 0.3077     | 0.0086     | 0.1012        | 0.0577     | 0.1181          | 0.7736      | 0.0157           | 14            |
| E240K        | ----  | ----  | 0.5       | 0.1079     | 0.2857     | 0.0618     | 0.1017        | 0.0495     | 0.154           | 1.1242      | 0.062            | 15            |
| E240K        | T265M | ----  | 0.4286    | 0.0806     | 0.1429     | 0.071      | 0.0319        | 0.0275     | 0.1855          | 1.25        | 0.0212           | 15            |
| E240K        | T265M | R164S | 0.3077    | 0.0705     | 0.2308     | 0.034      | 0.0488        | 0.0769     | 0.1459          | 1.2476      | 0.02             | 14            |
| E240K        | G238S | ----  | 0.5       | 0.235      | 0.2857     | 0.1821     | 0.0922        | 0.0714     | 0.6058          | 1.8605      | 0.0561           | 15            |
| E240K        | G238S | E104K | 0.6154    | 0.3434     | 0.3846     | 0.2721     | 0.1164        | 0.1474     | 0.7297          | 1.7971      | 0.0444           | 14            |



