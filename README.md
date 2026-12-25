# Used Car Price Prediction Using Machine Learning

## Project Overview
This project predicts the selling price of a used car using Machine Learning regression algorithms. It analyzes vehicle features such as car name, manufacturing year, kilometers driven, fuel type, seller type, transmission, and ownership details to estimate the selling price.

## Objectives
- Analyze and preprocess the used car dataset.
- Handle duplicate records and perform feature engineering.
- Apply and compare multiple Machine Learning regression models.
- Evaluate model performance using regression metrics.
- Predict the estimated selling price of a used car.

## Dataset
**Dataset Name:** Vehicle Dataset from CarDekho

**Source:** [Kaggle – Vehicle Dataset from CarDekho](https://www.kaggle.com/datasets/nehalbirla/vehicle-dataset-from-cardekho)

The original dataset contains 4,340 records and 8 columns.

### Features Used
- `name` – Car model name
- `year` – Manufacturing year
- `km_driven` – Kilometers driven
- `fuel` – Fuel type
- `seller_type` – Type of seller
- `transmission` – Transmission type
- `owner` – Previous ownership category
- `selling_price` – Target variable

A new feature, `car_age`, is created during preprocessing.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook / Google Colab

## Project Workflow
1. Load and explore the dataset.
2. Perform data cleaning and remove duplicate records.
3. Create the `car_age` feature.
4. Separate input features and the target variable.
5. Split the dataset into training and testing sets.
6. Apply preprocessing using imputation and one-hot encoding.
7. Train Linear Regression, Decision Tree Regressor, and Random Forest Regressor models.
8. Evaluate and compare model performance.
9. Generate a sample used car price prediction.

## Machine Learning Models
- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

## Model Evaluation Results

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 212,414.78 | 441,078.35 | 0.40 |
| Decision Tree Regressor | 189,711.98 | 433,202.94 | 0.42 |
| Random Forest Regressor | 173,249.40 | 407,884.32 | 0.48 |

**Best-performing model:** Random Forest Regressor, based on the lowest RMSE among the evaluated models.

## Sample Prediction
For a sample Maruti Swift Dzire VDI with 50,000 km driven, diesel fuel, manual transmission, individual seller, first-owner status, and a car age of 5 years, the model predicted a selling price of approximately **₹544,589.14**.

This is a model-generated estimate, not a guaranteed market price.

## How to Run the Project
1. Clone or download this repository.
2. Install the required Python libraries.
3. Open `BASIXERA_Used_Car_Price_Prediction.ipynb` in Jupyter Notebook or Google Colab.
4. Download the dataset from Kaggle and upload it to your notebook environment.
5. Update the dataset file path if required.
6. Run the notebook cells in order.

Install dependencies using:

```bash
pip install -r requirements.txt
```

## Project Outcome
The project demonstrates how regression algorithms can estimate used car selling prices from vehicle characteristics. Among the three models evaluated, Random Forest Regressor achieved the lowest RMSE and MAE and the highest R² score.

## Author
**Rakshietha S.**  
Second Year – B.E. Computer Science and Engineering (AI & ML)

## Internship
BASIXERA TECH INNOVATION PVT LTD

## Disclaimer
Predictions are estimates based on the dataset and trained model. Actual used car prices may vary depending on vehicle condition, location, market demand, and other factors.
