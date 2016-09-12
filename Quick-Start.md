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
| -sf   | Required   |Selected feature file that identifies the functions of interest for this analysis. One function per line in the file.   |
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



-a C:\Users\mryan\git\NAPA-dev\NAPA\tests\data\classA.protein.fasta
-pl C:\Users\mryan\git\NAPA-dev\NAPA\tests\data\TEM-pos2aa.txt
-d 0.5 
-wt "TEM_1"
-ps C:\Users\mryan\git\NAPA-dev\NAPA\tests\data\TEM-posSubset.txt
-af C:\Users\mryan\git\NAPA-dev\NAPA\tests\data\TEM-functions.txt
-ft C:\Users\mryan\git\NAPA-dev\NAPA\tests\data\TEM-ext-spec-transitions.txt
-sf C:\Users\mryan\git\NAPA-dev\NAPA\tests\data\sel-funcs.txt
-tl C:\Users\mryan\git\NAPA-dev\NAPA\tests\data\tree-file-list.txt
-is C:\Users\mryan\git\NAPA-dev\NAPA\tests\data\int-anc-seq-file-list.txt
-if C:\Users\mryan\git\NAPA-dev\NAPA\tests\data\int-node-func-file-list.txt
-mt dir
-pt 0.01
-nf C:\Users\mryan\git\NAPA-dev\NAPA\tests\results\TEM-phylo-net.dir.txt