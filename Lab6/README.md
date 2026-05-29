# Lab 6: Learning Systems

## Duration
4 Hours

## Lab Objectives
- Understand different learning paradigms
- Implement machine learning algorithms
- Build decision trees and classifiers
- Explore reinforcement learning

## Topics Covered

### Part A: Learning Fundamentals
1. **Types of Learning**
   - Supervised learning
   - Unsupervised learning
   - Reinforcement learning
   - Semi-supervised learning

2. **Learning Framework**
   - Training and test sets
   - Validation
   - Cross-validation
   - Overfitting and regularization

### Part B: Rote Learning
- Memorization-based learning
- Pattern matching
- Case-based learning
- Limitations and applications

### Part C: Inductive Learning
1. **Decision Trees**
   - Tree structure
   - Attribute selection (Information gain, Gini index)
   - ID3, C4.5 algorithms
   - Pruning techniques

2. **Concept Learning**
   - Version space algorithm
   - Candidate elimination
   - Hypothesis space

3. **Evaluation Metrics**
   - Accuracy, Precision, Recall
   - F1-score
   - ROC curves
   - Confusion matrix

### Part D: Explanation-Based Learning
- Learning from explanation
- Operationalization
- Generalization

### Part E: Reinforcement Learning
1. **Basic Concepts**
   - Agents and environments
   - Rewards and penalties
   - Policy and value functions
   - Exploration vs exploitation

2. **Q-Learning Algorithm**
   - Q-value estimation
   - Temporal difference learning
   - Epsilon-greedy strategy
   - Convergence properties

3. **Applications**
   - Robot control
   - Game playing
   - Autonomous systems

## Practical Exercises

### Exercise 1: Decision Tree Implementation
**Objective**: Build decision tree classifier from scratch
```python
class DecisionNode:
    def __init__(self, attribute=None, value=None, results=None):
        self.attribute = attribute
        self.value = value
        self.results = results
        self.tb = None  # True branch
        self.fb = None  # False branch

class DecisionTree:
    def calculate_entropy(self, data):
        # Calculate information entropy
        pass
    
    def information_gain(self, data, attribute):
        # Calculate information gain
        pass
    
    def build_tree(self, data):
        # Build decision tree recursively
        pass
    
    def classify(self, instance):
        # Classify new instance
        pass
```

### Exercise 2: Decision Tree on Real Dataset
**Objective**: Apply decision tree to classification problem
- Use Iris dataset or similar
- Build tree using ID3 algorithm
- Visualize tree structure
- Evaluate performance:
  - Accuracy
  - Precision
  - Recall
- Compare with pruned vs unpruned trees
- Test on Nepal-specific dataset if available

### Exercise 3: Q-Learning Implementation
**Objective**: Implement Q-learning algorithm
```python
class QLearningAgent:
    def __init__(self, states, actions, learning_rate=0.1, discount=0.9):
        self.Q = {}  # Q-value table
        self.states = states
        self.actions = actions
        self.alpha = learning_rate
        self.gamma = discount
    
    def update_q_value(self, state, action, reward, next_state):
        # Update Q-value using Bellman equation
        pass
    
    def select_action(self, state, epsilon=0.1):
        # Epsilon-greedy action selection
        pass
    
    def learn(self, episodes):
        # Train agent
        pass
```

### Exercise 4: Q-Learning for Grid Navigation
**Objective**: Train agent to navigate grid world
- Define environment:
  - Grid with obstacles
  - Goal position
  - Rewards: -1 per step, +10 at goal
- Train Q-learning agent
- Visualize learned policy
- Analyze convergence
- Test on different grid layouts

### Exercise 5: Game Learning with Q-Learning
**Objective**: Apply Q-learning to simple game
- Example: Snake game, Flappy Bird, or simple arcade game
- State representation
- Action space definition
- Reward structure design
- Train agent using Q-learning
- Evaluate performance improvement

### Exercise 6: Ensemble Learning
**Objective**: Combine multiple learners
- Implement:
  - Random Forest (multiple decision trees)
  - Bagging
  - Boosting (AdaBoost)
- Compare individual vs ensemble performance
- Analyze bias-variance tradeoff

### Exercise 7: Nepal Problem Application
**Objective**: Apply machine learning to Nepal context
- Choose problem:
  - Agricultural yield prediction
  - Disease diagnosis
  - Earthquake damage assessment
  - Student performance prediction
- Acquire/preprocess data
- Build and evaluate model
- Deploy solution

## Learning Outcomes
By the end of this lab, you should be able to:
- Implement decision tree algorithms
- Understand machine learning fundamentals
- Apply Q-learning to sequential decision problems
- Evaluate model performance
- Work with real-world datasets

## Resources
- Russell & Norvig: AI (Chapter 18-21)
- Learning systems slides: Unit_06_Learning_Systems.md
- scikit-learn library for reference
- Reinforcement learning tutorials
- Nepal datasets (agriculture, health, etc.)

## Lab Report Requirements
Submit:
1. Decision tree implementation and analysis
2. Application to classification dataset
3. Q-learning implementation
4. Grid world navigation solution
5. Game learning results and analysis
6. Ensemble learning comparison
7. Nepal problem application with results
8. Performance metrics and visualizations
