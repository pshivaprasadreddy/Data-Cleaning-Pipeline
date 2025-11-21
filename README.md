# Data-Cleaning-Pipeline

Data cleaning pipeline project using Excel and Python (pandas) for survey data, e-commerce transactions, and HR/CRM datasets standardization.

## 📋 Project Overview

This repository contains a comprehensive data cleaning pipeline designed to handle various types of datasets including:
- Survey data preparation
- E-commerce transaction cleaning
- Standardizing HR/CRM datasets

## 🛠️ Tools & Technologies

- **Microsoft Excel**: Initial data exploration and basic cleaning
- **Python 3.x**: Advanced data cleaning and transformation
- **pandas**: Primary library for data manipulation
- **numpy**: Numerical operations
- **openpyxl/xlrd**: Excel file handling

## 📁 Repository Structure

```
Data-Cleaning-Pipeline/
│
├── data/
│   ├── raw/                 # Original, unprocessed datasets
│   ├── processed/           # Cleaned datasets
│   └── sample/              # Sample datasets for testing
│
├── scripts/
│   ├── cleaning_pipeline.py # Main cleaning script
│   ├── survey_cleaner.py    # Survey-specific cleaning
│   ├── ecommerce_cleaner.py # E-commerce data cleaning
│   └── hr_crm_cleaner.py    # HR/CRM standardization
│
├── notebooks/
│   └── data_exploration.ipynb
│
├── screenshots/             # Process screenshots
│
├── requirements.txt         # Python dependencies
└── README.md
```

## 🔧 Data Cleaning Tasks

### 1. Survey Data Preparation
- Remove duplicate responses
- Handle missing values
- Standardize response formats
- Encode categorical variables
- Validate data types

### 2. E-commerce Transaction Cleaning
- Remove invalid transactions
- Handle null values in price/quantity
- Standardize product names
- Clean customer information
- Date format standardization

### 3. HR/CRM Dataset Standardization
- Standardize name formats
- Clean email addresses
- Handle missing contact information
- Normalize date formats
- Remove duplicate records

## 🚀 Getting Started

### Prerequisites

```bash
python >= 3.7
pandas >= 1.3.0
numpy >= 1.21.0
```

### Installation

1. Clone the repository:
```bash
git clone https://github.com/pshivaprasadreddy/Data-Cleaning-Pipeline.git
cd Data-Cleaning-Pipeline
```

2. Install required packages:
```bash
pip install -r requirements.txt
```

### Usage

```python
import pandas as pd
from scripts.cleaning_pipeline import DataCleaner

# Initialize cleaner
cleaner = DataCleaner()

# Load and clean data
df = pd.read_csv('data/raw/your_data.csv')
clean_df = cleaner.clean(df)

# Save cleaned data
clean_df.to_csv('data/processed/clean_data.csv', index=False)
```

## 📊 Key Features

- **Automated Detection**: Automatically detects data quality issues
- **Flexible Pipeline**: Easily customizable for different dataset types
- **Error Logging**: Comprehensive logging of cleaning operations
- **Data Validation**: Built-in validation checks
- **Report Generation**: Generates cleaning summary reports

## 📈 Example Transformations

- Missing value imputation (mean, median, mode, forward fill)
- Outlier detection and handling
- Text standardization (lowercase, strip whitespace)
- Date parsing and standardization
- Duplicate removal
- Data type conversions

## 📸 Screenshots

(Add screenshots showing before/after data cleaning, pipeline execution, etc.)

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📝 License

This project is open source and available for educational purposes.

## 📧 Contact

For questions or feedback, please open an issue in this repository.

## 🙏 Acknowledgments

- pandas documentation
- Python data science community
- Various online resources for data cleaning best practices
