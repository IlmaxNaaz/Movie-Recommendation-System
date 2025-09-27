# Movie Recommendation System

## Overview
This project is a **Movie Recommendation System** built using **Python** and **Streamlit**.  
It allows users to get **Hollywood and Bollywood movie recommendations** based on selected movies, genres, and other features.

---

## Features
- Recommend similar movies based on a selected movie.
- Supports **Hollywood and Bollywood** datasets.
- User-friendly web interface using **Streamlit**.
- Easily extensible for more movies, genres, or custom datasets.

---

## Technologies Used
- **Python**
- **Streamlit** for web interface
- **Pandas** and **NumPy** for data handling
- **Scikit-learn** for similarity computations
- **CSV datasets** for movies and credits

---

## Project Structure
Movie-Recommendation-System/
│
├── app.py # Main Streamlit app
├── Hollywood dataset CSV # Hollywood movies data
├── Bollywood dataset CSV # Bollywood movies data
├── similarity.pkl # Pickle file for similarity matrix (ignored in Git)
├── similarity2.pkl # Pickle file (ignored in Git)
├── requirements.txt # Python dependencies
└── README.md # Project documentation


---

## Installation
1. Clone the repository:
```bash
git clone https://github.com/IlmaxNaaz/Movie-Recommendation-System.git
cd Movie-Recommendation-System

2. Install dependencies:
pip install -r requirements.txt


3. Run the Streamlit app:
streamlit run app.py
