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
* A folder called “Scripts” with scripts from [here](https://github.com/Katzlab/PhyloToL-6/tree/main/PTL1/Transcriptomes/Scripts) on GitHub

### Running:
```
python wrapper.py -1 1 -2 7 --assembled_transcripts AssembledTranscripts -o Output_Folder --genetic_code Universal -d Databases > log.txt
```

Code parameters:
| Parameter | Description|
| :--- |:---  |
|`-1` | Start/first script to run.| 
|`-2` | End/last script to run.| 
|`--assembled_transcripts` | Path to folder with Assembled transcripts in fasta format.| 
|`-o` | Path to output folder.| 
|`--genetic_code` | Specified genetic code, name of .txt file with Genetic codes; optional.| 
|`-d` | Path to Databases folder.| 
|`> log.txt` | If added to the end of the command, it will output a log file with progress, warning, or error messages.| 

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
* A folder called “Scripts” with the 10 scripts from [here](https://github.com/Katzlab/PhyloToL-6/tree/main/PTL1/Genomes/Scripts) on GitHub. To run locally, pull out all scripts into main folder 

### Running:
```
python wrapper.py -1 1 -2 5 --cds CDS -o Output_Folder --genetic_code Gcodes.txt -d Databases > log.txt
```

Code parameters:
| Parameter | Description|
| :--- |:---  |
|`-1` | Start/first script to run.| 
|`-2` | End/last script to run.| 
|`--cds` | Path to folder with CDS files in fasta format.|
|`-o` | Path to output folder.|
|`--genetic_code` | Specified genetic code, name of .txt file with Genetic codes; optional.|
|`-d` | Path to Databases folder.|
|`>log.txt` |If added to the end of the command, it will output a log file with progress, warning, or error messages.|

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

|Flag|Options|Help|
|:---|:-------|:---|
|`--start`|default = `raw`, choices = `raw`, `unaligned`, `aligned`, `trees`|Stage at which to start running PhyloToL|
|`--end`|default = `trees`, choices = `unaligned`, `aligned`, `trees`|Stage until which to run PhyloToL. Options are `unaligned` (which will run up to but not including guidance), `aligned` (which will run up to but not including RAxML), and `trees` which will run through RAxML')|
|`--gf_list`|default = None|Path to the file with the GFs of interest. Only required if starting from the raw dataset|
|`--taxon_list`|default = None| Path to the file with the taxa (10-digit codes) to include in the output|
|`--data`|default = None|Path to the input dataset. The format of this varies depending on your --start parameter. If you are running the contamination loop starting with trees, this folder must include both trees AND a fasta file for each tree (with identical file names other than the extension) that includes an amino-acid sequence for each tip of the tree (with the sequence names matching exactly the tip names)|
|`--output`|default = `../`|Directory where the output folder should be created. If not given, the folder will be created in the parent directory of the folder containing the scripts|


### Modularity of options
Below are several optional ways to parameterize EukPhylo Part 2

**General:**
|Parameter|Options|Help|
|:---|:---|:---|
|`--force`|action = store_true|Overwrites all existing files in the `Output` folder|
|`--tree_method`|default = `iqtree`, choices = {`iqtree`, `raxml`, `all`|Change tree building software|

**For BLAST and GUIDANCE:**
|Parameter|Options|Help|
|:---|:---|:---|
|`--blast_cutoff`|default = 1e-20, type = float|Blast e-value cutoff|
|`--len_cutoff`|default = 10, type = int|Amino acid length cutoff for removal of very short sequences after column removal in Guidance|
|`--guidance_iters`|default = 5, type = int|Number of Guidance iterations for sequence removal|
|`--seq_cutoff`|default = 0.3, type = float|During guidance, taxa are removed if their score is below this cutoff|
|`--col_cutoff`|default = 0.0, type = float|During guidance, columns are removed if their score is below this cutoff|
|`--res_cutoff`|default = 0.0, type = float|During guidance, residues are removed if their score is below this cutoff|
|`--guidance_threads`|default = 20, type = int|Number of threads to allocate to Guidance|

**For reducing number of similar sequences:**
|Required parameter|Options|Help|
|:---|:---|:---|
|`--similarity_filter`|action = store_true|Run the similarity filter in pre-Guidance|
|`--sim_cutoff`|default = 1, type = float|Sequences from the same taxa that are assigned to the same OG are removed if they are more similar than this cutoff|

|Optional parameter|Options|Help|
|:---|:---|:---|
|`--sim_taxa`|default = None|A file listing taxa (10-digit codes) to apply the similarity filter on (e.g. sim_taxa.txt)|

**For removing poor sequences (user informed):**
|Parameter|Options|Help|
|:---|:---|:---|
|`--blacklist`|type = str|A file listing sequence IDs to remove from analysis (e.g. to_remove.txt)|

**For removing sequences based on GC composition:**

*Note: you must first identify sequences with OGA, OGG, OG6 using the GC_identifier.py script [here](https://github.com/Katzlab/EukPhylo/tree/main/Utilities/for_fastas) on GitHub*
|Parameter|Options|Help|
|:---|:---|:---|
|`--og_identifier`|default = `OG`, choices = `OG`,`OG6`,`OGA`,`OGG`|Select sequences by GC width|

## Contamination Removal 
Contamination removal within EukPhylo (also called Contamination Loop) allows for sequence removal based on Sisters/Subsisters identification or based on Clades diversity. An examplar run is available in [Figshare](https://figshare.com/articles/dataset/Examplar_runs_PhyloToL_and_CLoop/26662018)

### Set up 
* An input folder (called for example Input), with both 
    * the treefiles 
    * the fasta files matching the trees
    * both set of files need to be name exactly the same except the extension (ex: File1.fasta, File1.tree)
* An empty output folder (called for example Output)
* a txt file containing the rules for contamination removal
* the Scripts Folder

### Running
Basic running of the Contamination loop, with the sister mode:

`python3 Scripts/eukphylo.py  --start trees --end trees --data Input --output Output --contamination_loop seq --sister_rules sister_rules_file.txt  > log.out`

Basic running of the Contamination loop, with the clade mode:

`python3 Scripts/eukphylo.py  --start trees --end trees --data Input --output Output --contamination_loop clade --clade_grabbing_rules_file clade_grabbing_rules.txt  > log.out`

Options:

| Parameter  | Required | Options | Description | Default |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| --contamination_loop  | yes | seq, clade | The mode in which to run the CL | none |
| --nloops  | no | any positive integer | Number of iterations | 5 |
| --sister_rules  | only in sisters mode | Any valid path | Path to a text file containing 'sisters rules' | none |
| --subsister_rules  | only in subsisters mode | Any valid path | Path to a text file containing 'subsisters rules' | none |
| --clade_grabbing_rules  | only in clade mode | Any valid path | Path to a text file containing 'clade-grabbing rules' | none |
| --clade_grabbing_exceptions  | no | Any valid path | List of taxa to _not_ remove for any reason | none |
| --cl_tree_method | no | 'iqtree', 'raxml', 'fasttree', 'iqtree_fast' | Tree-building method to use in each contamination loop iteration. | fasttree |
| --cl_alignment_method | no | 'mafft_only', 'guidance' | Alignment method to use in each contamination loop iteration. | mafft_only|
| --cl_exclude_taxa | no | Any valid path | Path to a file containing taxon names present in input MSA/tree files but which should be removed in the first iteration of the contamination loop. | none |


## Concatenation:

EukPhylo includes an option to choose orthologs and produce a concatenated alignement.

### Set up
* A folder called `Output` containing all outputs from the main pipeline (with Guidance, Trees, Pre-Guidance, NotGapTrimmed folders)
* the Scripts folder
* a list of taxa to concatenate

### Running:

Basic running of the concatenate mode

`python eukphylo.py --start trees --concatenate --concat_target_taxa taxa_file.txt --data Output`