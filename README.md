# AI Career Counselor

An AI-based career counseling system that analyzes a student's academic performance, study habits, attendance, and sports profile to recommend suitable career paths.

## Features

* Interactive web-based career prediction interface
* Random Forest Machine Learning model
* 9 input factors including Mathematics, Physics, Chemistry, Biology, English, attendance, focus duration, sport type, and sport skill
* Predicts and ranks 6 different career paths
* Percentage-based career recommendations
* Interactive sliders for entering student profiles
* Data visualization and feature importance analysis
* Responsive and modern dark-themed user interface

## Career Categories

The system provides recommendations across:

1. Sports Analytics
2. Data Science / Engineering
3. Medicine / Research
4. Professional Athlete / Coach
5. Arts & Humanities
6. Business / Management

## Machine Learning

The project uses a **Random Forest Classifier** implemented with Scikit-learn.

The Jupyter Notebook includes:

* Dataset generation
* Exploratory data analysis
* Data visualization
* Train-test split
* Random Forest model training
* Model evaluation
* Feature importance analysis
* Career prediction
* Result visualization
* Model serialization using Pickle

The dataset contains 500 generated student profiles, with 80% used for training and 20% for testing.

## Technologies Used

### Machine Learning

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn

### Frontend

* HTML5
* CSS3
* JavaScript
* Google Fonts

## Project Structure

```text
AI-Career-Counselor/
│
├── index.html
├── style.css
├── script.js
├── Career_Counselor_Complete.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## How to Run

### Web Application

1. Download or clone the repository.
2. Keep `index.html`, `style.css`, and `script.js` in the same folder.
3. Open `index.html` in a web browser.
4. Adjust the student profile values.
5. Click **Predict My Career Path**.

### Machine Learning Notebook

Install the required Python libraries:

```bash
pip install -r requirements.txt
```

Open the notebook:

```bash
jupyter notebook Career_Counselor_Complete.ipynb
```

Run the cells from top to bottom.

## Disclaimer

This project is an educational Machine Learning project. The career recommendations are predictions based on the generated dataset and should not be considered professional career advice.

## Author

**Noshin Muhammed**

Built as a Machine Learning / Web Development academic project.
