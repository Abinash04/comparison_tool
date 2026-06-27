# comparison_tool

A tool to compare 2 csv files and using AI generate analytical reports

# Download miniconda on MacOS

```
curl -O https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-arm64.sh

-- Installation in terminal
bash ./Miniconda3-latest-MacOSX-arm64.sh

-- Verify Installation
conda --version
conda 26.3.2
```
conda create -n csvcompare python=3.12
conda activate csvcompare
pip install streamlit pandas plotly