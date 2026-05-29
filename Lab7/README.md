# Lab 7: Reasoning Under Uncertainty

## Duration
3 Hours

## Lab Objectives
- Understand reasoning under uncertainty
- Learn probabilistic reasoning methods
- Implement Bayesian networks
- Apply reasoning to real-world problems

## Topics Covered

### Part A: Fundamental Concepts
1. **Certainty Factors and Confidence**
   - Belief and disbelief
   - Confidence levels
   - Uncertainty propagation

2. **Probability Basics**
   - Prior probability
   - Conditional probability
   - Joint probability distribution
   - Independence and conditional independence

3. **Bayes' Theorem**
   - Formulation: P(A|B) = P(B|A)P(A)/P(B)
   - Likelihood and posterior
   - Application to inference

### Part B: Monotonic vs Non-Monotonic Reasoning
1. **Monotonic Reasoning**
   - Classical logic
   - Monotonicity property
   - Limitations in real-world

2. **Non-Monotonic Reasoning**
   - Default reasoning
   - Circumscription
   - Closed-world assumption
   - Truth maintenance systems

### Part C: Bayesian Networks
1. **Network Structure**
   - Nodes (random variables)
   - Directed acyclic graph (DAG)
   - Conditional probability tables (CPT)
   - D-separation and independence

2. **Inference in Bayesian Networks**
   - Exact inference (enumeration, variable elimination)
   - Approximate inference (rejection sampling, likelihood weighting)
   - Belief propagation

3. **Learning Bayesian Networks**
   - Structure learning
   - Parameter learning

### Part D: Case-Based Reasoning
1. **CBR Cycle**
   - Retrieve
   - Reuse
   - Revise
   - Retain

2. **Similarity Metrics**
   - Feature-based similarity
   - Structural similarity
   - Case adaptation

### Part E: Applications
- Medical diagnosis under uncertainty
- Nepali context applications
- Decision making under uncertainty

## Practical Exercises

### Exercise 1: Probability Computations
**Objective**: Practice probability calculations
- Calculate joint probabilities
- Apply Bayes' theorem
- Use conditional probability
- Problem examples:
  - Medical test accuracy
  - Weather prediction
  - Email spam detection

### Exercise 2: Bayesian Network Implementation
**Objective**: Build and query Bayesian networks
```python
class BayesianNetwork:
    def __init__(self):
        self.nodes = {}
        self.edges = {}
    
    def add_node(self, name, cpt):
        # Add node with conditional probability table
        pass
    
    def add_edge(self, parent, child):
        # Add directed edge
        pass
    
    def query(self, variables, evidence):
        # Perform inference
        pass
    
    def enumerate_all(self, variables, evidence):
        # Exact inference by enumeration
        pass
```

### Exercise 3: Medical Diagnosis System
**Objective**: Build Bayesian network for diagnosis
- Network structure:
  - Diseases (nodes)
  - Symptoms (evidence)
  - Test results
- Define CPTs for:
  - Disease prior probabilities
  - Symptom likelihoods
  - Test accuracy
- Queries:
  - P(Disease | Symptoms, Test results)
  - Most likely diagnosis

### Exercise 4: Weather Prediction Network
**Objective**: Model weather using Bayesian network
- Variables:
  - Current season
  - Current weather
  - Tomorrow's weather
  - Rainfall
  - Temperature
- Build network with dependencies
- Query:
  - P(Tomorrow = Rainy | Today = Cloudy)
  - Predict weather sequence

### Exercise 5: Sampling-Based Inference
**Objective**: Implement approximate inference
- Rejection sampling
- Likelihood weighting
- Gibbs sampling
- Compare with exact inference:
  - Accuracy
  - Computation time
  - Sample efficiency

### Exercise 6: Case-Based Reasoning System
**Objective**: Implement CBR for problem solving
- Domain: Student course recommendation or travel planning
- Case representation
- Similarity metric
- Case retrieval
- Reuse and adaptation
- Retention of new cases

### Exercise 7: Nepal Application
**Objective**: Apply reasoning under uncertainty to Nepal
- Problems:
  - Disease diagnosis in rural Nepal
  - Earthquake risk assessment
  - Agricultural yield prediction
  - Natural disaster management
- Build Bayesian network
- Acquire probability data
- Perform inference
- Evaluate system

## Learning Outcomes
By the end of this lab, you should be able to:
- Understand probability theory
- Build and query Bayesian networks
- Apply Bayes' theorem to inference
- Implement approximate inference methods
- Apply CBR to problem solving
- Handle uncertainty in reasoning

## Resources
- Russell & Norvig: AI (Chapter 13-16)
- Reasoning slides: Unit_07_Reasoning.md
- Bayesian network libraries (pgmpy, pymc)
- Medical/weather/Nepal datasets
- Graphviz for network visualization

## Lab Report Requirements
Submit:
1. Probability computation exercises
2. Bayesian network implementation
3. Medical diagnosis system with analysis
4. Weather prediction network
5. Comparison of exact vs approximate inference
6. Case-based reasoning system
7. Nepal application with results
8. Network visualization and documentation
