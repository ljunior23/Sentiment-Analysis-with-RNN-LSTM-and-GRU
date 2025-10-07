# Sentiment Analysis with RNN, LSTM, and GRU

This workspace contains a Jupyter Notebook `SentimentAnalysis.ipynb` that demonstrates training and evaluating three recurrent neural network architectures (SimpleRNN, LSTM, and GRU) on the Keras IMDB movie review sentiment dataset.

## Contents

- `SentimentAnalysis.ipynb` - Main notebook. Loads the IMDB dataset, preprocesses sequences with padding, defines three models (RNN, LSTM, GRU), trains each model, evaluates on the test set, and plots training accuracy.

## Project overview

- Dataset: Keras IMDB dataset (binary sentiment labels: 0 = negative, 1 = positive).
- Vocabulary size: 10,000 (configured in the notebook).
- Sequence length: 100 tokens (padded/truncated in the notebook).
- Models: Embedding + SimpleRNN/LSTM/GRU -> Dense(1, sigmoid)
- Loss: Binary crossentropy
- Optimizer: Adam

## Setup

This notebook is designed to run with Python 3.8+ and the following minimal packages. Using a virtual environment is recommended.

Recommended packages (pip):

```
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install --upgrade pip
pip install jupyterlab notebook matplotlib tensorflow
```

Notes:
- On Windows, activate the virtual environment with PowerShell using `.\.venv\Scripts\Activate.ps1`.
- If you have a GPU-enabled machine and want to use GPU TensorFlow, install the appropriate `tensorflow` variant following TensorFlow's official instructions.

## Running the notebook

1. Open a terminal (PowerShell) in the workspace folder `d:\TextGeneration`.
2. Activate your virtual environment (if created).
3. Start Jupyter Lab or Notebook:

```
jupyter lab
# or
jupyter notebook
```

4. Open `SentimentAnalysis.ipynb` and run the cells sequentially.

## Notes and tips

- Training RNN/LSTM/GRU models can be slow on CPU. Reduce `epochs` or `max_len` in the notebook for quicker experiments.
- Use `validation_split=0.2` (already set in the notebook) to monitor validation performance during training.
- Consider callbacks such as `EarlyStopping` and `ModelCheckpoint` to prevent overfitting and save the best model.

## Files

- `SentimentAnalysis.ipynb` - Notebook with code and plots.
- `README.md` - This file.
