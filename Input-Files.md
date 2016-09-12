## NAPA Input Files

Network construction requires a multiple sequence alignment of protein sequences and optionally an ensemble of phylogenetic trees.  The input formats of the files required for network construction are described below. An example of each file may be found in [[Sample Data]]

<br>
### Multiple Sequence Alignment File

The multiple sequence alignment file contains a set of amino acid sequences for a protein that has undergone rapid adaptation.  The alignment is produced by MUSCLE or CLUSTALW.  The output alignment file is a FASTA file containing the aligned sequences with '-' characters inserted in the sequences.  

[Insert and example command line to create alignment or snippet of aligned file?]

<br>
### Sequence to Function Map File

This file identifies the function or phenotype of each of the sequences in the multiple sequence alignment file.  The file is tab separated with a header line followed by one line per sequence.  Each line has two columns: the identifier of the sequence (FASTA header) followed by the function.

<br>
### Position Subset File

Optionally, network construction can be restricted to a subset of the amino acids.  This file is simply a list of amino acids that should be included in the constructed network.  Positions to include are listed as the numerical position of the amino acid - one position per line in the file.

[Question are positions the position in the MSA file or position in the wild type sequence?  Also, if a position adjustment file is used to force the numbering of the MSA to well known position numbers, is the subset specified with the new adjusted position numbers or the original ones?]

<br>
### Position Adjustment File

Optionally, if the position of amino acids in the multiple sequence alignment file differs from a well know position numbering for a protein, this file can be used to remap positions back to the well known positions.  The file contains one row per 

[Insert description of file contents.  Is it mapping from the MSA to the position number that should be used e.g. position 1 of MSA should now be called 3?  Why does it have AA sequence?  Is that the sequence of the wild type in the alignment?]

<br>
### Selected Function File

This file contains a list (one per line) of the functions (phenotypes) that should be used to construct the network.  The functions listed in the file should be functions that occur in the Sequence to Function Map file. 

[Add more detail on how the selected functions influence the network construction?]


***

The following files are specific to network construction with phylogenetic trees:

<br>
### Selected Transitions File

In addition to selecting features, network construction can focus on transition between features (acquisition of adaptations).  This file (optional) specifies the transitions to focus on.  Transitions are specified - one transitions per line - separated by a tab.  Both functions listed should occur in the Sequence to Function Map file.

<br>
### Tree List File

Sets of phylogenetic trees to be used in directed network construction are created using the Mr. Bayes phylogenetic analysis package.  For example, to run Mr. Bayes on the sample protein sequences, the following command line would be run:
  
        [Insert example of how to run Mr. Bayes to get the trees we need.  Explain any optional parms that are important]

The result of Mr. Bayes analysis is a directory per run of phylogenetic trees.  The Tree List File needed by NAPA contains a fully qualified path to each of the created trees - one per line of the file. The Mr. Bayes tree files can be identified in the run directory by the .tree file extension.

<br>
### Internal Tree Node File

[Description of Internal tree node and how to produce this file is needed here  - I think it involves pycogent - if possible include a command line to get the internal node file any describe and important parameters]

<br>
### Internal Node Function File

[Description of Internal Node Function File and how to produce this file is needed here  - I think it involves R - if possible include a R code / command line and describe any important steps]






   