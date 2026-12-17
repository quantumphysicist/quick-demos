# Quick Demos

Short, self-contained demonstrations of technical concepts.

## Interactive demos

- [Centroid Visualiser](https://quantumphysicist.github.io/centroid-visualisation/) — see how the centroid changes as you add points. [View the repository](https://github.com/quantumphysicist/centroid-visualisation)

- [K-means clustering](https://quantumphysicist.github.io/k-means-visualisation-v2/) — step through the algorithm to see how points are assigned to clusters and how the centroids move. [View the repository](https://github.com/quantumphysicist/k-means-visualisation-v2)

## Worked examples

- [Transposed Convolution Explained Simply](https://quantumphysicist.github.io/quick-demos/transposed_convolution_explainer_simply.html) — see how each value in a 2×2 input multiplies the entire 2×2 filter and how the four overlapping patches add up to a 3×3 output. [View the source](https://github.com/quantumphysicist/quick-demos/blob/main/transposed_convolution_explainer_simply.html)

## Notebooks

- [Dilated convolution equivalence](dilated_convolution_equivalence.ipynb) — shows that a 3×3 kernel with one-position gaps (`dilation=2` in PyTorch and TensorFlow) is equivalent to a sparse 5×5 kernel with the intervening weights fixed at zero.
