
# [Troubleshooting](https://github.com/Katzlab/PhyloToL-6/wiki/TroubleShooting-&-FAQs#Troubleshooting)
## Overview 
PhyloToL is not a commercial package, and so it is on each researcher to investigate errors.  Here are a few starting points.
* Be sure to have a ‘positive control’ for all files
* Check ALL error/log files
** Use commands like head <log-file> or tail <log-file> to quickly look at the PTL log files generated each time you submit a slurm job using sbatch
** Errors might originate at the beginning (head) that affect results downstream
** Usually the errors seen at the end of the run (tail) do no reflect where issues started; consult the Intermediate sub-folder in Output and/or other Katz lab members to track down the start of the issue
* Common errors: Incorrect file paths, incorrect file names, dependencies version in slurm/shell scripts







## Common errors in setting up PhyloToL include:
* failure to name files or paths correctly (capitalization and spacing matter)
* failure to control names of sequences (search for 10 digit code throughout wiki)

# [FAQs](https://github.com/Katzlab/PhyloToL-6/wiki/TroubleShooting-&-FAQs#FAQs)
## Where can I find the figures and databases referred to here
* Most items are found in our [figshare folder](https://figshare.com/account/home#/projects/196552)

## How do I set up my names and fasta files?
* Required elements are:
> * unique 10 digit code for each taxon (e.g. Op_me_Hsap for humans, Ba_pg_Ecol for _E. coli_)
> * some unique identifier
> * for Part 2, each sequence name should end with a 10 digit code for each gene family (e.g. OG6_123456)
> * example: >Op_me_Hsap_HP067328_OG6_124578

