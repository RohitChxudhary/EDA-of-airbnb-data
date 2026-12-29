# 🏙️ NYC Airbnb Listings 2024 — Exploratory Data Analysis & Data Visualization

An end-to-end **Exploratory Data Analysis (EDA)** and **Data Visualization** project built with Python to uncover pricing patterns, availability trends, and neighbourhood-level insights from the **New York City Airbnb Listings (2024)** dataset.

---

## 📌 Project Overview

This project follows a structured data analysis workflow:
1. **Importing Dependencies** — Setting up Python data analysis and visualization libraries.
2. **Loading the Dataset** — Reading `new_york_listings_2024.csv` while handling encoding errors.
3. **Initial Exploration** — Inspecting dataset shape, column data types, sample records, and summary statistics.
4. **Data Cleaning** — Handling missing values, removing duplicate records, and casting identifier columns to appropriate data types.
5. **Data Analysis & Visualization** — Performing univariate analysis, feature engineering, and bivariate visual analysis.

---

## 🛠️ Tech Stack & Libraries

- **Language:** Python
- **Data Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Environment:** Jupyter Notebook

---

## 📊 Dataset Summary

- **File:** `new_york_listings_2024.csv`
- **Raw Dimensions:** `20,770` rows × `22` columns
- **Key Columns:** `id`, `name`, `host_id`, `host_name`, `neighbourhood_group`, `neighbourhood`, `latitude`, `longitude`, `room_type`, `price`, `minimum_nights`, `number_of_reviews`, `last_review`, `reviews_per_month`, `calculated_host_listings_count`, `availability_365`, `number_of_reviews_ltm`, `license`, `rating`, `bedrooms`, `beds`, `baths`

---

## 🧹 Data Cleaning & Feature Engineering

- **Missing Values:** Dropped rows containing null values using `data.dropna(inplace=True)`.
- **Duplicates:** Checked and removed duplicate rows with `data.drop_duplicates(inplace=True)` (resulting in `0` duplicates).
- **Type Casting:** Converted `id` and `host_id` from numeric types to `object` so they are treated as categorical identifiers rather than numerical quantities.
- **Outlier Filtering:** Filtered listings to `price < 1500` to remove extreme pricing outliers (raw max price was `$100,000`) for clearer distributions and visual comparisons.
- **Feature Engineering:** Created a new metric, **`price per bed`** (`price / beds`), to compare value across boroughs more fairly.

---

## 🔍 Key Insights

*(Computed on cleaned listings with `price < $1,500`)*

### Average Price by Borough (`neighbourhood_group`)
| Borough | Average Price | Average Price per Bed |
| :--- | :---: | :---: |
| **Manhattan** | $204.15 | $138.71 |
| **Brooklyn** | $155.14 | $99.79 |
| **Queens** | $121.68 | $76.34 |
| **Staten Island** | $118.78 | $67.73 |
| **Bronx** | $107.99 | $74.71 |

### Visualizations Included
- **Boxplot (`price`)** — Identifies price distribution and outliers.
- **Histogram (`price`)** — Shows frequency distribution of listing prices.
- **Histogram (`availability_365`)** — Highlights yearly listing availability patterns.
- **Barplot (`neighbourhood_group` vs. `price` by `room_type`)** — Compares average prices across boroughs segmented by room type.
- **Scatterplot (`number_of_reviews` vs. `price` by `neighbourhood_group`)** — Explores how pricing relates to review volume and locality.

---

## 🚀 How to Run Locally

1. **Clone the repository**
   ```bash
   git clone [https://github.com/RohitChxudhary/](https://github.com/RohitChxudhary/)<your-repo-name>.git
   cd <your-repo-name>
   ```

2. **Install dependencies**
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

3. **Run the notebook**
   Make sure `new_york_listings_2024.csv` is in the same directory as the notebook, then launch Jupyter:
   ```bash
   jupyter notebook
   ```

---

## 👤 Author

**Rohit Chaudhary**  
- GitHub: [@RohitChxudhary](https://github.com/RohitChxudhary)  
- LinkedIn: [rohitchxudhary](https://www.linkedin.com/in/rohitchxudhary/)  
- Portfolio: [rohitchxudhary.github.io/Portfolio](https://rohitchxudhary.github.io/Portfolio/)
