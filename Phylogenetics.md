# Gather Sequences
# Align Sequences
# Trim Alignment(s) and Concatenate Multi-locus Data
# Run Phylogenetic Analyses
## `IQTREE`
## `RAxML`
## `MrBayes`

### Introduction

`MrBayes` is the standard software used for Bayesian phylogenetic analysis (versus the maximum likelihood approach used in `IQTREE` and `RAxML`). In modern phylogenetics, these two methods are complementary. Branch support values from both approaches (bootstrap values and posterior probabilities, respectively) should be presented together in a tree. Reviewers may ask for a Bayesian analysis if only maximum likelihood is conducted.  

`MrBayes` is installed as a module on the Great Lakes Slurm HPC Cluster but I have not been able to get it to work. Instead, `MrBayes` can be run on the [CIPRES Science Gateway portal](https://www.phylo.org/). There is apparently a plugin for Geneious Prime to run `MrBayes` and other software on CIPRES, but I have not investigated this yet. 

### Convert Your FASTA Alignment into a MrBayes NEXUS File

To get started, you need to reformat your alignment in NEXUS format, and not just the standard NEXUS format, but a unique `MrBayes` NEXUS format. One way to do this is with [`Mesquite`](https://github.com/MesquiteProject/MesquiteCore/releases). On a Mac, run `Mesquite` by double clicking the `Mesquite.jar` file. The first time you are opening it, you will need to "control click", select "open", and tell the computer yes you trust this file. Click "File > Open File..." and select your alignment. 

![](https://github.com/Michigan-Mycology/Lab-Code-and-Hacks/blob/master/Wiki/phylogenetics_mesquite_open_file.png)

Select your interpreter (FASTA) and save the imported file as a NEXUS file. You should see a Character Matrix window that looks something like this:

![](https://github.com/Michigan-Mycology/Lab-Code-and-Hacks/blob/master/Wiki/phylogenetics_mesquite_character_matrix.png)

Click "File > Export", scroll to the bottom of the list, and select "Export NEXUS for MrBayes". You can just accept the default settings in the next window by clicking "Export" (in CIPRES there will be a prompt asking us if we want to ignore this MrBayes block and we will because we will adjust the settings in CIPRES). 

![](https://github.com/Michigan-Mycology/Lab-Code-and-Hacks/blob/master/Wiki/phylogenetics_mesquite_export_nexus_mrbayes.png)

### Run `MrBayes` in CIPRES

Make a CIPRES profile if you have not yet done so. 


# Visualize and Edit Tree

# References

IQTREE

CIPRES

MrBayes
