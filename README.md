# SmartPhone Recommendation System

This repository contains a machine learning-based recommendation system for smartphones. The system uses collaborative filtering and content-based filtering approaches to provide personalized smartphone recommendations.

## Project Structure

- `RS.ipynb` - Main Jupyter notebook containing the recommendation system implementation
- `Cleaned_Hybrid_Dataset.csv` - Cleaned dataset for hybrid recommendation approach
- `Flipkart_Mobiles_Cleaned.csv` - Cleaned Flipkart mobile phone dataset
- `Images_Cleaned.csv` - Cleaned image dataset
- `CBF_Similarity_Matrix.npy` - Content-based filtering similarity matrix
- `CBF_Similarity_Matrix_Weighted.npy` - Weighted content-based filtering similarity matrix

## Features

- **Collaborative Filtering**: User-based and item-based recommendation approaches
- **Content-Based Filtering**: Recommendations based on product features and characteristics
- **Hybrid Approach**: Combination of multiple recommendation techniques
- **Data Preprocessing**: Comprehensive data cleaning and feature engineering

## Setup Instructions

1. Clone this repository
2. Install required dependencies (see requirements.txt)
3. Download the dataset files (not included in this repository due to size)
4. Run the Jupyter notebook `RS.ipynb`

## Dataset

The dataset files are not included in this repository due to their large size. Please obtain the following files separately:
- `Cleaned_Hybrid_Dataset.csv`
- `Flipkart_Mobiles_Cleaned.csv`
- `Images_Cleaned.csv`
- `CBF_Similarity_Matrix.npy`
- `CBF_Similarity_Matrix_Weighted.npy`

## Usage

Open the `RS.ipynb` notebook and follow the step-by-step implementation of the recommendation system.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook

## License

This project is licensed under the MIT License.
