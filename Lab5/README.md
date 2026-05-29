# Lab 5: Knowledge Representation

## Duration
8 Hours

## Lab Objectives
- Understand different knowledge representation methods
- Learn propositional and first-order logic
- Implement knowledge-based systems
- Apply reasoning techniques

## Topics Covered

### Part A: Knowledge Types and Representation
1. **Types of Knowledge**
   - Declarative knowledge (facts)
   - Procedural knowledge (how-to)
   - Meta-knowledge
   - Heuristic knowledge

2. **Representation Methods**
   - Logic-based (symbolic)
   - Frame-based
   - Network-based
   - Rule-based

### Part B: Propositional Logic
1. **Syntax and Semantics**
   - Propositions and logical operators
   - Truth tables
   - Well-formed formulas

2. **Logical Inference**
   - Modus ponens
   - Resolution
   - Forward and backward chaining

3. **Propositional Logic Applications**
   - Simple rule-based systems
   - Boolean satisfiability
   - Circuit design

### Part C: First-Order Logic (FOPL)
1. **FOPL Syntax**
   - Constants, variables, predicates
   - Functions
   - Quantifiers (∀, ∃)
   - Well-formed formulas

2. **FOPL Semantics**
   - Interpretation
   - Models
   - Validity and satisfiability

3. **Inference in FOPL**
   - Unification algorithm
   - Substitution
   - Resolution rule
   - Clausal normal form

### Part D: Knowledge Structures
1. **Semantic Networks**
   - Nodes and links
   - ISA relationships
   - Property inheritance
   - Advantages and limitations

2. **Frames**
   - Slots and facets
   - Default values
   - Triggers and demons
   - Frame inheritance

3. **Rules and Rule Systems**
   - If-then rules
   - Rule chaining
   - Conflict resolution

### Part E: Reasoning Methods
- Resolution theorem proving
- Forward chaining
- Backward chaining
- Non-monotonic reasoning

## Practical Exercises

### Exercise 1: Propositional Logic Implementation
**Objective**: Build a propositional logic system
```python
class PropositionEngine:
    def __init__(self):
        self.knowledge_base = {}
    
    def add_rule(self, premise, conclusion):
        # Add if-then rule
        pass
    
    def query(self, statement):
        # Check if statement is true
        pass
    
    def modus_ponens(self, rule, fact):
        # Apply modus ponens
        pass
```

### Exercise 2: Semantic Network Representation
**Objective**: Represent knowledge as semantic network
- Create network for:
  - Animal classification
  - Family relationships
  - Nepali geography
- Implement:
  - Node creation
  - Link establishment
  - Property inheritance
  - Query answering

### Exercise 3: Frame-Based Representation
**Objective**: Design frame system
```python
class Frame:
    def __init__(self, name, parent=None):
        self.name = name
        self.parent = parent
        self.slots = {}
    
    def add_slot(self, slot_name, value, facets=None):
        # Add slot with facets
        pass
    
    def inherit_value(self, slot_name):
        # Get value from parent frame
        pass
```

### Exercise 4: First-Order Logic Unification
**Objective**: Implement unification algorithm
```python
def unify(term1, term2, substitution={}):
    # Find most general unifier
    # Handle variables, constants, compound terms
    pass

def apply_substitution(formula, subst):
    # Apply substitution to formula
    pass
```

### Exercise 5: Forward Chaining Expert System
**Objective**: Build forward chaining inference engine
- Knowledge base in FOPL
- Facts and rules
- Forward chaining algorithm
- Trace execution
- Example domain: Medical diagnosis or Car repair

### Exercise 6: Backward Chaining Expert System
**Objective**: Implement backward chaining reasoning
- Goal-driven inference
- Proof search
- Backtracking
- Example: Nepali agriculture advisor or visa recommendation

### Exercise 7: Resolution Theorem Prover
**Objective**: Implement resolution-based reasoning
- Convert formulas to CNF
- Apply resolution rule
- Prove theorems
- Handle refutation

### Exercise 8: Knowledge Engineering Project
**Objective**: Build complete knowledge-based system
- Choose domain (Agriculture, Healthcare, Education)
- Acquire knowledge
- Represent in appropriate formalism
- Implement inference engine
- Test and validate

## Learning Outcomes
By the end of this lab, you should be able to:
- Represent knowledge in multiple formalisms
- Understand propositional and first-order logic
- Implement inference mechanisms
- Build knowledge-based systems
- Apply reasoning to solve problems

## Resources
- Russell & Norvig: AI (Chapter 7-9)
- Knowledge representation slides: Unit_05_Knowledge_Representation.md
- Logic programming: Python LogicAI libraries
- Knowledge acquisition techniques

## Lab Report Requirements
Submit:
1. Propositional logic system with examples
2. Semantic network representations
3. Frame-based knowledge structure
4. Unification algorithm implementation
5. Forward and backward chaining systems
6. Resolution theorem prover
7. Complete knowledge-based system project
8. Code documentation and knowledge base examples
