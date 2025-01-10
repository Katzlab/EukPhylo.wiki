PhyloToL version 6 is designed to be a modular, accessible pipeline that includes sophisticated data curation methods, including a newly designed method of phylogeny-informed contamination removal, gene families homology estimation, and generating multisequence alignments (MSAs) and gene trees. More details can be found in the manuscript files here (**TBD insert BioRxiv link**)

The core PhyloToL pipeline comprises two main components, which we refer to as PhyloToL parts 1 and 2. PhyloToL part 1 takes input sequences from a whole genome or transcriptome assembly, applies several curation steps, and provides initial homology assessment against a customizable database of reference sequences to assign GFs. Part one outputs a fasta file of curated nucleotide and amino acid sequences with gene families assigned, as well as a dataset of descriptive statistics (e.g. length, coverage, and composition) for each input sample. PhyloToL part 2 is highly modular; for a given selection of taxa and GFs it stringently assesses homology by iterating the tool Guidance (Penn et al., 2010; Sela et al., 2015), which outputs an MSA for each gene family. From MSAs it builds gene trees, and then includes an innovative workflow for tree topology-based contamination removal. 

We also provide a suite of utility scripts for describing data output by PhyloToL (e.g. basic sequence statistics such as composition, coverage, and length) as well as performing some of PhyloToL's more complex operations (e.g. "clade-grabbing") in a stand-alone form.

Example output files for PhyloToL part 2 and the contamination loop can be found [here](https://doi.org/10.6084/m9.figshare.26662018.v1).

## PhyloToL Part 1 – Gene family assignment
* [Overview and modularity](https://github.com/Katzlab/PhyloToL-6/wiki/phylotol-part-1:-gf-assignment#overview-and-modularity)
* [Setup](https://github.com/Katzlab/PhyloToL-6/wiki/phylotol-part-1:-gf-assignment#setup)
* [The Hook Database](https://github.com/Katzlab/PhyloToL-6/wiki/phylotol-part-1:-gf-assignment#the-hook-database)
* [Running PhyloToL Part 1](https://github.com/Katzlab/PhyloToL-6/wiki/PhyloToL-Part-1:-gf-assignment#running-phylotol-part-1)
  * [Processing transcriptomes](https://github.com/Katzlab/PhyloToL-6/wiki/phylotol-part-1:-gf-assignment#processing-transcriptomes)
  * [Processing genomes](https://github.com/Katzlab/PhyloToL-6/wiki/Part1phylotol-part-1:-gf-assignment#processing-genomes)

## PhyloToL Part 2 – MSAs, gene trees, and contamination loop
* [Overview and modularity](https://github.com/Katzlab/PhyloToL-6/wiki/phylotol-part-2:-MSAs,-trees,-and-contamination-loop#overview-and-modularity)
* [Setup](https://github.com/Katzlab/PhyloToL-6/wiki/phylotol-part-2:-MSAs,-trees,-and-contamination-loop#setup)
* [Databases](https://github.com/Katzlab/PhyloToL-6/wiki/phylotol-part-2:-MSAs,-trees,-and-contamination-loop#databases)
* [Running PhyloToL Part 2](https://github.com/Katzlab/PhyloToL-6/wiki/phylotol-part-2:-MSAs,-trees,-and-contamination-loop)
  * [Overlap and similarity filters](https://github.com/Katzlab/PhyloToL-6/wiki/phylotol-part-2:-MSAs,-trees,-and-contamination-loop#overlap-and-similarity-filters)
  * [Guidance](https://github.com/Katzlab/PhyloToL-6/wiki/phylotol-part-2:-MSAs,-trees,-and-contamination-loop#guidance) 
  * [Gene trees](https://github.com/Katzlab/PhyloToL-6/wiki/phylotol-part-2:-MSAs,-trees,-and-contamination-loop#gene-trees)
  * [Contamination loop: phylogeny-informed contamination removal](https://github.com/Katzlab/PhyloToL-6/wiki/phylotol-part-2:-MSAs,-trees,-and-contamination-loop#contamination-loop)

## Other
* [Utility scripts](https://github.com/Katzlab/PhyloToL-6/wiki/Utilities)
* [Troubleshooting and FAQs](https://github.com/Katzlab/PhyloToL-6/wiki/Troubleshooting_FAQs)
 * [FAQs](https://github.com/Katzlab/PhyloToL-6/wiki/TroubleShooting-&-FAQs#faqs)

