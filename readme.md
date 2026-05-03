# Tips for Data Analysts report
This repository contains the code and data for the "Tips for Data Analysts" report, which provides insights and best practices for data analysts. The report covers various topics such as data cleaning, visualization, and analysis techniques. these tips will help communicate findings clearl and effectively. 
## Installation by create a python virtual environment 
To set up a python environment for working with data analysis, follow thse steps:
```bash
# Create a new virtual environment
python -m venv .venv
# Activate the virtual environment in window using git bash
source .venv/Scripts/activate 
# Create a requirements.txt file and add libraries inside 
# Install the required packages
pip install -r requirements.txt

```
or install the packages individually using pip:
```bash
pip install pandas
pip install numpy
pip install matplotlib  
pip install seaborn
pip install plotly
pip install ipykernel openpyxl
```
## 2. Create a Jupyter Notebook
 ```bash

# Create a ipynb file 
jupyter notebook 01_data_analysis.ipynb
```
### 2.1. use of github copilot for data analystics report
here is the prompt no. 1:
1. `I have df in this notebook, which is tips data. act as a data analyst, and write the code using python libaries pandas , numpy , seaborn matplotlib and plot to do the basic data analytics task such as : 
1. Data composition report 
2. Data distribution report 
3. Data comparison report 
4. Data relationship report 

>if you need to do the statistics please install stats models and scipy libraries using code cells in jupyter notebook. 
>if you want to create a plot and whenever you do that, please interpret the result as i would like to submit that in a report form.
>lets see what you have got, i am really looking forward to your code without bugs and best possibles plots.`