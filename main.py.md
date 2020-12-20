## Purpose
This file aims to find a relation between given symptoms of a patient and the disease SARS-CoV-2. In order to achieve so, a study of the `.csv` dataset has been performed. Finally, the file exports a `.txt` containing a list of probabilities of having COVID-19 through the combination of two or more symptoms. The file is also capable to perform the study differencing among gender, and it has been prepared to work with different datasets and conditions by making hardly any changes.
## Dependencies
As this file's main purpose is that of analysing and plotting the provided data, some external libraries need to be called, these are:
* `numpy`
* `matplotlib`

Additionally, the dataset has to be placed under the directory `Files/` with the name `COPEDICATClinicSympt_DATA_2020-12-17_1642.csv`, or at least change the path on the file itself.
## Execution
In order to execute this file on a Linux machine command-line, the following command has to be written: 
* `python3 main.py`
## Output
Eventually this file exports a `.txt` file under the directory `Output` in which the calculated probabilities are printed. For a greater detail on the probabilities, take a glance at the following section.
## Algorithms & Functions
* ### check_for_symptoms(patients, symptoms, plot, sex, status)
This function aims to look the amount of patients that present a symptom. It makes use of five different variables, being `patients` for an array containing the `.csv` lines of every patient to consider, `symptoms` stands for the list of symptoms separated through a comma, `plot` is a boolean which says whether to make a plot with the data or not, `sex` a boolean that tells the function to consider the patients based on their gender or not and `status` a variable to indicate a differential trait of the group of patients considering.

When this function is called, the values for every symptom would be returned shaped in a two-dimensional array, alongside with a representative pie chart.
* ### compare (ppd, npd, plot, min_difference, sex)
* ### check_for_multiple_symptoms (patients_positive, patients_negative, symptoms_raw, plot, gender)
* ### generate_possible_combinations (conditions)
* ### Probability calculation
* ### Patient classification
* ### Exportation to .txt

