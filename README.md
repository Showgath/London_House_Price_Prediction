# London House Price Prediction

This project predicts residential property prices in London using machine learning and a PyQt6 graphical user interface (GUI).  
It combines multiple public datasets (house prices, population, earnings, crime, schools, and stations) into a single cleaned dataset and trains regression models to estimate prices for new properties.

---

## Project overview

- **Goal:** Provide a realistic house price estimate for London properties, using both location and borough‑level characteristics.
- **Core idea:** Engineer geospatial and socio‑economic features (e.g. distance to Central London, nearest school/station, population density, earnings) and train regression models to predict sale price.
- **Deliverables:**
  - Jupyter notebook for data processing, feature engineering, and model training.
  - Jupyter notebook containing a PyQt6 desktop GUI for interactive predictions.
  - Final merged dataset (`Updated_House.csv`) used for modelling.
  - PDF report describing the full methodology and evaluation.

---

## Key features

- **Data engineering**
  - Merges several CSV files (earnings, population, postcodes, schools, stations, etc.) into a single dataset.
  - Computes geospatial distances (e.g. distance from each property to Central London) using latitude/longitude.
  - Finds nearest school and train station for each property (e.g. using KDTree‑style nearest‑neighbour search).
  - Encodes categorical variables (property type, tenure, etc.) and scales numerical features.

- **Modelling**
  - Trains and evaluates several regression models (e.g. Linear Regression, Random Forest, XGBoost, LightGBM, MLP).
  - Uses log‑transformed prices during training and converts predictions back to GBP.
  - Compares models using metrics such as R² and RMSE, then selects a best model.

- **GUI application**
  - PyQt6 GUI where a user can:
    - Enter a postcode.
    - Automatically calculate distances to Central London, the nearest school, and the nearest station.
    - Provide property details (year, tenure, property type, etc.).
    - Receive a predicted price displayed in GBP.
  - Logs predictions and inputs to CSV for further analysis.

---

## Project structure

Key files in this repository:

- `Project.ipynb`  
  Main notebook for:
  - Loading and merging raw CSVs.
  - Creating the final dataset `Updated_House.csv`.
  - Feature engineering and model training/evaluation.

- `house_price_gui_final.ipynb`  
  Notebook that loads a trained model and launches the PyQt6 GUI for interactive predictions.

- `Updated_House.csv`  
  Final cleaned dataset used for model training and inference.  
  This is the **only dataset strictly required** to run the trained model.

- `London_Earning.csv`, `London_Population.csv`, `London_Postcode.csv`, `london-schools-trains.csv`  
  Raw/source CSVs downloaded from public data portals (e.g. ONS, GLA, UK government).  
  These were merged and transformed to create `Updated_House.csv`.  
  They are included for transparency and to showcase the data engineering steps.

- `21022451_SM_Final_Report.pdf`  
  Final academic report describing:
  - Background and motivation.
  - Data sources and feature engineering.
  - Model selection and evaluation.
  - GUI design and conclusions.

---

## How to run the project

### 1. Set up environment

```bash
git clone https://github.com/Showgath/London_House_Price_Prediction.git
cd London_House_Price_Prediction
```

Create and activate a Python environment (example using conda):

```bash
conda create -n house-price python=3.10
conda activate house-price
```

Install the main dependencies (adjust as needed):

```bash
pip install pandas numpy scikit-learn scipy pyqt6 matplotlib seaborn joblib
```

### 2. Explore data and train a model

1. Start Jupyter:

   ```bash
   jupyter notebook
   ```

2. Open `Project.ipynb` and run the cells to:
   - See how raw CSVs are merged and cleaned.
   - Inspect `Updated_House.csv`.
   - Train regression models and evaluate their performance.
   - Save a trained model with `joblib.dump(...)` (see the last cells of the notebook or add your own):

   ```python
   import joblib
   joblib.dump(best_model, "best_model.pkl")
   ```

   Make sure `best_model.pkl` is saved in the same folder as the GUI notebook.

> **Note:** The trained model file (`best_model.pkl`) is kept **locally** and is not committed to GitHub due to its large size.  
> To use the GUI, you either need to train and save this file yourself (as shown above) or place a compatible model file in the project directory.

### 3. Run the GUI

1. With `best_model.pkl` and the relevant CSVs (especially `Updated_House.csv` and `london-schools-trains.csv`) in the project folder, open `house_price_gui_final.ipynb`.

2. Run all cells. A PyQt6 window will appear where you can:
   - Enter a postcode.
   - Click the button to calculate distances.
   - Fill in property details (year, tenure, property type, etc.).
   - Click “Predict Price” to see the estimated house price.

---

## Data sources

The project uses publicly available datasets for London, including:

- Land Registry Price Paid data (London transactions).
- Borough‑level earnings and population data.
- Crime statistics.
- School and transport station locations.

These are merged and processed into `Updated_House.csv`, which is used for model training and inference.

(Exact URLs and citations are documented in `21022451_SM_Final_Report.pdf`.)

---

## Author

**Showgath Miah**  
MSc Banking and Digital Finance

Feel free to open an issue or contact me if you have questions about the code or methodology.
