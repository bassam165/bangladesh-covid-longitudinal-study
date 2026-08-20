# COVID-19 Mortality in Bangladesh: Retrospective Longitudinal Analysis (2021-2026)

This repository contains the Python Jupyter Notebook (`.ipynb`) and reproducible code used to analyze the retrospective longitudinal dataset of COVID-19 mortality in Bangladesh from January 2021 to February 2026. 

The analysis covers demographic disparities, geographic variation, temporal trends, epidemiological correlations, and time-series forecasting (including ARIMA and Holt-Winters models) of daily surveillance records.

## Dataset
The dataset utilized in this analysis is publicly available. You can access and download the master national mortality series and demographic variables from the Mendeley Data repository:
[COVID-19 Mortality Dataset (Mendeley Data)](https://data.mendeley.com/preview/gpz843jbpv?a=290eab54-82c1-43db-8dbc-72a1717ca795)

Please download the dataset and place the data files in the root directory of this repository before running the notebook.

## Prerequisites
To run this analysis, you will need Python 3 installed along with the following libraries:
*   `pandas`
*   `numpy`
*   `matplotlib`
*   `seaborn`
*   `scikit-learn`
*   `statsmodels`
*   `jupyter`

## Setup and Installation

To get started on your Parrot OS machine, open your terminal and follow these steps:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/your-repo-name.git
   cd your-repo-name
   ```

2. **Create a virtual environment (recommended):**
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Install the required dependencies:**
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn statsmodels jupyter
   ```

## Running the Analysis

You can easily view and execute the code using Visual Studio Code or VSCodium. 

1. Launch your editor from the project directory:
   ```bash
   code . 
   # or `codium .` if you prefer VSCodium
   ```
2. Open the `.ipynb` file from the file explorer sidebar.
3. Ensure that your Python environment (the `venv` created above) is selected as the active Jupyter kernel in the top right corner of the editor.
4. Run the cells sequentially to reproduce the data preprocessing, visualizations, and forecasting models.

## License
This project is open-source and available under the [MIT License](LICENSE). The underlying COVID-19 dataset is public and provided by the Directorate General of Health Services (DGHS), Bangladesh, hosted via Mendeley Data.
