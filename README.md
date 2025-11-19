# Earthquake Building Damage Prediction (PRCP‑1015)

This project predicts the **damage grade** of buildings affected by an earthquake using structural and ownership information.  
The work is based on the PRCP‑1015 “EquakeDamagePred” problem (DrivenData / Kaggle classroom competition), where the goal is to classify buildings into three damage levels:
- 1 – Low damage  
- 2 – Medium damage  
- 3 – Almost complete destruction  

---

## Project Overview

We use the official PRCP‑1015 dataset that describes:
- Building location (geo levels 1–3)  
- Structural characteristics (floors, age, area, height, foundation type, roof type, floor types, position, plan configuration)  
- Superstructure materials (adobe, stone, brick, RC, timber, bamboo, etc.)  
- Legal ownership  
- Secondary uses (agriculture, hotel, rental, school, industry, etc.)  

The target variable is `damage_grade`.

All analysis, preprocessing, visualization and modeling are implemented in a single notebook:  
**`Quake_pred.ipynb`**

---

## Dataset

The dataset consists of:
- `train_values.csv` – Building features  
- `train_labels.csv` – Target variable `damage_grade`  

Each row represents one building. The original competition data and full feature descriptions are provided in the PRCP‑1015 problem statement.

Key properties (after merge):
- 260,601 rows  
- 40 columns (1 ID, 38 features, 1 target)  
- No missing values after cleaning  
- Target distribution is imbalanced but dominated by damage grade 2 and 3.

---

## Approach

### 1. Data Loading and Merging
- Load `train_values.csv` and `train_labels.csv` using pandas.  
- Merge on `building_id` to create a single DataFrame.  

### 2. Exploratory Data Analysis (EDA)
- Check data types, shapes and summary statistics.  
- Inspect target distribution (`damage_grade` counts).  
- Check for missing values and outliers.  
- Plot:
  - Target distribution  
  - Boxplots: numerical features vs `damage_grade`  
  - Correlations and basic distributions  

### 3. Data Cleaning & Preprocessing
- Confirm missing values; if any exist:
  - Fill **numeric** columns with median.  
  - Fill **categorical** columns with mode.  
- Encode **categorical** features using `LabelEncoder`.  
- Drop `building_id` and keep only feature columns + `damage_grade`.  
- Split data into train and test sets using `train_test_split` with stratification on `damage_grade`.  

### 4. Modeling

Models experimented (you can adjust this list based on your notebook):

- **Random Forest Classifier**  
- (Optionally) Decision Tree, Gradient Boosting, etc.

Main model used in the final stage:
- `RandomForestClassifier(n_estimators=100, random_state=42)`

### 5. Evaluation

For the chosen model(s):

- Metrics:
  - Accuracy  
  - Classification report (precision, recall, f1‑score per class)  
  - Confusion matrix  
- Plots:
  - Actual vs Predicted `damage_grade` scatter plot  
- Feature importance:
  - Based on Random Forest feature importances  
  - Top important features include geo levels, age, area percentage, height percentage, and key structural materials.

---

## Results

- The **Random Forest** model achieved strong performance on the test set (good accuracy and balanced metrics across classes).  
- Feature importance analysis shows that:
  - Location (geo levels), building age, size, and height are critical.  
  - Superstructure material flags and configuration also significantly influence predicted damage grade.

(You can add exact accuracy/F1 numbers here from your notebook.)

---

## Repository Structure

.
├── Quake_pred.ipynb # Main notebook: EDA + preprocessing + modeling
├── PRCP-1015-EquakeDamagePred.docx # Original problem statement / description
├── data/
│ ├── train_values.csv # Training features (not included here by default)
│ └── train_labels.csv # Training labels (damage_grade)
└── README.md

> Note: The dataset files are not committed to this repo by default due to size and licensing. Add a `data/` folder locally with the CSVs before running the notebook.

---

## How to Run

1. Clone the repository:
git clone <your-repo-url>.git
cd <your-repo-name>

2. Create and activate a virtual environment (optional but recommended):
python -m venv .venv
source .venv/bin/activate # Windows: .venv\Scripts\activate

3. Install dependencies:
If you don’t have `requirements.txt`, typical libraries required are:
pip install pandas numpy seaborn matplotlib scikit-learn

4. Ensure data files are in `data/`:
- `data/train_values.csv`
- `data/train_labels.csv`

5. Launch Jupyter and open the notebook:
jupyter notebook Quake_pred.ipynb

6. Run all cells sequentially to reproduce:
- EDA  
- Data preprocessing  
- Model training  
- Evaluation & plots  

---

## Future Improvements

- Hyperparameter tuning for Random Forest and Gradient Boosting.  
- Try additional models (XGBoost, LightGBM, CatBoost).  
- Apply class‑imbalance handling techniques (class weights, resampling).  
- Build a simple API or web interface to score new buildings.  

---

## License

Specify your license here, for example:

This project is licensed under the MIT License – see the [LICENSE](LICENSE) file for details.

