## Visualization Improvements

*   Generate a plot showing the average accuracy for each generation of the Genetic Algorithm.

## Hyperparameter Tuning

*   Tune the learning rate hyperparameter for the Multi-Layer Perceptron (MLP).

## Genetic Algorithm (GA) Enhancements

### Random Forests (RF)

*   Refactor the GA implementation for RFs.
*   Divide the main GA function into smaller, more readable functions.

### Multi-Layer Perceptron (MLP)

*   Improve the GA implementation for MLP.
*   Develop a more flexible representation for hidden layer architecture (depth and node count) beyond a fixed list like `[5,5]`. Allow the GA to optimize both the number of layers and the number of nodes per layer.

### Selection Strategy

*   Consider using a percentage-based elitism (e.g., top 10%) instead of a fixed number of individuals for the elitist selection mechanism.