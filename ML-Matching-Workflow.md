# Workflow for ML-Matching

**Note**: Paths in all scripts are relative paths relative to the directory where the scripts are. This means all scripts has to been run in its own directory. This can make scripts ready to run for everyone without any modification.

**Step1: Generate PDB and mol2 files for each residue/compound in CGENFF force field.**  
After cloning the repository, change directory to ML-Matching/scripts/ and run the following command.  
`charmm < makePdbFromCGENFF.inp`  
This command will make a new directory ML-Matching/structures/ where the PDB and mol2 files are.

**Step2: Extract partial charge and atom type for each residue/compound.**  
`bash getChargeTypeMol2.sh`  
This will make file chargeOnly.txt and typeOnly.txt for each residue. The charge and type are in the same order as atoms in mol2 file.

**Step3: Python functions for reading mol2 files and parameter file**  
You can call these functions in python after you import them.