# 🏋️ Market Analysis Python
 
Analysis of Google Trends data for workout-related keywords from 2018 to 2023, using Python and Jupyter Notebook.
 
---
 
## 📁 Project Structure
 
```
workspace/
├── data/
│   ├── workout.csv
│   ├── workout_geo.csv
│   ├── three_keywords.csv
│   └── three_keywords_geo.csv
└── notebook.ipynb
```
 
---
 
## 📊 Dataset
 
Data sourced from **Google Trends** covering the period **March 2018 – 2023**.
 
| File | Description |
|------|-------------|
| `workout.csv` | Monthly global search interest for "workout" |
| `workout_geo.csv` | Country-level search interest for "workout" |
| `three_keywords.csv` | Monthly global search interest for "home workout", "gym workout", "home gym" |
| `three_keywords_geo.csv` | Country-level search interest for the three keywords |
 
---
 
## 🔧 Data Cleaning Steps
 
- Converted `month` column from string to datetime
- Dropped rows with missing values in geo files
- Converted interest values from float to int
- Standardized column names across all files
- Merged geo files on `country` for combined analysis
---
 
## 📈 Charts
 
1. **Global Interest in "Workout" Over Time** — Line chart with COVID-19 peak annotation
2. **Home Workout vs Gym Workout vs Home Gym** — Multi-line comparison chart
3. **Top 15 Countries by Workout Interest** — Horizontal bar chart
4. **Top 15 Countries: 3 Keywords Comparison** — Grouped bar chart
---
 
## 🚀 How to Run
 
1. Clone the repository
```bash
git clone https://github.com/Kerols/Market-Analysis-Python.git
```
 
2. Install dependencies
```bash
pip install pandas numpy matplotlib seaborn
```
 
3. Place the CSV files inside the `data/` folder
4. Open the notebook
```bash
jupyter notebook notebook.ipynb
```
 
5. Run All Cells ✅
---
 
## 🛠️ Libraries Used
 
- `pandas` — Data manipulation
- `numpy` — Numerical operations
- `matplotlib` — Data visualization
- `seaborn` — Chart styling
---
 
## 👤 Author
 
**Kerols**  
