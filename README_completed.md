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

# Conclusion 
The KNN model achieved 93.33% test accuracy and correctly classified 28 out of 30 test samples. The Decision Tree model also achieved 93.33% accuracy, while the baseline model achieved 33.33%. Therefore, KNN was selected as the final model for this Iris flower classification project.
