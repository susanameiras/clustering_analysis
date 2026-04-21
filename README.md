# Clustering Analysis of Absenteeism at Work

This repository contains an exploratory analysis of the **Absenteeism at Work** dataset, with a focus on:

- exploratory data analysis (EDA)
- dimensionality reduction
- clustering of mixed-type data
- comparison of clustering strategies on original and transformed data

The main analysis is developed in R inside a Jupyter notebook.

## Project Structure

- `Absenteeism_at_Work_Analysis.ipynb`: main notebook with the full analysis
- `data/Absenteeism_at_work.csv`: dataset used in the project

## Dataset

The project uses the **Absenteeism at Work** dataset, which includes employee-level records with:

- demographic information
- work-related characteristics
- lifestyle variables
- reasons for absence
- absenteeism time in hours

The data include a mix of **quantitative** and **categorical** variables, which makes them a good fit for mixed-data techniques such as **FAMD**, **Gower distance**, and **PAM**.

## Methods Used

The notebook combines several complementary techniques:

- **EDA** to understand distributions, outliers, and variable relationships
- **PCA** for continuous-variable dimensionality reduction
- **FAMD** for mixed-data dimensionality reduction
- **k-means** clustering on continuous transformed data
- **PAM (k-medoids)** clustering on mixed data
- **Hierarchical clustering** using AGNES and Ward linkage
- **t-SNE** for 2D visualisation of cluster structure
- **Variable clustering** to study relationships between variables

## Main Questions

The analysis explores questions such as:

- Which variables explain the most variation in absenteeism-related data?
- Do mixed-data methods produce better clusters than clustering on reduced components?
- How do clustering results differ between the full dataset and dimension-reduced representations?
- Which variables tend to group together in the variable-level clustering?

## Running the Analysis

To run the notebook, you will need an R environment with the packages used in the analysis. The notebook imports packages including:

- `tidyverse`
- `readr`
- `ggplot2`
- `cluster`
- `factoextra`
- `NbClust`
- `PCAmixdata`
- `ClustOfVar`
- `Rtsne`
- `corrplot`

Open the notebook and run the cells in order.

## Highlights

Some of the main themes in the notebook are:

- comparison between **Gower + PAM** and **FAMD PCs + k-means**
- interpretation of principal components from mixed data
- evaluation of different numbers of clusters
- analysis of cluster balance versus cluster separation
- identification of strong links between selected categorical variables

## Notes

- The repository currently stores the analysis as a notebook rather than as a packaged R project.
- Some conclusions depend on visual inspection of clustering outputs and dimensionality reduction plots.

## Author

Created and maintained by **Susana Meiras**.
