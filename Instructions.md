# TLDR: Instructions on running this tool
### Preface
It is recommended to run this tool in the following order:
1. Preparation: Provide the dataframes for training and testing
2. Run ML Pipeline: Model training and testing

### 1. Preparation
* Place the dataframe CSV files for model training in `data/current/train/` directory
* Place the dataframe CSV files for model testing in `data/current/test/` directory

### 2. Run ML Pipeline
* `cd src` to change into `src/` directory
* `python baseline.py` to run the ML pipeline
* The output and results can be found at `data/current/stdout.txt`
