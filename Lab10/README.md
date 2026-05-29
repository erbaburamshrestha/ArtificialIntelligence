# Lab 10: Natural Language Processing

## Duration
2 Hours

## Lab Objectives
- Understand NLP components and pipeline
- Implement text preprocessing techniques
- Build NLP applications
- Address Nepali NLP challenges

## Topics Covered

### Part A: NLP Fundamentals
1. **NLP Pipeline**
   - Text preprocessing
   - Tokenization
   - Part-of-speech tagging
   - Named entity recognition
   - Parsing
   - Semantic analysis

2. **Text Representation**
   - Bag-of-words
   - TF-IDF
   - Word embeddings (Word2Vec, GloVe)
   - Contextual embeddings

3. **Language Models**
   - N-gram models
   - Probabilistic models
   - Neural language models

### Part B: Natural Language Understanding (NLU)
1. **Syntactic Analysis**
   - Tokenization
   - Part-of-speech tagging
   - Dependency parsing
   - Parsing algorithms

2. **Semantic Analysis**
   - Named entity recognition
   - Semantic role labeling
   - Coreference resolution
   - Relation extraction

3. **Pragmatic Analysis**
   - Discourse analysis
   - Intent detection
   - Sentiment analysis

### Part C: Natural Language Generation (NLG)
1. **Text Generation**
   - Planning
   - Realization
   - Surface forms

2. **Neural Text Generation**
   - Sequence-to-sequence models
   - Attention mechanisms
   - Transformer models

### Part D: NLP Applications
1. **Machine Translation**
   - Statistical machine translation
   - Neural machine translation
   - Phrase-based and tree-based approaches

2. **Sentiment Analysis**
   - Opinion mining
   - Emotion detection
   - Aspect-based sentiment

3. **Information Extraction**
   - Named entity recognition
   - Relation extraction
   - Event extraction

### Part E: Nepali NLP Challenges
1. **Language-Specific Issues**
   - Complex morphology
   - Agglutination
   - Free word order
   - Script issues (Devanagari)

2. **Resource Scarcity**
   - Limited annotated data
   - Few pre-trained models
   - Domain-specific challenges

3. **Nepali-Specific Tasks**
   - Devanagari script processing
   - Nepali stemming/lemmatization
   - Nepali sentiment analysis
   - Nepali machine translation

## Practical Exercises

### Exercise 1: Text Preprocessing Pipeline
**Objective**: Build basic NLP preprocessing
```python
import re
from collections import Counter

class TextPreprocessor:
    def __init__(self):
        self.stop_words = set()
    
    def tokenize(self, text):
        # Split text into tokens
        pass
    
    def remove_stop_words(self, tokens):
        # Remove common words
        pass
    
    def normalize(self, text):
        # Lowercase, remove punctuation, etc.
        pass
    
    def preprocess(self, text):
        # Full pipeline
        pass
```

### Exercise 2: Text Classification
**Objective**: Classify documents into categories
- Dataset: Movie reviews, news articles, or similar
- Features:
  - Bag-of-words
  - TF-IDF
  - Word embeddings
- Classifiers:
  - Naive Bayes
  - Logistic Regression
  - SVM
- Evaluation:
  - Accuracy, precision, recall
  - Confusion matrix
  - ROC-AUC

### Exercise 3: Sentiment Analysis
**Objective**: Analyze sentiment in text
- Dataset: Movie/product reviews
- Methods:
  - Lexicon-based approach
  - Machine learning classifier
  - Neural network
- Features:
  - Word polarity scores
  - Contextual features
  - Linguistic features
- Output:
  - Sentiment labels (positive/negative/neutral)
  - Confidence scores

### Exercise 4: Named Entity Recognition (NER)
**Objective**: Identify named entities in text
- Entities: Person, Location, Organization, Date, etc.
- Approaches:
  - Rule-based
  - Machine learning
  - Deep learning
- Implementation:
  - Define entity patterns
  - Train classifier
  - Evaluate on test set

### Exercise 5: Part-of-Speech Tagging
**Objective**: Tag words with grammatical roles
- Tags: Noun, Verb, Adjective, etc.
- Methods:
  - Rule-based
  - Hidden Markov Model
  - Conditional Random Fields
- Implement:
  - Tag set definition
  - Tagger training
  - Accuracy evaluation

### Exercise 6: Word Embeddings
**Objective**: Learn distributed word representations
- Methods:
  - Word2Vec (Skip-gram, CBOW)
  - GloVe
  - FastText
- Implementation:
  - Train on corpus
  - Analyze similar words
  - Visualize embeddings
- Applications:
  - Semantic similarity
  - Analogy solving
  - Dimensionality reduction

### Exercise 7: Machine Translation (English-Nepali)
**Objective**: Simple translation system
- Approaches:
  - Phrase-based (rule-based)
  - Statistical machine translation
  - Neural machine translation
- Implementation:
  - Word alignment
  - Phrase tables
  - Translation model
- Evaluation:
  - BLEU score
  - Manual evaluation
  - Error analysis

### Exercise 8: Nepali Text Processing
**Objective**: Handle Nepali language challenges
- Components:
  - Devanagari script tokenization
  - Nepali stop words removal
  - Nepali stemming/lemmatization
- Challenges:
  - Agglutination handling
  - Complex inflections
  - Script normalization
- Application:
  - Nepali document classification
  - Nepali sentiment analysis

### Exercise 9: Chatbot Development
**Objective**: Build simple conversational agent
- Components:
  - Intent classification
  - Entity extraction
  - Response generation
  - Dialog management
- Implementation:
  - Rule-based patterns
  - Machine learning classification
  - Template responses
  - Learning from interactions

### Exercise 10: Nepali NLP Application
**Objective**: Develop NLP system for Nepali
- Applications:
  - Nepali sentiment analysis
  - Nepali news categorization
  - Nepali language detection
  - Nepali summarization
- Implementation:
  - Data collection/preprocessing
  - Model training
  - Evaluation
  - Error analysis

## Learning Outcomes
By the end of this lab, you should be able to:
- Understand NLP pipeline and components
- Implement text preprocessing
- Build text classification systems
- Perform sentiment analysis
- Extract named entities
- Handle Nepali language specifics
- Apply NLP to real problems

## Resources
- Russell & Norvig: AI (Chapter 22-23)
- NLP slides: Unit_10_Natural_Language_Processing.md
- NLTK library documentation
- Spacy for NLP
- Nepali NLP resources and datasets
- Unicode and Devanagari script documentation

## Lab Report Requirements
Submit:
1. Text preprocessing pipeline implementation
2. Document classification system
3. Sentiment analysis application
4. Named entity recognition
5. Part-of-speech tagger
6. Word embeddings analysis
7. Machine translation system
8. Nepali language processing implementation
9. Chatbot system
10. Complete Nepali NLP application with:
    - Data preprocessing
    - Model implementation
    - Evaluation results
    - Error analysis
11. Code documentation and visualizations
