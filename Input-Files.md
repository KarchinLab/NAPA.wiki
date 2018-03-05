## NAPA Input Files

Network construction requires a multiple sequence alignment of protein sequences for reconstructing both the alignment and phylogeny based networks. A phylogenetic tree or an equilibrated ensemble of Bayesian trees input, with reconstructed internal (ancestral) node sequences is additionally required when constructing phylogeny based networks. The input formats of the files required for network construction are described below. An example of each file may be found in [[Sample Data]]

### FASTA formatted Multiple Sequence Alignment File (Required)
The file for the `aln_fasta_file` parameter contains a set the amino acid sequences of a set of functional orthologs, aligned with 
[standard multiple sequence alignment tools](https://en.wikipedia.org/wiki/List_of_sequence_alignment_software#Multiple_sequence_alignment).  The multiple sequence alignment needs to be in the FASTA format, with standard amino acid characters and gap characters '-', e.g.:  

 ```
>PSE_4_partial
---MKFLLAFSLLIPSVVFASSSKFQQVEQDVKAIEVSLS
ARIGVSVLDTQNGEYWD-YNADERFPMMSTFKVVLCGAVL
>SHV_1_partial
--MRYIRLCIISLLATLPLAVHASPQPLEQ-IKLSESQLS
GRVGMIEMDLASGRTLTAWRADERFPMMSTFKVVLCGAVL
>TEM-1_partial
MSIQHFRVALIPFFAAFCLPVFAHPETLVK-VKDAEDQLG
ARVGYIELDLNSGKILESFRPEERFPMMSTFKVLLCGAVL
```

### Position Re-map File (Optional)

If the position of amino acids in the multiple sequence alignment file differs from a well-known, widely used protein position numbering scheme, this file can be used to re-map positions back to the well known positions. The file for the `pos_list_file` configuration parameter contains one row per position in the alignment. The position in the first column in the alignment will be mapped to the number given in the first row of this re-map file. The mapping should be in the first column, as further columns of the re-map file are ignored.

```
3	M
4	S
5	I
6	Q
7	H
8	F
9	R
10	V
...
```
In the example above, the first position (first column in the MSA) would be referred to as the third position in the protein numbering, the second position in the alignment as the fourth, etc. The second column is ignored, and the user can specify the wild type or reference residues there.

### Position Subset File (Optional)

Network construction can be restricted to a subset of the amino acids. The user may choose to provide a list of residues of interest in a separate file, rather than through the `protein_ranges` parameter in the configuration file. This file for this `pos_subset_file` parameter is simply a list of amino acids that should be included in the constructed network. Positions to include are listed as the numerical position of the amino acid - one position per line in the file. NOTE: **If positions have been remapped through a position adjustment file, the remapped positions, rather than raw alignment columns have to be used.**

```
23
24
25
26
27
28
29
...
```

### Sequence to Function Map File (Optional)

The file for the `prot_func_file` configuration parameter identifies the function or phenotype category (if multiple categories exist and are known) of some or all of the sequences in the multiple sequence alignment file. This file is tab separated with a header line followed by one line per sequence. Each line has two columns: the identifier of the sequence (FASTA header without the ">") followed by the functional category. 
```
leafnode   function
TEM_1      2b
TEM_2      2b
TEM_3      2be
TEM_4      2be
...
```
For TEM \beta-lactamases, there is a well known [functional classification](http://aac.asm.org/content/54/3/969.full)

### Selected Function File (Optional)
The file the `sel_prot_func_file` parameter contains a list (one per line) of the functions (phenotypes) that should be used to construct the network. The functions listed in the file should be a subset of the functions that occur in the Sequence to Function Map file. Only the sequences with a functional assignment contained in this file will be used to construct the alignment based network. For the phylogeny based network, only the sub-tree(s) encompassing sequences with corresponding selected functions will be used. 

```
2be
2ber
```

<!---
[Add more detail on how the selected functions influence the network construction?]
-->

***
The following files are specific to the phylogeny based network construction:


### Selected Functional Transitions File (Optional)
As mutations arise along the phylogeny branch, the function of the corresponding (internal node) sequences can change. To allow only a subset of all possible functional category changes observed along branches of the phylogeny, a subset of transitions between all sequence associated categories should be specified in the file for the `func_transitions_file` configuration parameter. Transitions are specified - one transitions per line - separated by a tab, and both functions listed should occur in the Sequence to Function Map file.

```
2b	2be
2br	2ber
2be	2be
```

### Phylogeny ensemble trees and associated data 
Sets of phylogenetic trees to be used in directed and undirected phylogeny based network construction can be created using the [MrBayes](http://mrbayes.sourceforge.net/) phylogeny inference package. The tree and associated information files should be provided in the same directory and the file types should differ by suffix. There should be two to three file types associated with a given tree in the ensemble:


#### Phylogenetic tree file (Required)
The tree, with branch lengths and internal node names specified, in standard Newick format (Required). 
For example, from `run1.15020000.int_nwk.tree` :

```
(...(...(...(TEM_90:0.01,TEM_168:0.01)edge134:0.00)edge135:0.00,TEM_183:0.02)edge136:0.00)edge137:0.00,TEM_1:0.01)edge138:0.00)edge139:0.01)

```
Here, internal nodes are of the form edge\<number\>.


#### Internal node sequence file (Required)
A FASTA formatted alignment of internal tree node sequences in the Newick formatted tree 
[reconstructed](http://pycogent.org/cookbook/using_likelihood_to_perform_evolutionary_analyses.html#reconstructing-ancestral-sequences) from that tree and the leaf node multiple sequence alignment. For example, from `run1.15020000.nwk.tree.anc.prot.fasta`.
 
```
>edge137
MSIQHFRVALIPFFAAFCLPVFAHPETLVKDVKDAEDQLGARVGYIELDLNSGKILESFR
...
>edge138
MSIQHFRVALIPFFAAFCLPVFAHPETLVKDVKDAEDQLGARVGYIELDLNSGKILESFR
...
>edge139
MSIQHFRVALIPFFAAFCLPVFAHPETLVKDVKDAEDQLGARVGYIELDLNSGKILESFR
...
```
Only internal node sequences are provided here, as the leaf node sequences are simply the multiple sequence alignment.

#### Reconstructed functional categories file (Optional) 
To include only sequences with a given functional annotation, each tree file has to have an associated file containing the [reconstructed functional categories](http://lukejharmon.github.io/ilhabela/instruction/2015/07/03/ancestral-states-2/) for each internal node. For example, from `run1.15020000.internalStates.txt`

```
...
"edge137" "2b"
"edge138" "2b"
"edge139" "2b"
...
```
<!---
        [Insert example of how to run Mr. Bayes to get the trees we need.  Explain any optional parms that are important]
The result of Mr. Bayes analysis is a directory per run of phylogenetic trees.  The Tree List File needed by NAPA contains a fully qualified path to each of the created trees - one per line of the file. The Mr. Bayes tree files can be identified in the run directory by the .tree file extension.

-->





   