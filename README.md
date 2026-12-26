# Image Sentiment Classification

Recognizing seven facial emotions in grayscale photos with convolutional neural networks.

## Overview

- **Data:** more than 20,000 pre-labeled 48×48 grayscale face images in 7 emotion classes.
- **Models:** a VGG-style CNN and a ResNet-style CNN, both written in TensorFlow.
- **Platform:** trained on Google Colab, with data and models saved to Google Drive.

## Notebooks

| Notebook | What it does |
| --- | --- |
| `ParseData.ipynb` | Reads `train.csv` and `test.csv`, scales and normalizes the pixels, and saves them as DataFrames |
| `VGGnet.ipynb` | Trains and evaluates the VGG-style network |
| `ResNet.ipynb` | Trains and evaluates the ResNet-style network with residual blocks |

## How to run

1. Open the notebooks in Google Colab and mount your Google Drive.
2. Put `train.csv` and `test.csv` in the Drive folder the notebooks point to.
3. Run `ParseData.ipynb` first, then either model notebook.

The dataset itself isn't included in this repository.

## Changelog

See [CHANGELOG.md](CHANGELOG.md). Branch, commit and pull request rules are in [CONTRIBUTING.md](CONTRIBUTING.md).
