# Current programs
Here is a list of the current programs in phyx. These will be made when you run make or you can make an individual one if you run make <name>.
 
For the programs if you need help running them then start the program and type -h and it will print out a menu with the options and what the options are for.

If you would like to process a large number of files at once a simple command line for loop will let you do that. An example would be if you have a few thousand fasta files that you would like to remove all ambiguous data from, you can run a line of code such as this.

ex: for x in *.fa; do ./pxclsq -s $x -o $x-cln -p 0.0; done

* **pxbd**: a birth death simulator
* **pxboot**: sequence alignment resampling (bootstrap or jackknife)
* **pxconseq**: a consensus sequence constructor for an alignment
* **pxcontrates**: a brownian and ou estimator
* **pxfqfilt**: a fastq filter given a mean quality
* **pxmrca**: information about an mrca
* **pxmrcacut**: a mrca cutter
* **pxmrcaname**: a mrca label maker
* **pxnni**: a nni changer
* **pxnw**: simple needleman-wunsch
* **pxsw**: simple smith waterman
* **pxrevcomp**: a reverse complementor
* **pxstrec**: a state reconstructor
* **pxstofa**: a seq file converter to fasta
* **pxstophy**: a seq file converter to phylip
* **pxstonex**: a seq file converter to nexus
* **pxseqrecode**: a sequence alignment recoder. Currently only to RY-coding, but more coming.
* **pxrr**: rerooting and unrooting trees
* **pxrmt**: pruning trees (like rm but for trees)
* **pxconcat**: an alignment concatenator

This is a concatenation program designed to rapidly concatenate thousands of files. An example would be if you have a folder with a mixture of files that end in .fa,.phy,.nexus you can run the following line.

ex: ./pxconcat -s *.phy *.fa *.nexus -o concatenated.fa -p partitions.model

This will create a file called concatenated.fa with the sequences concatenated in the order they would appear if you type ls on the command line. It will also create a partition file called partitions.model that can be used with RAxML.

* **pxclsq**: cleanseqs (clean sites based on missing or amb data)
* **pxaatocdn**: converts AA alignment and unaligned nucleotide to codon alignment
* **pxupgma**: builds a basic upgma tree
* **pxtlate**: Translate nucleotide sequences
* **pxrms**: pruning seqs (like rm but for seqs)
* **pxnjoi**: Basic neighbor joining program

# Programs in development
* **pxnprs**: calcuate a time calibrated tree with NPRS
* **pxlstr**: information about trees in a file (like ls but for a tree file)
* **pxlssq**: information about seqs in a file (like ls but for a seq file) (JWB)
* **pxtrseq**: tree-seq; remove from tree and alignment taxa not found in both (JWB)
* **pxgbdb**: a basic genbank database creator
* **pxcoal**: gene trees in species trees; simulation and probabilities. (JWB)

# Programs in planning