# Chapter 2 - Setting up the Adversarial Playground

## Packages:

- scikit-learn
- tensorflow
- pytorch
- keras

## Environment Creation

### Python in WSL2

1. python3 -m venv .venv
2. Activation:

- **Linux**: source .venv\Scripts\activate
- **Windows**: .venv\Scripts\activate

### Conda activation

1. conda create --name "adversai-..." python=3.14
2. conda activate "conda activate adversarialAI-plgr"

### Package Installation

1. pip install pandas, matplotlib, ipykernel

-- OR --

2. Install from requirements file: pip install -r Ch2-AdversarialPlayground/requirements.txt

### Jupyter Setup

- While in active environment

python -m ipykernel install --user --name=secure-ai --display-name="Secure AI"

### Verification

1. Deactivate virtual environment: deactivae or conda deactivate
2. Start jupyter notebok server: jupyter notebook -> View -> Open Jupyter Lab
3. If jupyter not in virtual environment: pip install jupyter
