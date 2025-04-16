EukPhylo version 1.0 is designed to be a modular, accessible pipeline that includes sophisticated data curation methods, including a newly designed method of phylogeny-informed contamination removal, gene families homology estimation, and generating multisequence alignments (MSAs) and gene trees. More details can be found in the manuscript files (pending publication)

The core EukPhylo pipeline comprises two main components, which we refer to as EukPhylo parts 1 and 2. EukPhylo part 1 takes input sequences from a whole genome or transcriptome assembly, applies several curation steps, and provides initial homology assessment against a customizable database of reference sequences to assign GFs. Part one outputs a fasta file of curated nucleotide and amino acid sequences with gene families assigned, as well as a dataset of descriptive statistics (e.g. length, coverage, and composition) for each input sample. EukPhylo part 2 is highly modular; for a given selection of taxa and GFs it stringently assesses homology by iterating the tool Guidance (Penn et al., 2010; Sela et al., 2015), which outputs an MSA for each gene family. From MSAs it builds gene trees, and then includes an innovative workflow for tree topology-based contamination removal. 

Note that we initially developped EukPhylo with Guidance v2.0.2, and then updated the pipeline with the newest version (Guidance v1), some changes in the script might be necessary if users are using the first or second version of the tool.

We also provide a suite of utility scripts for describing data output by EukPhylo (e.g. basic sequence statistics such as composition, coverage, and length) as well as performing some of EukPhylo's more complex operations (e.g. "clade-grabbing") in a stand-alone form.

Note that EukPhylo used to go by the name of "PhyloToL," hence some residual instances where we refer to "PTL1" and "PTL2" instead of "EukPhylo part 1" and "EukPhylo part 2" respectively (for instance, in the Github folder structure).

> Note: The EukPhylo pipeline is currently being dockerised for easier installation and use. This is still in progress so please do not install. More information about the dockerfile can be found here -  [Docker branch](https://github.com/Katzlab/EukPhylo/tree/Docker)
## Dockerfile

We are in the process of containerizing EukPhylo with Docker, and we have started with Part 2. This work is ongoing, and users will need to have the docker software running and installed. The [docker file](https://github.com/Katzlab/EukPhylo/blob/Docker/PTL2/Dockerfile) for part 2 can be executed with:

```bash
# Build the container
docker build -f Dockerfile.txt . --tag eukphylo


# Current command is:
docker run -it \
    --mount type=bind,src=$(pwd)/databases,dst=/Databases \
    --mount type=bind,src=$(pwd)/input_data,dst=/Input_data \
    --mount type=bind,src=$(pwd)/output_data,dst=/Output_data \
    eukphylo
```
An example for running the dockerfile that takes in an OGlist, taxonlist, and R2Gs as input. It also requires an Output folder.
```
# Build the container 
# Note: This needs to only be done once.
docker build -f Dockerfile.txt . --tag eukphylo
```
> :warning: Do not change the "dst=/$(path)", only change "src=$(pwd)"
```
docker run -it \
--mount type=bind,src=/Users/gani/phylotol_ms/Docker/PT2/OG_list.txt,dst=/EukPhylo/PTL2listofOGs.txt \
--mount type=bind,src=/Users/gani/phylotol_ms/Docker/PT2/taxon_list.txt,dst=/EukPhylo/PTL2taxon_list.txt \
--mount type=bind,src=/Users/gani/phylotol_ms/Docker/PT2/R2G,dst=/Input_data \
--mount type=bind,src=/Users/gani/phylotol_ms/Docker/PT2/Output_data,dst=/Output_data \
eukphylo
```

After development, GitHub CICD workflows can be added to automatically build and release the dockerfile for the end user.


## EukPhylo Part 1 – Gene family assignment
* [Overview and modularity](https://github.com/Katzlab/EukPhylo/wiki/EukPhylo-part-1:-gf-assignment#overview-and-modularity)
* [Setup](https://github.com/Katzlab/EukPhylo/wiki/EukPhylo-part-1:-gf-assignment#setup)
* [The Hook Database](https://github.com/Katzlab/EukPhylo/wiki/EukPhylo-part-1:-gf-assignment#the-hook-database)
* [Running EukPhylo Part 1](https://github.com/Katzlab/EukPhylo/wiki/EukPhylo-Part-1:-gf-assignment#running-EukPhylo-part-1)
  * [Processing transcriptomes](https://github.com/Katzlab/EukPhylo/wiki/EukPhylo-part-1:-gf-assignment#processing-transcriptomes)
  * [Processing genomes](https://github.com/Katzlab/EukPhylo/wiki/EukPhylo-part-1:-gf-assignment#processing-genomes)

## EukPhylo Part 2 – MSAs, gene trees, and contamination loop
* [Overview and modularity](https://github.com/Katzlab/EukPhylo/wiki/EukPhylo-part-2:-MSAs,-trees,-and-contamination-loop#overview-and-modularity)
* [Setup](https://github.com/Katzlab/EukPhylo/wiki/EukPhylo-part-2:-MSAs,-trees,-and-contamination-loop#setup)
* [Databases](https://github.com/Katzlab/EukPhylo/wiki/EukPhylo-part-2:-MSAs,-trees,-and-contamination-loop#databases)
* [Running EukPhylo Part 2](https://github.com/Katzlab/EukPhylo/wiki/EukPhylo-part-2:-MSAs,-trees,-and-contamination-loop)
  * [Overlap and similarity filters](https://github.com/Katzlab/EukPhylo/wiki/EukPhylo-part-2:-MSAs,-trees,-and-contamination-loop#overlap-and-similarity-filters)
  * [Guidance](https://github.com/Katzlab/EukPhylo/wiki/EukPhylo-part-2:-MSAs,-trees,-and-contamination-loop#guidance) 
  * [Gene trees](https://github.com/Katzlab/EukPhylo/wiki/EukPhylo-part-2:-MSAs,-trees,-and-contamination-loop#gene-trees)
  * [Contamination loop: phylogeny-informed contamination removal](https://github.com/Katzlab/EukPhylo/wiki/EukPhylo-part-2:-MSAs,-trees,-and-contamination-loop#contamination-loop)

## Other
* [Utility scripts](https://github.com/Katzlab/EukPhylo/wiki/Utilities)
* [Troubleshooting and FAQs](https://github.com/Katzlab/EukPhylo/wiki/Troubleshooting_FAQs)
 * [FAQs](https://github.com/Katzlab/EukPhylo/wiki/TroubleShooting-&-FAQs#faqs)

