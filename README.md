# CORD-19 Data Explorer

## Overview
This project analyzes the CORD-19 dataset (`metadata.csv`) and builds a simple Streamlit app to visualize COVID-19 research papers.

## Features
- Publications by year
- Top journals
- Word cloud of paper titles
- Interactive year filter
- Data sample preview

## Dataset
This project uses the CORD-19 dataset from Kaggle:  
[CORD-19 Research Challenge](https://www.kaggle.com/datasets/allen-institute-for-ai/CORD-19-research-challenge/data?select=metadata.csv)

⚠️ The dataset is too large to upload here.  
Please download **metadata.csv** separately from Kaggle and place it in the project folder.

## Tools Used
- Python 3.7+
- Pandas
- Matplotlib / Seaborn
- Streamlit
- Wordcloud

## How to Run
Clone the repo and install requirements:

```bash
git clone https://github.com/<your-username>/Frameworks_Assignment.git
cd Frameworks_Assignment
python3 -m venv venv
source venv/bin/activate
pip install pandas matplotlib seaborn streamlit wordcloud notebook
