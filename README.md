# Data Engineering with Notebooks
This repository contains the code for the *Data Engineering with Notebooks* Snowflake Quickstart.

### ➡️ For overview, prerequisites, and to learn more, complete this end-to-end tutorial [Data Engineering with Notebooks](https://quickstarts.snowflake.com/guide/data_engineering_with_notebooks/index.html?index=..%2F..index#0) on quickstarts.snowflake.com.

___
Here is an overview of what we'll build in this tutorial:

<img src="images/quickstart_overview.png" width=800px>


## Manual deployment using Snowflake CLI
### Configure and activate Conda environment
```
conda env create -f environment.yml
conda activate snowflake-demo
```
### Deploy notebooks using Snowflake CLI
```
cd notebooks
snow notebook deploy 06_load_excel_files
snow notebook deploy 07_load_daily_city_metrics
```