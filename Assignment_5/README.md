# Assignment 5

## Question 1: Implementation of Search Algorithms

### Aim
To implement and understand different search algorithms used in Artificial Intelligence for decision-making and problem-solving.

### Algorithms Implemented
1. **Minimax Algorithm:** Used to find the optimal move in a two-player game by considering the possible moves of both players.
2. **Alpha-Beta Pruning:** An optimization of Minimax that reduces the number of nodes evaluated by eliminating unnecessary branches.
3. **Heuristic Alpha-Beta Pruning:** Uses heuristic evaluation to estimate the quality of game states and improve decision-making.
4. **Monte Carlo Tree Search (MCTS):** Uses repeated simulations to evaluate possible moves and select a promising action.

### Tools Used
- Python
- Google Colab

### Result
Successfully implemented the four search algorithms and explored their working in decision-making problems.

### Conclusion
The experiment demonstrated different search techniques used in AI and showed how pruning and heuristic evaluation can improve search efficiency.

---

## Question 2: AI-Based Travel Planner

### Aim
To design an AI-based Travel Planner that reuses existing knowledge bases related to tourist places, food recommendations, personalized tour plans, and cost assessment.

### Tools Used
- Python
- Google Colab
- Knowledge Base (sample travel information)

### Implementation
A travel planner was developed using a knowledge base containing tourist attractions and food recommendations.

The system:
- Accepts the user's travel preferences, destination, budget, and number of days.
- Recommends tourist places based on the selected interests.
- Suggests food options.
- Creates a personalized travel itinerary.
- Estimates the overall travel and food expenses.

### Result
Successfully developed a basic AI-based Travel Planner that generates personalized travel recommendations and estimated costs based on user preferences.

### Conclusion
The experiment demonstrated how existing knowledge bases can be reused to build a personalized travel planning system.

---

## Question 3: Knowledge Graphs and Ontology Tools

### Aim
To understand Knowledge Graphs, explore ontology development tools, and create a Knowledge Graph using Python.

### Tools Used
- Protégé – Ontology development
- RDFLib – Knowledge Graph creation
- SPARQL – Querying graph data
- OWL-RL – Knowledge inference
- NetworkX – Graph visualization
- Python

### Implementation
A university-based Knowledge Graph was created using RDFLib.

It contains the following entities:
- Person
- Student
- GraduateStudent
- Instructor
- Course

Relationships were defined between classes and individuals. OWL-RL was used to infer additional knowledge, and SPARQL queries were executed to retrieve information.

NetworkX was used to visualize the class hierarchy and individual relationships. The Knowledge Graph was saved in Turtle format as `university_knowledge_graph.ttl`.

### Result
- Successfully created a university Knowledge Graph.
- Defined classes, individuals, and relationships.
- Performed SPARQL queries.
- Inferred that GraduateStudent is a subclass of Student.
- Visualized the Knowledge Graph.
- Exported the graph in Turtle format.

### Conclusion
The experiment demonstrated how Knowledge Graphs represent connected information and how ontology tools, queries, and inference can be used to organize and retrieve knowledge.

---

## Question 4: Bayesian Networks

### Aim
To explore tools for modelling, problem representation, and inference using Bayesian Networks and implement an example.

### Tools Used
- Python
- Google Colab
- pgmpy
- NetworkX
- Matplotlib

### Implementation
A Bayesian Network was developed for predicting student examination performance.

The model contains four variables:
- Study Hours
- Attendance
- Previous Performance
- Exam Result

The first three variables influence the Exam Result. Conditional Probability Tables (CPTs) were defined to represent the probabilities.

Variable Elimination was used to perform inference and calculate the probability of passing or failing under different conditions. NetworkX and Matplotlib were used to visualize the network.

### Result
- Successfully created a Bayesian Network.
- Defined the conditional probability tables.
- Verified the network structure.
- Performed inference using Variable Elimination.
- Obtained examination result probabilities for different scenarios.

### Conclusion
The experiment demonstrated how Bayesian Networks represent probabilistic relationships between variables and how inference can be used to predict outcomes under different conditions.

---

## Overall Conclusion

This assignment provided practical experience with different Artificial Intelligence concepts, including search algorithms, knowledge-based systems, Knowledge Graphs, ontology development, and probabilistic reasoning. The implementations demonstrated how these techniques can be applied to decision-making, personalized recommendations, knowledge representation, and prediction.
