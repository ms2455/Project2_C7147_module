# Project2_C7147_module
Programming for Life Sciences Project 2 Assessment: Analysis of CCNB1 Expression and TP53 Status in PAAD

TCGA CCNB1 Analysis in Pancreatic Adenocarcinoma (PAAD)
This project analyses TCGA data to investigate CCNB1 expression in pancreatic adenocarcinoma and determines whether expression differs between tumour and normal tissue, and between TP53-mutant and TP53 wild-type tumours.

How to Run the Program
Open the notebook in Google Colab, enter your Sussex username in the designated cell, and run all cells from top to bottom. The notebook automatically downloads the required data files, performs the analyses, runs validation checks, and generates the final outputs.

Inputs and Outputs
The program expects TCGA phenotype and expression CSV files downloaded automatically by the notebook. Input data include sample identifiers, cancer type, follow-up information, TP53 status, and log2-transformed gene expression values. The program produces a cleaned patient table, cohort summary statistics, expression landscape table, statistical comparison results, a scatter plot of gene expression, and an overall interpretation of the findings.

Code Design
I separated the analysis into several functions so that each task had a single responsibility. For example, load_and_clean() performs data cleaning, while describe_cohort() calculates summary statistics. This made the code easier to test and debug.
I used pandas DataFrames throughout the project because the data were already tabular. 
I created one reusable compare_groups() function for both tumour-versus-normal and TP53-mutant-versus-wild-type comparisons.

Testing
Three tests were used throughout the project. First, I checked that duplicate sample IDs were removed and that cleaned data contained the correct columns. Second, I verified that tumour and normal sample counts matched expected values from the notebook checks. Third, I confirmed that statistical comparisons produced valid group sizes, median values, p-values, and significance classifications using the provided worked examples.
