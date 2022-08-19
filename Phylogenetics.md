# Gather Sequences
# Align Sequences
# Trim Alignment(s) and Concatenate Multi-locus Data
# Run Phylogenetic Analyses
## `IQTREE`
## `RAxML`
## `MrBayes`
`MrBayes` is the standard software used for Bayesian phylogenetic analyses (versus the maximum likelihood approach used in `RAxML` and `IQTREE`). In modern phylogenetics, these two methods are complementary. Branch support values from both approaches (bootstrap values and posterior probabilities, respectively) should be presented together in a tree. 

This software is installed as a module on the Great Lakes Slurm HPC Cluster but I have not been able to get it to work. Instead, `MrBayes` can be run on the [CIPRES Science Gateway portal](https://www.phylo.org/). There is apparently a plugin for Geneious Prime to run MrBayes and other software on CIPRES, but I have not investigated this yet. 

To get started, you need to reformat your alignment in NEXUS format, and not just the standard NEXUS format, but a unique MrBayes NEXUS format. This is done by downloading and running [`Mesquite`](https://github.com/MesquiteProject/MesquiteCore/releases)
# Visualize and Edit Tree
# References
IQTREE
CIPRES
MrBayes
