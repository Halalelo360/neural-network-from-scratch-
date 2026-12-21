# Neural Network from Scratch

A small, dependency-light NumPy implementation of a neural network that learns the XOR function. This project demonstrates forward propagation and backpropagation without using a machine learning framework.

## Requirements

- Python 3
- NumPy

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install numpy
```

## Run

```bash
python learn.py
```

The script trains for 10,000 iterations and prints the network's rounded predictions for all four XOR input combinations:

```text
[0. 1. 1. 0.]
```

## How It Works

The network has:

- An input of two features
- One hidden layer with two neurons
- A sigmoid activation function
- One output neuron

It is trained on:

| Input | Expected output |
|---|---|
| `[0, 0]` | `0` |
| `[0, 1]` | `1` |
| `[1, 0]` | `1` |
| `[1, 1]` | `0` |

During each iteration, `learn.py` performs forward propagation, calculates the prediction error, propagates that error backward through the network, and updates the weights and biases.

## Project Structure

- `learn.py` - XOR dataset, network initialization, training loop, and prediction output
