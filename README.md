# Quick Demos

Short, self-contained demonstrations of technical concepts.

## Interactive demos

- [Centroid Visualiser](https://quantumphysicist.github.io/centroid-visualisation/) — see how the centroid changes as you add points. [View the repository](https://github.com/quantumphysicist/centroid-visualisation)

- [K-means clustering](https://quantumphysicist.github.io/k-means-visualisation-v2/) — step through the algorithm to see how points are assigned to clusters and how the centroids move. [View the repository](https://github.com/quantumphysicist/k-means-visualisation-v2)

## Worked examples

- [Transposed Convolution Explained Simply](https://quantumphysicist.github.io/quick-demos/transposed_convolution_explainer_simply.html) — see how each value in a 2×2 input multiplies the entire 2×2 filter and how the four overlapping patches add up to a 3×3 output. [View the source](https://github.com/quantumphysicist/quick-demos/blob/main/transposed_convolution_explainer_simply.html)

## Notebooks

- [Dilated convolution equivalence](dilated_convolution_equivalence.ipynb) — shows that a 3×3 kernel with one-position gaps (`dilation=2` in PyTorch and TensorFlow) is equivalent to a sparse 5×5 kernel with the intervening weights fixed at zero.

## Further resources

### [Teaching Data Science](https://github.com/quantumphysicist/Teaching-Data-Science)

A collection of Jupyter notebooks and Python scripts I've created for teaching data science. Many of these use deliberately simple examples to help you understand how things work, and encourage you to experiment for yourself.

Topics include:

- **Logistic Regression** — explore binary and multiclass classification using synthetic datasets, adjust the amount of noise and investigate the effect on model performance.
- **Natural Language Processing** — understand how CountVectorizer and TF-IDF work from first principles.
- **Using APIs to Access Data** — retrieve real-world weather data using Python.
- **Writing High-Quality Code** — follow a worked example of how to turn "ugly code" into "beautiful code".
