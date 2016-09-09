## Quick Start

Running NAPA Analysis requires two steps: 1. network construction and 2. network analysis.  The following quick start example uses data files that can be downloaded from the [[Sample Data]] page.

###Multiple Sequence Alignment Network Analysis

Network construction from a multiple sequence alignment is performed by the aln_mut_pairs module. 

#### aln_mut_pairs parameter description

|  |  |  |
| :------- | :------: | :--------------------- |
| -a   | Required   | Multiple sequence alignment file FASTA file. |
| -wt   | Required   |Accession identifier of the wild type protein sequence   |
| -pf   | Required   |Function map file.   |
| -sf   | Required   |Selected feature file.   |
| -nf   | Required   |Output network file.   |
| -ps   | Optional   |Position subset file   |
| -p   | Optional   |Position adjustment file   |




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