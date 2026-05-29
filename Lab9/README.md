# Lab 9: Artificial Neural Networks

## Duration
3 Hours

## Lab Objectives
- Understand neural network fundamentals
- Implement neural network components
- Train networks using backpropagation
- Apply to classification and recognition tasks

## Topics Covered

### Part A: Neural Network Foundations
1. **Biological Inspiration**
   - Biological neurons
   - Synapses and signal transmission
   - Learning mechanisms

2. **Artificial Neuron Model**
   - Inputs and weights
   - Bias term
   - Activation functions (sigmoid, ReLU, tanh)
   - Output calculation

3. **Network Architectures**
   - Single layer (perceptron)
   - Multi-layer feedforward
   - Recurrent networks
   - Convolutional networks

### Part B: Perceptron Learning
1. **Linear Classifiers**
   - Perceptron rule
   - Decision boundaries
   - Learning rate
   - Convergence conditions

2. **XOR Problem**
   - Perceptron limitations
   - Need for hidden layers
   - Solution with multi-layer network

### Part C: Multi-Layer Networks and Backpropagation
1. **Network Structure**
   - Input layer
   - Hidden layers
   - Output layer
   - Layer sizes and depth

2. **Backpropagation Algorithm**
   - Forward pass (prediction)
   - Error calculation
   - Backward pass (gradient computation)
   - Weight updates
   - Learning convergence

3. **Hyperparameter Tuning**
   - Learning rate
   - Network topology
   - Activation functions
   - Momentum
   - Regularization

### Part D: Special Network Types
1. **Hopfield Networks**
   - Content-addressable memory
   - Energy functions
   - Convergence properties
   - Pattern retrieval

2. **Self-Organizing Maps (SOM)**
   - Topological ordering
   - Competitive learning
   - Neighborhood functions
   - Applications

### Part E: Deep Learning Overview
- Deep neural networks
- Convolutional networks
- Recurrent networks
- Applications: image, text, speech

## Practical Exercises

### Exercise 1: Artificial Neuron Implementation
**Objective**: Implement basic neuron
```python
import numpy as np

class Neuron:
    def __init__(self, input_size):
        self.weights = np.random.randn(input_size)
        self.bias = 0
    
    def sigmoid(self, x):
        return 1 / (1 + np.exp(-x))
    
    def forward(self, inputs):
        # Calculate: output = sigmoid(w·x + b)
        pass
    
    def backward(self, error, inputs, learning_rate):
        # Update weights and bias
        pass
```

### Exercise 2: Perceptron for Linear Classification
**Objective**: Implement and train perceptron
- Problem: Binary classification (e.g., class 0 vs class 1)
- Dataset: Iris, OR/AND problems
- Implementation:
  - Initialize weights randomly
  - Training loop with perceptron rule
  - Test on separate dataset
- Visualize:
  - Decision boundary
  - Training convergence
  - Classification accuracy

### Exercise 3: Multi-Layer Network from Scratch
**Objective**: Implement feedforward network
```python
class NeuralNetwork:
    def __init__(self, layer_sizes):
        self.layers = []
        for i in range(len(layer_sizes) - 1):
            self.layers.append({
                'weights': np.random.randn(layer_sizes[i], layer_sizes[i+1]),
                'bias': np.zeros((1, layer_sizes[i+1]))
            })
    
    def forward(self, X):
        # Forward propagation
        pass
    
    def backward(self, X, y, learning_rate):
        # Backpropagation
        pass
    
    def train(self, X, y, epochs, learning_rate):
        # Training loop
        pass
    
    def predict(self, X):
        # Make predictions
        pass
```

### Exercise 4: XOR Problem Solution
**Objective**: Solve XOR with multi-layer network
- Demonstrate:
  - Why single-layer perceptron fails
  - How multi-layer network solves it
  - Hidden layer necessity
- Train network and visualize:
  - Decision boundaries for each neuron
  - Final classification regions
  - Convergence process

### Exercise 5: MNIST Digit Recognition
**Objective**: Build network for handwritten digit recognition
- Dataset: MNIST (28x28 images, 10 classes)
- Network:
  - Input: 784 neurons
  - Hidden: 128 neurons
  - Hidden: 64 neurons
  - Output: 10 neurons
- Training:
  - Normalize pixel values
  - Use cross-entropy loss
  - Monitor validation accuracy
- Evaluation:
  - Accuracy on test set
  - Confusion matrix
  - Example predictions

### Exercise 6: Activation Functions Comparison
**Objective**: Compare different activation functions
- Functions: sigmoid, tanh, ReLU, LeakyReLU
- Test on:
  - XOR problem
  - Iris classification
  - MNIST
- Measure:
  - Training time
  - Convergence speed
  - Final accuracy
- Analyze:
  - Vanishing gradient problem
  - Output ranges
  - Computational efficiency

### Exercise 7: Hopfield Network Implementation
**Objective**: Build associative memory network
- Pattern storage
- Pattern retrieval (even with noise)
- Energy calculation
- Convergence analysis
- Applications: pattern completion, noise filtering

### Exercise 8: Regularization and Overfitting
**Objective**: Implement regularization techniques
- L1 and L2 regularization
- Dropout
- Early stopping
- Batch normalization
- Test on classification task:
  - Monitor training vs validation loss
  - Analyze overfitting reduction
  - Compare regularization methods

### Exercise 9: Hyperparameter Optimization
**Objective**: Tune network for best performance
- Parameters:
  - Learning rate
  - Layer sizes
  - Number of hidden layers
  - Activation functions
  - Regularization strength
- Methods:
  - Grid search
  - Random search
  - Manual tuning
- Evaluate impact on:
  - Training time
  - Generalization
  - Computational cost

### Exercise 10: Nepal Application
**Objective**: Apply neural networks to Nepal context
- Applications:
  - Devanagari character recognition
  - Nepali document classification
  - Image classification (Nepali objects)
  - Time series prediction (weather, market)
- Implement:
  - Network architecture suitable for task
  - Data preprocessing
  - Training and evaluation
  - Results analysis

## Learning Outcomes
By the end of this lab, you should be able to:
- Understand biological and artificial neurons
- Implement neural networks from scratch
- Apply backpropagation for training
- Design network architectures
- Handle hyperparameter tuning
- Solve real-world classification problems

## Resources
- Russell & Norvig: AI (Chapter 18)
- Neural networks slides: Unit_09_Neural_Networks.md
- Deep learning frameworks: TensorFlow, PyTorch (reference)
- MNIST and other datasets
- Visualization tools: Matplotlib, Jupyter

## Lab Report Requirements
Submit:
1. Neuron implementation and testing
2. Perceptron for linear classification
3. Multi-layer network implementation
4. XOR problem solution with analysis
5. MNIST digit recognition with results
6. Activation function comparison study
7. Hopfield network for pattern storage
8. Regularization techniques analysis
9. Hyperparameter optimization results
10. Nepal application with full implementation
11. Code documentation and visualizations
