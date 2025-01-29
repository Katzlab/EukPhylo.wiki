# General Steps

EukPhylo pipeline is composed of two parts, that can be run individually: Part 1 can be run only once, to assign gene families; Part 2 builds MSA, Trees, implement contamination removal and Concatenation.
It's preferable to run Part 2 with the outputs of Part 1, but this is not required as long as the users files are in the same format (one file per species, with sequences name start by 10 digit code and ends with OGx_xxxxxx. See extended version of the wiki for details)

1. Install EukPhylo
2. Run EukPhylo part 1
   a. with the Hook database or with custom database
   b. with Assembled Transcripts or Assembled Genomes
   c. modularity of options
3. Run EukPhylo part 2
   a. basic running
   b. modularity of options
   c. contamination removal
   d. choosing orthologs and concatenation

# Installing EukPhylo
Scripts can be used as downloaded from the [GitHub](https://github.com/Katzlab/EukPhylo), and should work on any platform
Dependencies & third party tools, along with the versions that we use at the Katz lab
* TrimAl (1.2)
* Guidance (2.2)
* Diamond (0.9.30, compiled with GCC 8.3.0)
* MAFFT (7.475)
* IQ-Tree (2.1.12)
* RAxML (8.2.12)
* BLAST+ (2.9.0)
* Vsearch (2.21.1, compiled with GCC 10.3.0)
* Python (3.9.6, libraries can be installed with Pip)
* ETE3 (pip install ete3)
* BioPython (1.79-foss-2021b)
* tqdm


# EukPhylo part 1 = Assigning Gene families

EukPhylo part 1 runs CDS (genome) or assembled transcripts (transcriptome) through several scripts in order (5 for CDS, 7 for assembled transcripts) to remove bacterial contamination and produce ReadyToGo files. These scripts are run through a ‘wrapper’ script.

## Transcriptomes:
### Set Up:
* A folder called “AssembledTranscripts” with your assembled transcript fasta files
* A folder called “Databases” with the three sub folders:
    * db_BvsE (how we ID likely-bacterial sequences)
    * db_StopFreq (for stop codon assignment)
    * db_OG
        * Hook *.dmnd file ([Current version Hook-1.0.dmnd])
        * Hook *.fasta file ([Current version Hook-1.0.fasta]) 
* A folder called “Scripts” with scripts from [here](https://github.com/Katzlab/PhyloToL-6/tree/main/PTL1/Transcriptomes/Scripts) on Github

### Running:
```
python wrapper.py -1 1 -2 7 --assembled_transcripts AssembledTranscripts -o Output_Folder --genetic_code Universal -d Databases > log.txt
```

Code parameters:
| Parameter | Description|
| :--- |:---  |
|  -1 | Start/first script to run.| 
| -2 | End/last script to run.| 
|--assembled_transcripts | Path to folder with Assembled transcripts in fasta format.| 
| -o | Path to output folder.| 
| --genetic_code | Specified genetic code, name of .txt file with Genetic codes; optional.| 
| -d | Path to Databases folder.| 
| > log.txt | If added to the end of the command, it will output a log file with progress, warning, or error messages.| 

### Output:
1. **ReadyToGo files = AA, NTD**
2. **Summary and statistics of sequences**

### Modularity of options and replacing the Hook database
EukPhylo part 1 for transcriptomes is composed of 7 scripts. User can choose to start or stop at each step by changing the -1 and/or -2 options.
If a user choose to use their own gene families database, they need to replace the Hook.fasta file in the Database folder, and build a diamond version of their own file; with adjusting the naming system of sequences as the only requirement.

To add the XPC option, only available for transcriptomes, user need to add the -x option in their command line.

## Genomes:
### Set Up:
* A folder called “CDS” with your CDS fasta files
* A folder called “Databases” with the three sub folders:
    * db_BvsE (how we ID likely-bacterial sequences)
    * db_StopFreq (for stop codon assignment)
    * db_OG
        * Hook *.dmnd file ([Current version Hook-1.0.dmnd])
        * Hook *.fasta file ([Current version Hook-1.0.fasta]) 
* A folder called “Scripts” with the 10 scripts from [here](https://github.com/Katzlab/PhyloToL-6/tree/main/PTL1/Genomes/Scripts) on Github. To run locally, pull out all scripts into main folder 

### Running:
```
python wrapper.py -1 1 -2 5 --cds CDS -o Output_Folder --genetic_code Gcodes.txt -d Databases > log.txt
```

Code parameters:
| Parameter | Description|
| :--- |:---  |
|  -1 | Start/first script to run.| 
| -2 | End/last script to run.| 
|--cds | Path to folder with CDS files in fasta format.|
|-o | Path to output folder.|
|--genetic_code | Specified genetic code, name of .txt file with Genetic codes; optional.|
|-d | Path to Databases folder.|
|>log.txt |If added to the end of the command, it will output a log file with progress, warning, or error messages.|

### Output:
1. **ReadyToGo files = AA, NTD**
2. **Summary and statistics of sequences**

### Modularity of options and replacing the Hook database
EukPhylo part 1 for genomes is composed of 5 scripts. User can choose to start or stop at each step by changing the -1 and/or -2 options.
If a user choose to use their own gene families database, they need to replace the Hook.fasta file in the Database folder, and build a diamond version of their own file; with adjusting the naming system of sequences as the only requirement.


# EukPhylo part 2 = MSAs, Trees, Contamination Removal, and Concatenation


## MSAs and Trees
### Set up:
In a main project directory:
* Create a `Scripts` folder containing the 8 scripts from GitHub [here](https://github.com/Katzlab/EukPhylo/tree/main/PTL2/Scripts)
    * In addition to the scripts, also add the `trimal-trimAl` and `guidance.v2.02` folders, as downloaded from [here](https://github.com/inab/trimal) and [here](https://github.com/anzaika/guidance)
* Create an empty output folder (e.g. `Output`) for results (i.e. guidance and tree outputs)
* Create a list of ten-digit codes for your target and outgroup taxa called `taxa.txt`
* Create a folder called `R2Gs` that contains the AA ReadyToGo fasta files for all taxa (from `taxa.txt`)
* Create a list of OGs for tree building called `OG_list.txt`


### Running:

Basic running for building MSAs and Trees:

`python3 Scripts/phylotol.py --start raw --end trees --gf_list  OG_list.txt --taxon_list taxa.txt --data R2Gs --output Output  > Output.out`

For additional input parameter options, see table below or run: `python phylotol.py --help`

|Parameter|Description|
|:---|:---|
|`--start`|default = `raw`, choices = {`raw`, `unaligned`, `aligned`, `trees`}, help = 'Stage at which to start running PhyloToL.'|
|`--end`|default = `trees`, choices = {`unaligned`, `aligned`, `trees`}, help = 'Stage until which to run PhyloToL. Options are "unaligned" (which will run up to but not including guidance), "aligned" (which will run up to but not including RAxML), and "trees" which will run through RAxML')|

* '--start', default = 'raw', choices = {'raw', 'unaligned', 'aligned', 'trees'}, help = 'Stage at which to start running PhyloToL.')
* '--end', default = 'trees', choices = {'unaligned', 'aligned', 'trees'}, help = 'Stage until which to run PhyloToL. Options are "unaligned" (which will run up to but not including guidance), "aligned" (which will run up to but not including RAxML), and "trees" which will run through RAxML')
* '--gf_list', default = None, help = 'Path to the file with the GFs of interest. Only required if starting from the raw dataset.')
* '--taxon_list', default = None, help = 'Path to the file with the taxa (10-digit codes) to include in the output.')
* '--data', help = 'Path to the input dataset. The format of this varies depending on your --start parameter. If you are running the contamination loop starting with trees, this folder must include both trees AND a fasta file for each tree (with identical file names other than the extension) that includes an amino-acid sequence for each tip of the tree (with the sequence names matching exactly the tip names).')
* '--output', default = '../', help = 'Directory where the output folder should be created. If not given, the folder will be created in the parent directory of the folder containing the scripts.')


### Modularity of options
Here is a list of options or parameters user can add to the basic command line:

* '--force', action = 'store_true', help = 'Overwrite all existing files in the "Output" folder.')
* Changing tree building program 
    * '--tree_method', default = 'iqtree', choices = {'iqtree', 'raxml', 'all'}, help = 'Program to use for tree-building')

* Changing parameters for blast and Guidance
    * '--blast_cutoff', default = 1e-20, type = float, help = 'Blast e-value cutoff')
    * '--len_cutoff', default = 10, type = int, help = 'Amino acid length cutoff for removal of very short sequences after column removal in Guidance.')
    * '--guidance_iters', default = 5, type = int, help = 'Number of Guidance iterations for sequence removal')
    * '--seq_cutoff', default = 0.3, type = float, help = 'During guidance, taxa are removed if their score is below this cutoff')
    * '--col_cutoff', default = 0.0, type = float, help = 'During guidance, columns are removed if their score is below this cutoff')
    * '--res_cutoff', default = 0.0, type = float, help = 'During guidance, residues are removed if their score is below this cutoff')
    * '--guidance_threads', default = 20, type = int, help = 'Number of threads to allocate to Guidance')

* Enabling the reduction of too similar sequences
    * Necessary options:
        * '--similarity_filter', action = 'store_true', help = 'Run the similarity filter in pre-Guidance')
        * '--sim_cutoff', default = 1, type = float, help = 'Sequences from the same taxa that are assigned to the same OG are removed if they are more similar than this cutoff')
    * Optional options: only apply the option on some taxa
    * '--sim_taxa', default = None, help = 'Path to the file with the taxa (10-digit codes) to apply the similarity filter on.')

* Removing sequences at the start of EukPhylo part 2 (list of sequences known by user to be removed)
    * '--blacklist', type = str, help = 'A text file with a list of sequence names not to consider')

* Removing sequences based on GC composition
    * This needs first to identify the sequences by OGA, OGG, OG6, with the utility script OGidentifiers.py
    * '--og_identifier', default = 'OG', choices = {'OG','OG6','OGA','OGG'}, help = 'Program to use for selecting seq by GC width')


## Contamination Removal 

## Concatenation