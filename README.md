# 🎬 Netflix Data Analysis & Content Strategy
**Business Case Study using Python (Pandas, Seaborn)**

## 📌 Project Overview
This project analyzes a dataset of over 8,800 Netflix titles to uncover trends in content strategy. The goal is to help executives make data-driven decisions on **what** content to produce and **when** to release it.

## 🛠️ Tech Stack
- **Languages**: Python
- **Libraries**: Pandas, NumPy, Matplotlib, Seaborn
- **Techniques**: Data Cleaning, Feature Engineering (Binning, String Manipulation), Exploratory Data Analysis (EDA), Visualization.

## 📊 Key Analysis Steps
1. **Data Preprocessing**: 
   - Handled missing values in `director`, `cast`, and `country`.
   - "Exploded" nested columns (e.g., multiple countries per movie) to allow for granular geographic analysis.
   - Categorized ratings into broader **Age Target Groups** (e.g., Kids, Teens, Adults).
2. **Trend Analysis**: 
   - Evaluated the content catalogue split (~70% Movies vs. ~30% TV Shows).
   - Analyzed release trends over time (Yearly & Monthly).
3. **Geographic Insights**: 
   - Mapped content production by country to identify key markets (USA, India, UK).

## 💡 Key Findings & Recommendations
- **Release Timing**: 
   - **Movies**: Peak releases occur in **July** (Summer Blockbuster season).
   - **TV Shows**: Peak releases in **December** (Holiday season).
- **Target Audience**: 
   - The majority of content targets **Adults** and **Teens**.
   - **India** shows a specific preference for "Teens/Family" genre content compared to other regions.
- **Top Genres**: "International Movies", "Dramas", and "Comedies" are the dominant genres globally.

## 🚀 How to Run
1. Clone the repository.
2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn
   ```
3. Open `netflix_case_study.ipynb` in Jupyter Notebook or VS Code.
4. Run all cells to see the analysis and visualizations.
