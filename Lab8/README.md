# Lab 8: Expert Systems

## Duration
4 Hours

## Lab Objectives
- Understand expert system architecture
- Learn knowledge acquisition methods
- Implement inference engines
- Build complete expert systems

## Topics Covered

### Part A: Expert Systems Fundamentals
1. **Expert System Characteristics**
   - Domain-specific knowledge
   - Decision support
   - Explanation capability
   - Knowledge separation from inference

2. **Architecture Components**
   - Knowledge base (facts + rules)
   - Inference engine
   - User interface
   - Explanation module
   - Knowledge acquisition module

3. **Knowledge Base Design**
   - Rule representation (if-then)
   - Fact representation
   - Knowledge organization
   - Conflict resolution strategies

### Part B: Inference Mechanisms
1. **Forward Chaining**
   - Data-driven inference
   - Fact-driven rules
   - When to use

2. **Backward Chaining**
   - Goal-driven inference
   - Why questions
   - When to use

3. **Conflict Resolution**
   - Specificity
   - Recency
   - Salience
   - Priority

### Part C: Uncertainty in Expert Systems
- Certainty factors
- Confidence levels
- Rule confidence propagation
- Combining evidence

### Part D: Knowledge Acquisition
1. **Knowledge Elicitation**
   - Interviews
   - Task analysis
   - Document analysis
   - Process observation

2. **Knowledge Representation**
   - Rule formalization
   - Exception handling
   - Hierarchical organization

3. **Knowledge Validation**
   - Rule consistency checking
   - Redundancy detection
   - Completeness analysis

### Part E: Expert System Design Methodology
1. **Problem Definition**
   - Feasibility study
   - Scope definition
   - Resource planning

2. **Design Phase**
   - Knowledge acquisition
   - Prototype development
   - Testing strategy

3. **Development Phase**
   - Full implementation
   - Refinement
   - Integration

4. **Deployment and Maintenance**
   - User training
   - System evaluation
   - Knowledge updates

### Part F: Nepali Applications
- Agricultural advisory systems
- Medical diagnosis in rural areas
- Visa recommendation systems
- Educational guidance

## Practical Exercises

### Exercise 1: Simple Rule-Based System
**Objective**: Build basic expert system shell
```python
class ExpertSystem:
    def __init__(self):
        self.facts = set()
        self.rules = []
        self.trace = []
    
    def add_fact(self, fact):
        self.facts.add(fact)
    
    def add_rule(self, premises, conclusion, confidence=1.0):
        self.rules.append({
            'premises': premises,
            'conclusion': conclusion,
            'confidence': confidence
        })
    
    def forward_chain(self):
        # Apply forward chaining
        pass
    
    def backward_chain(self, goal):
        # Apply backward chaining
        pass
    
    def get_explanation(self):
        # Return trace of reasoning
        return self.trace
```

### Exercise 2: Automotive Diagnosis Expert System
**Objective**: Build expert system for car troubleshooting
- Knowledge base:
  - Symptoms (won't start, won't stop, noise, etc.)
  - Possible causes (battery, fuel, ignition, etc.)
  - Diagnostic rules
- Rules with confidence:
  - IF Battery_Dead THEN Check_Connections (0.9)
  - IF Engine_Cranks_But_No_Start THEN Check_Fuel (0.8)
- Implementation:
  - Forward and backward chaining
  - Explanation of diagnosis
  - Confidence factor propagation
  - Test with various symptoms

### Exercise 3: Medical Diagnosis Expert System
**Objective**: Build medical diagnostic system
- Domain: Simple disease diagnosis
- Symptoms as input
- Rules based on medical knowledge
- Differential diagnosis
- Confidence levels for each diagnosis
- Recommendations (consult doctor, home treatment, etc.)

### Exercise 4: Agricultural Advisory System (Nepal)
**Objective**: Build expert system for Nepali farmers
- Knowledge:
  - Crops suitable for regions
  - Climate and soil requirements
  - Pest and disease management
  - Fertilizer recommendations
  - Irrigation guidelines
- Input:
  - Region/district
  - Soil type
  - Season
  - Pest observation
- Output:
  - Crop recommendations
  - Pest management
  - Fertilizer suggestions

### Exercise 5: Visa Recommendation System
**Objective**: Build expert system for visa decisions
- Input factors:
  - Nationality
  - Income
  - Employment status
  - Education
  - Purpose of travel
  - Duration
- Rules:
  - Visa type eligibility
  - Required documents
  - Processing time
  - Approval likelihood
- Output:
  - Recommended visa type
  - Required documents
  - Approval probability

### Exercise 6: Explanation Module
**Objective**: Implement comprehensive explanation capability
- How explanation: Rule sequence that led to conclusion
- Why explanation: Reason for asking question
- Trace of reasoning: Step-by-step inference
- Confidence justification: Why confidence value assigned
- Alternative explanations

### Exercise 7: Uncertainty Handling
**Objective**: Implement certainty factors
- Rule confidence representation
- Evidence combination:
  - Conjunction: min(CF1, CF2)
  - Disjunction: max(CF1, CF2)
  - Negation: 1 - CF
- Threshold-based conclusion
- Confidence propagation through rules

### Exercise 8: Complete Expert System Project
**Objective**: Develop production expert system
- Problem selection
- Knowledge acquisition from domain expert
- Knowledge representation
- Implementation (forward/backward chaining)
- User interface
- Testing and validation
- Documentation

## Learning Outcomes
By the end of this lab, you should be able to:
- Design expert system architecture
- Acquire and represent knowledge
- Implement inference engines
- Handle uncertainty in expert systems
- Provide explanations for conclusions
- Build production-quality expert systems

## Resources
- Russell & Norvig: AI (Chapter 10-12)
- Expert systems slides: Unit_08_Expert_Systems.md
- Expert system shells (CLIPS, Jess reference)
- Knowledge engineering guidelines
- Nepali domain expertise resources

## Lab Report Requirements
Submit:
1. Expert system shell implementation
2. Automotive diagnosis system with rules
3. Medical diagnosis system
4. Agricultural advisory system (Nepal focus)
5. Visa recommendation system
6. Explanation module documentation
7. Uncertainty handling implementation
8. Complete project system with:
   - Knowledge base
   - Inference engine
   - User interface
   - Test results
   - Documentation
