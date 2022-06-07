Welcome to the checker wiki!

This pages is served as an introduction of the Rosetta mutation generation data preparation.


For a given dimer antibody structure or a pdb id (without the pdb structure files), we can use the  scripts from rosetta to refine/fetch the pdb file first (such as: ligand, water molecules cleaning). For more tools in Rosetta check [Meiler](http://meilerlab.org/index.php/rosetta-tutorials) lab.

```python
python2.7 ~/rosetta/tools/protein_tools/scripts/clean_pdb.py 3GBM AB #Download the protein structure 3GBM both chain A and B 
```

After running the command, 3GBM_A.pdb, 3GBM_A.fasta, 3GBM_B.pdb, 3GBM_B.fasta and 3GBM_AB.pdb should under current folder. Now take the 3GBM_AB.pdb file as our input for mutation generation. 

First go to enzyhtp [webpage](https://github.com/ChemBioHTP/EnzyHTP) and following the READme file to set the condo environment for enzyHTP running. 

```bash
git clone https://github.com/ChemBioHTP/EnzyHTP.git

#install the bumpy package
conda install numpy

#install the open babel package
conda install openbabel -c conda-forge

#install the pdb2pqr package
git clone https://github.com/Electrostatics/pdb2pqr.git
cd pdb2pqr
pip install .

#Then set the enzyHTP to the python executable pathway
export PYTHONPATH=$PYTHONPATH:{your_path}/EnzyHTP/
```

When the EnzyHTP pathway is set. You can plug in the mut_generator.py under with your pdb structure files. And set the pdb structure links in the mut_generator.py. And then change the protein mutation site in the pdb structure files. The mutation map example is under the ./test_mutate.csv the first column should be the protein sequence name and the second columns should be the protein mutation sites such as [X123Y] the original X amino acid at site 123 changing into Y amino acid. 

```python
python3.9 mut_generator.py #the mutated protein structures are under the current folder. 

python pdb_check.py mutated_pdb_id.pdb original.pdb mutation_map.csv
```

After you got the initial mutated structures try to use the build in pdb renumber to prevent the pdb file numbering problem in the rosetta
```python
python2.7 ~/rosetta/tools/protein_tools/scripts/pdb_renumber.py  3GBM_AB.pdb #the number will reset from the first residue as N.o 1
```


