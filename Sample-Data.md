## Sample Data
Sample data to use with the Quick Start example processing flows:


### (Multiple sequence) alignment based network reconstruction

* [aln.config.yaml](https://github.com/KarchinLab/NAPA/blob/master/napa/tests/config/aln.config.yaml) - Configuration file for the alignment-based network (always required)
* [TEM-SHV-prot-aln.fasta](https://github.com/KarchinLab/NAPA/blob/master/napa/tests/data/TEM-SHV-prot-aln.fasta) - Protein multiple sequence alignment (always required)
* [TEM-pos-list.txt](https://github.com/KarchinLab/NAPA/blob/master/napa/tests/data/TEM-pos-list.txt) - Position re-map file (required when the amino acid residue numbering in the MSA is not sequential)
* [TEM-pos-subset.txt](https://github.com/KarchinLab/NAPA/blob/master/napa/tests/data/TEM-pos-subset.txt) - Position subset (required when a subset of amino acid residue positions is to be included in the network)
* [TEM-functions.txt](https://github.com/KarchinLab/NAPA/blob/master/napa/tests/data/TEM-functions.txt) - Maps FASTA IDs to function categories (required when choosing a subset of sequences in the MSA that belongs to a functional category)
* [TEM-functions-selected.txt](https://github.com/KarchinLab/NAPA/blob/master/napa/tests/data/TEM-functions-selected.txt) - Selected function categories (only sequences belonging to these categories will be included)

### Phylogeny based network reconstruction
* [phylo.dir.config.yaml](https://github.com/KarchinLab/NAPA/blob/master/napa/tests/config/phylo.dir.config.yaml) -  Configuration file for the directed phylogeny-based network (always required when constructing a directed network) 
* [phylo.undir.config.yaml](https://github.com/KarchinLab/NAPA/blob/master/napa/tests/config/phylo.undir.config.yaml) -  Configuration file for the undirected phylogeny-based network (always required when constructing an undirected phylogeny-based network) 
* [TEM-SHV-prot-aln.fasta](https://github.com/KarchinLab/NAPA/blob/master/napa/tests/data/TEM-SHV-prot-aln.fasta) - Protein multiple sequence alignment (always required)
* [TEM-pos-list.txt](https://github.com/KarchinLab/NAPA/blob/master/napa/tests/data/TEM-pos-list.txt) - Position re-map file (required when the amino acid residue numbering in the MSA is not sequential)
* [TEM-pos-subset.txt](https://github.com/KarchinLab/NAPA/blob/master/napa/tests/data/TEM-pos-subset.txt) - Position subset (required when a subset of amino acid residue positions is to be included in the network)
* [TEM-functions.txt](https://github.com/KarchinLab/NAPA/blob/master/napa/tests/data/TEM-functions.txt) - Maps FASTA IDs to function categories (required when choosing a subset of sequences in the MSA that belongs to a functional category)
* [run1](https://github.com/KarchinLab/NAPA/tree/master/napa/tests/data/run1) [run2](https://github.com/KarchinLab/NAPA/tree/master/napa/tests/data/run2) - Directory under which the phylogenetic tree or tree ensemble files are stored.(Required for phylogeny-based networks, contains: 1). trees in Newick format, 2). a FASTA of reconstructed internal node sequences for each tree, and optionally 3). a table of reconstructed functional categories for the internal node sequences).
* [TEM-ext-spec-transitions.txt](https://github.com/KarchinLab/NAPA/blob/master/napa/tests/data/TEM-ext-spec-transitions.txt) - Only consider branches in the phylogeny in which the inferred functional category changes from the first category in this table to the second. (Optional for phylogeny-based network reconstruction). 

<!---
* [tree-file-list.txt](https://github.com/KarchinLab/NAPA/blob/master/napa/tests/data/tree-file-list.txt) - Tree List File
* [int-anc-seq-file-list.txt](https://github.com/KarchinLab/NAPA/blob/master/napa/tests/data/int-anc-seq-file-list.txt) - Tree Internal Nodes
* [int-node-func-file-list.txt](https://github.com/KarchinLab/NAPA/blob/master/napa/tests/data/int-node-func-file-list.txt) - Internal Node Function
-->




