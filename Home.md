Welcome to the checker wiki!

This pages is served as an introduction of the Rosetta mutation generation data preparation.


For a given dimer antibody structure or a pdb id (without the pdb structure files), we can use the  scripts from rosetta to refine/fetch the pdb file first (such as: ligand, water molecules cleaning). For more tools in Rosetta check [Meiler](http://meilerlab.org/index.php/rosetta-tutorials) lab.

```python
python2.7 ~/rosetta/tools/protein_tools/scripts/clean_pdb.py 3GBM AB #Download the protein structure 3GBM both chain A and B 
```

After running the command, 3GBM_A.pdb, 3GBM_A.fasta, 3GBM_B.pdb, 3GBM_B.fasta and 3GBM_AB.pdb should under current folder. Now take the 3GBM_AB.pdb file as our input for mutation generation. 

First go to enzyhtp webpage




