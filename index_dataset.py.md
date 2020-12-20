## Purpose
The aim of this file is to retrieve the index of a given category on the `.csv` dataset. This was necessary as the dictionary provided did not match the dataset after a certain column. It is coded in Python3 and its algorithm is simple.
## Dependencies
This file does not have any dependencies, even though the dataset must be named `Files/COPEDICATClinicSympt_DATA_2020-12-17_1642.csv`.
## Execution
On a Linux machine this file can be executed through the command-line by doing `python3 index_dataset.py`.
## Output
The output of this file is a print which contains a number being this the index of the dataset.
## Algorithms & Functions
There is one unique algorithm in this file whose functioning is all but complex. The script loads the first line found at the `.csv` dataset, and a list is defined with the values resultant of the line split (after every comma). Finally, it retrieves the index of the category given by the user and prints it.
## Exceptions
The file may not behave properly when the category specified by the user is not found within the lines of the dataset.