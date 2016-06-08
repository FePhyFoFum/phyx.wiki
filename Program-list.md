# Current programs
Here is a list of the current programs in phyx. These will be made when you run make or you can make an individual one if you run make <name>.
 
For the programs if you need help running them then start the program and type `-h` and it will print out a menu with the options and what the options are for.

If you would like to process a large number of files at once a simple command line for loop will let you do that. An example would be if you have a few thousand fasta files that you would like to remove all ambiguous data from, you can run a line of code such as this:
```
for x in *.fa; do ./pxclsq -s $x -o $x-cln -p 0.0; done
```
The programs can also automatically pipe the output of one into another the input of another. An example of this could be to take the aligned amino acid sequences and guide that to align nucleotide sequences, then clean the file, then create a quick neighbor joining tree using 3 processors.
```
./pxaatocdn -a AminoAcid.fa -n Nucleotide.fa || ./pxclsq -p 0.0 || ./pxnj -n 3 -o output_tree.tre
```
* **pxbdfit**: diversification model inference

Fit a diversification model to an ultrametric tree. Model is controlled by the `-m` flag, either "bd" (default) or "yule". Returns model parameters (b, d, r, e), likelihood, aic, and tree statistics.
```
./pxbdfit -t tree.tre -m "yule"
```
* **pxbdsim**: a birth death simulator

This program is a birth death simulator that allows the user to either specify the number of extant species (`-e`) or the simulation can be run for a given amount of time (`-t`). The simulator also allows for the incorporation of the taxa that have gone extinct (via the `-s` flag).
```
./pxbdsim -e 100 -s -b 1 -d .5 -o outputfile
```
* **pxbp**: prints out bipartitions that make up the tree

This program takes in a tree file and prints out all the bipartitions that compose the tree.
```
./pxbp -t Tree.tre -o bipartitions
```
* **pxbpseq**: prints out bipartions from a sequence file
* **pxboot**: sequence alignment resampling (bootstrap or jackknife)

This program is designed to either run a bootstrap or a jackknife on the data. If a bootstrap is run then there is no need to specify an amount but for a jackknife the jackknife percentage must be specified with (`-f`) 
```
./pxboot -s Alignment -o outfile
```
* **pxconseq**: a consensus sequence constructor for an alignment
* **pxcontrates**: a brownian and ou estimator
* **pxfqfilt**: a fastq filter given a mean quality
* **pxlstr**: information about trees in a file (like ls but for a tree file)

Prints summary information about trees, including whether it is rooted/binary/ultrametric, number of terminals, tree length, etc.
```
./pxlstr -t tree.tre
```
* **pxmrca**: information about an mrca
* **pxmrcacut**: a mrca cutter
* **pxmrcaname**: a mrca label maker
* **pxnni**: a nni changer

This is a basic nearest neighbor interchange program. Takes in a newick or nexus file with one or more trees and performs a nearest neighbor interchange.
```
./pxnni -t TreeFile.tre -o Outfile.tre
```
* **pxnw**: simple needleman-wunsch

This is a simple alignment program that performs an analysis of pairwise alignments using the Needleman Wunch algorithm for all sequences in the file. It has the options of outputting the scores (`-o`) and the alignment (`-a`). The program also allows the user to input a matrix or uses EDNA for DNA and Blossum62 for AA as defaults.
```
./pxnw -s unaligned file -o ScoresFile -a alignments -m matrix
```

* **pxsw**: simple smith waterman

This is a simple alignment program that performs an analysis of pairwise alignments using the Smith Waterman algorithm for all sequences in the file. It has the options of outputting the scores (`-o`) and the alignment (`-a`). The program also allows the user to input a matrix or uses EDNA for DNA and Blossum62 for AA as defaults.
```
./pxsw -s unaligned file -o ScoresFile -a alignments -m matrix
```
* **pxrevcomp**: a reverse complementor
```
./pxrevcomp -s SequenceFile -o Reverse_complemented_SequenceFile.fa 
```
* **pxstrec**: a state reconstructor

This is a program that does some ancestral state reconstruction and stochastic mapping of categorical characters. There are a number of options and the requirement for a control file. The control file can be as simple as `ancstates = _all_` which designates that you want ancestral states calculated for each node. The can then be output on a tree in a file given by an `-o FILE` option. If you only want to look at particular nodes, these can be designated in the control with the `mrca = MRCANAME tipid1 tipid2`. Then the MRCANAME can be given at the `ancstates = MRCANAME`. If you would like stochastic mapping with the time in the state mapped you can use the same format but instead of `ancstates` you would put `stochtime`. For stochastic number of events `stochnumber` or ``stochnumber_any`. For the stochastic mapping, you will need to designate an MRCA or MRCAs (not _all_). Multiple can be separated by commas or spaces. You can output these to a file with `-n` for number of events, `-a` for the total number of events, and `-m` for the duration. 

`pxstrec -d test.data-t test.tre -c config -o test.tre.anc`
 
* **pxstofa**: a seq file converter to fasta
```
./pxstofa -s SequenceFile -o SequenceFile.fa
```
* **pxstophy**: a seq file converter to phylip
```
./pxstonex -s SequenceFile -o SequenceFile.phy
```
* **pxstonex**: a seq file converter to nexus
```
./pxstonex -s SequenceFile -o SequenceFile.nex
```
* **pxrecode**: a sequence alignment recoder. Currently only to RY-coding, but more coming.

Program is designed to recode nucleotide files to RY-coding.
```
./pxrecode -s NucleotideFile.fa -o RecodedFile.fa
```
* **pxrr**: rerooting and unrooting trees

By default this program re-roots the trees based off of given outgroup(s) (alternatively, trees can be un-rooted through using the `-u` flag). If not all the outgroups are found in the tree the program will re-root the tree based on the outgroups that are available. It provides a useful tool for re-rooting thousands of trees which can then be used for analyzing gene discordance across phylogenies.
```
./pxrr -t tree.tre -g outgroup1,outgroup2 -o RerootedTree.tre
```
* **pxrmt**: pruning trees (like rm but for trees)
 
This program is designed to take in a tree and prune tips from the tree that are not wanted, tips can be given either as a comma separated list or can be given in a file.
```
./pxrmt -t tree.tre -n Unwantedtip1,Unwantedtip2 -o trimmedtree.tre
```
* **pxconcat**: an alignment concatenator

This is a concatenation program designed to rapidly concatenate thousands of files (~5 seconds on 2500 files using one processor). An example of how to run this would be if you have a folder with a mixture of files that end in .fa,.phy,.nexus you can run the following line.
```
./pxcat -s *.phy *.fa *.nexus -o concatenated.fa -p partitions.model
```
This will create a file called concatenated.fa with the sequences concatenated in the order they would appear if you type ls on the command line. It will also create a partition file called partitions.model that can be used with RAxML.

* **pxclsq**: cleanseqs (clean sites based on missing or amb data)

This is a sequence alignment cleaning program, designed to help you rapidly remove ambiguous and missing data from an alignment file. The program requires you to specify a file you want cleaned and the propotion of data in the matrix you are ok with being ambiguous. An example would be if you want no missing data, you could run it as follows.
```
./pxclsq -s file.fa -p 0.0 -o outfile.fa
```
* **pxaatocdn**: converts AA alignment and unaligned nucleotide to codon alignment

This is a program that lets you give an amino acid alignment and an unaligned nucleotide sequence. The nucleotide sequence will then be turned into a codon alignment based on the amino acid alignment. The sequences in the amino acid alignment do not need to be in the same order as the nucleotide file.
```
./pxaatocdn -a aligned_aa.fa -n nucleotide.fa -o codon.fa
```
* **pxupgma**: builds a basic upgma tree

This is a basic upgma tree builder, definitely not for making publishable trees, it's here because there are not many out there and it's useful if you're teaching a phylogenetics class and need an example of one of the earliest ways trees were made. It also prints the distance matrix to the screen.
```
./pxupgma -s Alignment.fa -o Tree.tre
```

* **pxtlate**: Translate nucleotide sequences

This is a translate programs that will take nucleotide sequences and translate them to their corresponding amino acid sequences. It uses the standard translation table.
```
./pxtlate -s nucleotide.fa -o translated.fa
```
* **pxrms**: pruning seqs (like rm but for seqs)

This program is designed to delete sequences from a file, through the input of a file with the sequences you wish to delete that are all on a separate line.
```
./pxrms -s SeqFile.fa -r FileWithListToRemove.txt
```
* **pxnj**: Basic neighbor joining program

This is a basic neighbor joining program that will produce trees with the cannonical branch lengths, # of substitutions instead of substitutions per base pair. It allows for parallel processing and is designed to be extremely rapid to give a rough idea of what the final tree will come out to be before doing an ML or Bayesian analysis.
```
./pxnj -s sequence_file.fa -o output_tree.tre -n # of procs
```
* **pxseqgen**: Sequence simulation program

This is a sequence simulator that allows the user to give a tree and specify a model of evolution and sequences will be generated for that tree under the model. Some features are that it allows for the model of evolution to change at nodes along the tree using the (`-m`) option. The program also allows the user to specify rate variation through a value for the shape of the gamma distribution with the (`-g`) option and the user is able to specify the proportion of invariable sites the would like to include using the (`-i`) option. Other options can be found from the help menu by typing (`-h`) after the program.

For multimodel simulations it is easiest to print out the node labels on your tree originally using the (`-p`) option.
Once you know the nodes that you would like the model to change at you can specify these nodes on the input using the (`-m`) option. An example if you wanted two models of evolution on your tree one for the tree and one where it changes at node two, you would enter the command as follows.

if the model you want for the tree is: (.33,.33,.33,.33,.33) where values correspond to (A<->C,A<->G,A<->T,C<->G,C<->T,G<->T)

and the model you want to change to at node two is: (.30,.30,.20,.50,.40) where values correspond to (A<->C,A<->G,A<->T,C<->G,C<->T,G<->T)

The command would be as follows
```
./pxseqgen -t your_tree.tre -o outfile.txt -m A<->C,A<->G,A<->T,C<->G,C<->T,G<->T,Node#,A<->C,A<->G,A<->T,C<->G,C<->T,G<->T

./pxseqgen -t your_tree.tre -o outfile.txt -m .33,.33,.33,.33,.33,.33,2,.3,.3,.2,.5,.4,.2
```
# Programs in development
* **pxnprs**: calculate a time calibrated tree with NPRS
* **pxlssq**: information about seqs in a file (like ls but for a seq file) (JWB)
* **pxtrseq**: tree-seq; remove from tree and alignment taxa not found in both (JWB)
* **pxgbdb**: a basic genbank database creator

# Programs in planning
* **pxcoal**: gene trees in species trees; simulation and probabilities. (JWB)