## Quick Start

Running NAPA Analysis requires two steps: 1. network construction and 2. network analysis.  The following quick start example uses data files that can be downloaded from the [[Sample Data]] page.

###Multiple Sequence Alignment Network Analysis

Network construction from a multiple sequence alignment is performed by the aln_mut_pairs module. 

#### aln_mut_pairs parameter description

|  |  |  |
| :------- | :------: | :--------------------- |
| -a   | Required   | Multiple sequence alignment file FASTA file. |
| -wt   | Required   |FASTA header identifier of the wild type protein sequence in the supplied FASTA file.   |
| -pf   | Required   |Function map file. This file has one line per sequence in the FASTA file and identifies the phenotype of the sequence.  |
| -sf   | Required   |Selected function file that identifies the functions of interest for this analysis. One function per line in the file.   |
| -p   | Optional   |For a well known protein, this file provides a mechanism for adjusting the amino acid sequence numbering in the alignment file to match the well known positions for the canonical sequence.   |
| -ps   | Optional   |Subset of amino acid positions to include in the constructed network.   |
| -nf   | Required   |Path and file name for the output network file.   |

Example assuming input files from from the [[Sample Data]] are in a local directory called test and there is a second directory results to hold the output:

`python -m napa.analyze.aln_mut_pairs -a test\classA.protein.fasta -p test\TEM-pos2aa.txt -wt "TEM_1" -ps test\TEM-posSubset.txt -pf test\TEM-functions.txt -sf test\sel-funcs.txt -nf results\TEM-aln-net.txt`

<br>
### Network Analysis

Network analysis uses the network constructed above and is capable of running various analysis methods to identify mutation combinations associated with the evolution of the adaptation of interest. This analysis is performed by the net_analysis module.

#### net_analysis parameter description

|  |  |  |
| :------- | :------: | :--------------------- |
| -nf   | Required   | Network file from aln_mut_pairs or phylo_mut_pairs. |
| -mt   | Required   | Either "undir" for undirected or "dir" for directed network analysis.  "undir" is the only valid option if network was created by aln_mut_pairs.  |
| -pl   | Required   | Path Length in number of nodes.  |
| -ct   | Required   | Analysis method. One of: node, path, rel, relloc, or relglob.  |
| -co   | Required   | Analysis output file. |

Example using the network constructed in the previous example:

`python -m napa.analyze.net_analysis -nf  results\TEM-aln-net.txt -mt undir -pl 3 -ct path -co results\net_path_out.txt`


<br>
### Phylogenetic Tree Network Construction

The alternate network construction method uses an ensemble of phylogenetic trees to construct a directed network.  To run this example the trees.zip file in [[Sample Data]] needs to be downloaded and unzipped.  Phylogenetic tree network construction is performed by the phylo_mut_pairs module.

#### phylo_mut_pairs parameter description

|  |  |  |
| :------- | :------: | :--------------------- |
| -a   | Required   | Multiple sequence alignment file FASTA file. |
| -d   | Required   |Tree distance cutoff.   |
| -wt   | Required   |FASTA header identifier of the wild type protein sequence in the supplied FASTA file.   |
| -af   | Required   |Function map file. This file has one line per sequence in the FASTA file and identifies the phenotype of the sequence.  |
| -sf   | Required   |Selected function file that identifies the functions of interest for this analysis. One function per line in the file.   |
| -ft   | Optional   |Function transitions of interest.   |
| -tl   | Required   |File with list of Tree files.  Contains path/file name of each of the phylogentic trees in the input tree ensemble.   |
| -is   | Required   |File with identifiers of tree internal nodes.   |
| -if   | Required   |File with internal node functional associations.   |
| -mt   | Required   |"dir" or "undir" to indicate whether a directed or undirected network should be constructed.  |
| -pt   | Required   |p_value threshold  |
| -pl   | Optional   |For a well known protein, this file provides a mechanism for adjusting the amino acid sequence numbering in the alignment file to match the well known positions for the canonical sequence.   |
| -ps   | Optional   |Subset of amino acid positions to include in the constructed network.   |
| -nf   | Required   |Path and file name for the output network file.   |

Example using the network constructed in the previous example:

`python -m napa.analyze.phylo_mut_pairs -a test\classA.protein.fasta
-pl test\TEM-pos2aa.txt
-d 0.5 
-wt "TEM_1"
-ps test\TEM-posSubset.txt
-af test\TEM-functions.txt
-ft test\TEM-ext-spec-transitions.txt
-sf test\sel-funcs.txt
-tl test\tree-file-list.txt
-is test\int-anc-seq-file-list.txt
-if test\int-node-func-file-list.txt
-mt dir
-pt 0.01
-nf results\TEM-phylo-net.dir.txt`

The output of phylo_mut_pairs may then be run through net_analyze:

`python -m napa.analyze.net_analysis -nf  results\TEM-phylo-net.dir.txt -mt dir -pl 3 -ct path -co results\net_path_out.txt`
