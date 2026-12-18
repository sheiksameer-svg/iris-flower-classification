# Iris Flower Classifier

This project uses the Iris dataset to classify flowers into setosa, versicolor, or virginica from four measurements: sepal length, sepal width, petal length, and petal width.

## How to run
1. Open `iris_completed_no_images.ipynb` in Google Colab or Jupyter.
2. Run all cells from top to bottom (`Runtime > Run all` in Colab).
3. The Iris dataset is included with scikit-learn, so no separate dataset download is needed.

## Results (test set)
The dataset was split into 80% training data and 20% test data using `random_state=42` and stratification.

| Model | Test accuracy |
|---|---:|
| Baseline (most frequent) | 0.333 (33.3%) |
| k-nearest neighbours (k = 5, with feature scaling) | 0.933 (93.3%) |
| Decision tree | 0.933 (93.3%) |

### Confusion matrix — k-NN
Rows are actual classes and columns are predicted classes. Class order: setosa, versicolor, virginica.

| Actual \\ Predicted | setosa | versicolor | virginica |
|---|---:|---:|---:|
| setosa | 10 | 0 | 0 |
| versicolor | 0 | 10 | 0 |
| virginica | 0 | 2 | 8 |

## Conclusion
I would choose the k-nearest neighbours model because it achieved 93.3% test accuracy, much higher than the 33.3% baseline. The decision tree also achieved 93.3%, so both models performed equally well on this test split. k-NN uses scaled features, which is important because it compares distances between flower measurements. The confusion matrix shows that k-NN classified all setosa flowers correctly and made only two errors among the other two species.
