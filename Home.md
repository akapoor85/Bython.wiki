# Welcome to the Bython wiki!
Bython (BioPython) is a python package to do computation on biological macromolecules such as proteins, lipids, small molecules etc. It is an effort to better organize my existing code along with new functionalities into one comprehensive package.

Bython functionality is/will-be divided into four sub-packages:
1. Structure: Perform basic computations on single bio-molecule 3D-structures.
2. Trajectory: Perform computations on molecular dynamics trajectories.
3. Cheminfo: Cheminformatic analysis of small molecules.
4. Deeplearning: Deep learning methods for trajectory analysis (NOT IMPLEMENTED YET).

The functionalities introduced so far have been tested locally. Please leave a comment (kapoor.abhijeet@gmail.com) if you have any suggestions, or report an issue if you find some bugs.

# Why another package
The idea behind Bython is not to reinvent the wheel but rather is to build a general extensible framework to perform sophisticated analysis on bio-molecules borrowing basic functionalities from other open source software (such as RDKit, MDTraj etc.).

# Prerequsites
1. Python2
2. RDKit (http://www.rdkit.org/): Cheminfo borrows core functionalities from RDKit.
3. MDTraj (http://mdtraj.org/latest/): Trajectory borrows core functionalities from MDTraj.

# LICENSE
Bython is licensed under MIT license.

# Tutorial
A preliminary tutorial is provided here: https://github.com/akapoor85/Bython/tree/master/docs/Tutorial
