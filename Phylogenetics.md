# Gather Sequences
# Align Sequences
# Trim Alignment(s) and Concatenate Multi-locus Data
# Run Phylogenetic Analyses
## `IQTREE`
## `RAxML`
## `MrBayes`
`MrBayes` is the standard software used for Bayesian phylogenetic analysis (versus the maximum likelihood approach used in `IQTREE` and `RAxML`). In modern phylogenetics, these two methods are complementary. Branch support values from both approaches (bootstrap values and posterior probabilities, respectively) should be presented together in a tree. Reviewers may ask for a Bayesian analysis if only maximum likelihood is conducted.  

`MrBayes` is installed as a module on the Great Lakes Slurm HPC Cluster but I have not been able to get it to work. Instead, `MrBayes` can be run on the [CIPRES Science Gateway portal](https://www.phylo.org/). There is apparently a plugin for Geneious Prime to run `MrBayes` and other software on CIPRES, but I have not investigated this yet. 

To get started, you need to reformat your alignment in NEXUS format, and not just the standard NEXUS format, but a unique `MrBayes` NEXUS format. This is done with [`Mesquite`](https://github.com/MesquiteProject/MesquiteCore/releases). On a Mac, run `Mesquite` by double clicking the `Mesquite.jar` file. The first time you are opening it, you will need to "control click", select "open", and tell the computer yes you trust this file. 


# Visualize and Edit Tree
# References
IQTREE
CIPRES
MrBayes
