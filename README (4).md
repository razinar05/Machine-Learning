# Machine Learning Class

**Name:** Razin Abdul Rezak
**Student ID:** 22010005

Decision Tree Classification using the Iris dataset in R.

## Overview

This project builds a Decision Tree model to classify Iris flower species (setosa, versicolor, virginica) based on sepal and petal measurements.

## Libraries Used

- `rpart` for building the decision tree
- `rpart.plot` for tree visualization
- `ggplot2` for plotting decision boundaries

## Contents

| Section | Description |
|---|---|
| 1. Basic Decision Tree | Load data, split into train/test, build and evaluate model |
| 2. Visualize the Tree | Three visualization methods using rpart.plot |
| 3. User Input Prediction | Four prediction methods including interactive console input |
| 4. Demonstration | Example predictions with known species characteristics |
| 5. Visual Comparison | Decision boundary plot using ggplot2 |
| 6. Interactive Session | Ready-to-use prediction interface |

## How to Run

```r
# Install required packages if not already installed
install.packages("rpart")
install.packages("rpart.plot")
install.packages("ggplot2")

# Then source the code file
source("code")
```

## Model Performance

The model is trained on 70% of the Iris dataset and evaluated on the remaining 30%, achieving high accuracy due to the well-separated nature of the Iris classes.
