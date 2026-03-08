# 🐧 Palmer Penguins Dataset – Exploratory Data Analysis (EDA)

This project performs **Exploratory Data Analysis (EDA)** on the **Palmer Penguins dataset**, a widely used dataset in data science that serves as a modern alternative to the Iris dataset. The dataset contains biological measurements collected from penguins observed in the **Palmer Archipelago, Antarctica**.

The goal of this project is to explore the dataset, understand its structure, identify patterns, and visualize relationships between penguin species and their physical characteristics.

Kaggle Notebook:  
https://www.kaggle.com/code/lukepapadev/palmer-penguins-dataset-eda

---

## 📊 Dataset Overview

The dataset contains observations from three penguin species:

- **Adelie**
- **Chinstrap**
- **Gentoo**

Each observation includes biological measurements and metadata about the penguins.

| Feature | Description |
|--------|-------------|
| species | Penguin species |
| island | Island where the penguin was observed |
| bill_length_mm | Bill length in millimeters |
| bill_depth_mm | Bill depth in millimeters |
| flipper_length_mm | Flipper length in millimeters |
| body_mass_g | Body mass in grams |
| sex | Penguin sex |

This dataset is commonly used for **data visualization, exploratory analysis, and machine learning practice** due to its clean structure and intuitive features.

---

## 🎯 Project Objectives

The main objectives of this analysis are to:

- Understand the structure and composition of the dataset
- Identify missing values and potential data quality issues
- Generate descriptive statistics
- Explore relationships between numerical features
- Compare characteristics across penguin species
- Create visualizations that highlight important patterns

---

## 🛠 Tools and Libraries

The analysis was performed using the following Python libraries:

- **Pandas** – Data manipulation and analysis  
- **NumPy** – Numerical operations  
- **Matplotlib** – Data visualization  
- **Seaborn** – Statistical data visualization

---

## 🔎 Exploratory Data Analysis Workflow

The notebook follows a standard **data science EDA workflow**.

### 1. Data Loading
- Import dataset
- Preview rows using `head()` and `tail()`
- Understand dataset structure

### 2. Data Inspection
- Dataset summary using `info()`
- Statistical overview using `describe()`
- Identify unique values and categories

### 3. Data Cleaning
- Detect missing values
- Handle null values
- Validate column data types

### 4. Data Visualization
Multiple visualizations were created to understand relationships within the dataset:

- Species distribution plots
- Feature correlation analysis
- Body mass vs flipper length comparisons
- Bill length vs bill depth visualizations
- Species comparison charts

---

## 📈 Key Insights

Some observations from the exploratory analysis include:

- **Gentoo penguins** generally have the largest body mass and longest flippers.
- **Adelie penguins** tend to have shorter flippers and lower body mass.
- A strong relationship exists between **flipper length and body mass**.
- Bill length and bill depth help distinguish between penguin species.

---

## 📂 Project Structure

```
palmer-penguins-eda
│
├── palmer_penguins_eda.ipynb
└── README.md
```

---

## 🚀 How to Run the Project

1. Clone the repository

```
git clone https://github.com/yourusername/palmer-penguins-eda.git
```

2. Install required libraries

```
pip install pandas numpy matplotlib seaborn
```

3. Run the notebook

```
jupyter notebook
```

---

## 📚 Possible Future Improvements

Potential extensions to this project include:

- Building a **machine learning model to classify penguin species**
- Applying **principal component analysis (PCA)**
- Creating an **interactive dashboard**
- Performing **feature engineering and model evaluation**

---

## 👨‍💻 Author

**Luke Papaevangeliou**

Kaggle:  
https://www.kaggle.com/lukepapadev