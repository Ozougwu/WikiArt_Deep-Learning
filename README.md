# WikiArt Deep Learning

## Overview

This project applies deep learning techniques for multi-class image classification of paintings, aiming to correctly identify the painter of a given artwork by automatically identifying genres or styles from digital artwork images. The models leverage datasets derived from a curated subset of the WikiArt dataset, comprising paintings by 23 distinct artists.

## Repository Contents

- **[WikiArt_Combined_V6.ipynb](WikiArt_Combined_V6.ipynb):** Utilized EfficientNetB0 Ablation Study. Contains data exploration preparation, model building, training, evaluation, and results.
- **[deeplearning_project.ipynb](deeplearning_project.ipynb):** Applied ResNet50 model with progressive training phases and deep learning strategies for painting classification.
- **[report.pdf](report.pdf):** Project report summarizing the approach, findings, and results.

## Getting Started

### Prerequisites

- Python 3.x
- Common deep learning libraries (e.g., TensorFlow, Keras, numpy, matplotlib, scikit-learn)

> Install dependencies by running:
> ```
> pip install jupyter tensorflow numpy matplotlib scikit-learn
> ```
> (Edit for your actual requirements.)

### Usage

1. Clone this repository:
    ```
    git clone https://github.com/Ozougwu/WikiArt_Deep-Learning.git
    cd WikiArt_Deep-Learning
    ```

2. Download or prepare your dataset (refer to instructions/data links inside the notebooks).

3. Open the primary notebook in Jupyter:
    ```
    jupyter notebook WikiArt_Combined_V6.ipynb
    ```

4. Run the notebook cells sequentially, following instructions and comments within. This will guide you through preprocessing, model training, evaluation, and exploring results.

5. See `report.pdf` for a summary of the methodology and findings.

## Project Goals

- Build and evaluate models that classify paintings into multiple categories and identify the artist.
- Explore different deep learning architectures and preprocessing strategies.
- Analyze and summarize performance.
