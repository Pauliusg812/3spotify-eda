# Spotify Top 50 Tracks 2020 — Exploratory Data Analysis

This project explores the characteristics of Spotify’s Top 50 most popular tracks of 2020.  
Using Python and Jupyter Notebook, the analysis focuses on discovering patterns in audio features, artist presence, and genre trends to understand what may contribute to a successful track.

The project includes data cleaning, exploratory data analysis (EDA), feature inspection, and visualisation using Python data analysis libraries.

---

## Objectives

- Analyse track-level audio features (energy, danceability, loudness, tempo, etc.)
- Explore popularity patterns among artists and genres
- Investigate correlations between audio features
- Gain insights into what characteristics top-performing songs tend to share
- Practice real-world data cleaning, filtering, and transformation
- Communicate insights clearly through visualisations and structured analysis

---

## Analysis Workflow

### 1. Data Acquisition
The dataset (“Spotify Top 50 Tracks 2020”) is publicly available on Kaggle.  
The analysis uses a local copy of the dataset.

### 2. Data Loading & Initial Inspection
- Loaded into a Pandas DataFrame  
- Inspected dataset shape, data types, and general structure  
- Reviewed sample entries to understand feature meanings

### 3. Data Cleaning
- Checked and handled missing values  
- Removed duplicate entries  
- Identified and treated outliers where relevant  
- Ensured feature formats were appropriate for analysis

### 4. Exploratory Data Analysis (EDA)
Topics explored include:
- Number of observations and available features  
- Artists with multiple hits in the Top 50  
- Distribution of audio characteristics (danceability, loudness, tempo, acousticness, etc.)  
- Genre representation and dominant styles  
- Correlation analysis between audio features  
- Comparisons across major genres (e.g., Pop, Dance/Electronic, Hip-Hop/Rap)

### 5. Visualisation & Reporting
The notebook includes:
- Histograms  
- Bar charts  
- Scatter plots  
- Correlation heatmaps  
- Grouped feature comparisons  

These visualisations support the findings and help interpret trends in the data.

---

## Key Questions Explored

- How many unique artists appear in the Top 50?  
- Which artists have multiple entries?  
- Which tracks are longest/shortest?  
- Which genres dominate the Top 50 list?  
- How do audio features vary across genres?  
- Which features are strongly correlated with each other?  
- Do certain characteristics (e.g., loudness, danceability) trend higher in popular tracks?

More detailed answers are documented within the Jupyter Notebook.

---

## Tools & Technologies

- **Python 3**
- **Pandas** — data manipulation  
- **NumPy** — numerical operations  
- **Matplotlib / Seaborn** — visualisations  
- **Jupyter Notebook** — interactive analysis environment  

---

## How to Use This Project

### 1. Install Dependencies  
```bash
pip install pandas numpy matplotlib seaborn jupyter

### 2. Dataset

Download the dataset from repo - and place it in a local data/ folder or adjust the path in the notebook.

### 3. Launch Jupyter Notebook
jupyter notebook

### 4. Open the Notebook

Open the .ipynb file and run the cells sequentially to reproduce the analysis.

Notebook Structure
1. Introduction — overview and goals
2. Data Loading — reading and previewing the dataset
3. Cleaning — handling duplicates, missing data, and outliers
4. EDA — feature exploration and insight generation
5. Visualisations — plots and interpretation
6. Conclusions — summary of findings
7. Future Work — possible extensions

Assumptions & Methodology Notes

 - Outlier detection and cleaning methods (e.g., IQR or z-score) are explained within the notebook
 - Correlation significance is evaluated qualitatively for exploratory purposes
 - Dataset scope is limited to Top 50 tracks of 2020 and does not generalise beyond this sample

Limitations & Future Work
 - The dataset is small (50 tracks); results should be interpreted cautiously
 - EDA identifies correlations but does not infer causation
 - The definition of "hit" is based solely on inclusion in this chart

#### Possible extensions:
 - Predictive modelling (e.g., regression for popularity score)
 - Multi-year comparison of trends
 - Genre clustering using unsupervised learning
 - Sentiment or lyrics analysis to complement audio features

### Summary

This project provides a structured, well-documented exploratory analysis of Spotify’s 2020 Top 50 tracks. It demonstrates practical skills in data cleaning, analysis, visualisation, and communicating insights in a clear and reproducible way.
