# Diaspora Product Recommendation System

This project builds a **hybrid recommender system** for Indian diaspora to suggest festive and traditional products.  
It uses simulated data for products, users, and interactions.  

## Features
- Simulated dataset of products, users, and interactions
- Exploratory Data Analysis (EDA) with seasonal/festival trends
- **Content-based filtering** using TF-IDF + cosine similarity
- **Collaborative filtering** using SVD (Surprise library)
- **Hybrid recommender** combining both approaches
- Evaluation with RMSE and Precision@10

## Files
- `diaspora_recommender.ipynb` → main Jupyter notebook with full code & outputs  
- `requirements.txt` → dependencies to install  
- `README.md` → project documentation (this file)  

## How to Run
1. Clone this repo  
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
