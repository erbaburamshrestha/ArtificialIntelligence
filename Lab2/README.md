# Lab 2: Intelligent Agents

## Duration
5 Hours

## Lab Objectives
- Understand agent architecture and design
- Learn about agent performance evaluation
- Explore different types of agents
- Study agent-environment interactions

## Topics Covered
1. **Agent Basics**
   - Definition and characteristics
   - Agent vs program
   - Autonomy and intelligence

2. **Agent Architecture**
   - Sensor inputs and actuator outputs
   - Agent function vs program
   - Performance evaluation metrics

3. **Rationality and Omniscience**
   - Rational agents
   - Limits of rationality
   - Bounded rationality

4. **PEAS Description**
   - Performance measure
   - Environment
   - Actuators
   - Sensors

5. **Types of Agents**
   - Simple Reflex Agents
   - Model-Based Reflex Agents
   - Goal-Based Agents
   - Utility-Based Agents
   - Learning Agents

6. **Environment Taxonomy**
   - Fully observable vs Partially observable
   - Deterministic vs Stochastic
   - Episodic vs Sequential
   - Static vs Dynamic
   - Discrete vs Continuous

## Practical Exercises

### Exercise 1: PEAS Analysis
**Objective**: Analyze real-world scenarios using PEAS framework
- Develop PEAS descriptions for:
  - Autonomous vehicle
  - Robot vacuum cleaner
  - Chess playing program
  - Medical diagnosis system
  - Email spam filter

### Exercise 2: Agent Type Selection
**Objective**: Choose appropriate agent types for problems
- For given scenarios, determine:
  - Environment characteristics
  - Suitable agent type
  - Justification for choice
- Examples: traffic control, thermal control, web spider

### Exercise 3: Simple Reflex Agent Implementation
**Objective**: Implement a basic reflex agent
```python
# Implement a simple vacuum cleaner agent
class VacuumAgent:
    def __init__(self):
        self.location = 'A'  # Start in location A
        self.state = {}
    
    def perceive(self, environment):
        # Get sensor input
        pass
    
    def act(self):
        # Choose action based on percept
        pass
```

### Exercise 4: Environment Simulator
**Objective**: Create a simple agent-environment simulator
- Build an environment with:
  - Multiple locations
  - Agent that can move and clean
  - Dirt that accumulates
  - Performance metrics (cleaned areas, efficiency)
- Test different agent types and compare performance

### Exercise 5: Agent Design Document
**Objective**: Design a complete agent system
- Choose a real-world problem
- Describe PEAS components
- Design agent architecture
- Specify decision-making mechanism
- Define success criteria

## Learning Outcomes
By the end of this lab, you should be able to:
- Analyze problems using the PEAS framework
- Classify agents and environments appropriately
- Design agent architectures for specific problems
- Evaluate agent performance metrics
- Understand trade-offs in agent design

## Resources
- Russell & Norvig: Artificial Intelligence - A Modern Approach (Chapter 2)
- Agent lecture slides: Unit_02_Agents.md
- Python for AI (implementation reference)

## Lab Report Requirements
Submit:
1. PEAS analyses for multiple scenarios
2. Agent type selections with justifications
3. Implemented agent code with documentation
4. Environment simulator with test results
5. Agent design document for a chosen problem
