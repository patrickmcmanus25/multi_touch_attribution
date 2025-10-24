# Multi-Touch Attribution Project

## Setup
1. Install Anaconda.
2. Create environment: `conda env create -f environment.yml`
3. Activate environment: `conda activate mta_project`
4. Run data generation: `python src/generate_data.py`
5. Run model: `python src/model.py`

## Project Structure
- `data/raw/`: Sample marketing data.
- `data/processed/`: Attribution results.
- `src/`: Python scripts for data generation and modeling.
- `shap_importance.png`: Visualization of touchpoint importance.