Applied AI Solutions for Business and Technology

Sai Deepak Madhavaram


### Reflection


### What I learned across all modules
In this course I learned how a machine learning project moves from raw data to a working model, and how each model family handles problems differently. I started with a review of core ML ideas in Chapter 1, then built classifiers in Chapter 3 and learned that accuracy alone can be misleading, so I had to use precision, recall and confusion matrices. In Chapter 5 I saw how kernels and the C parameter change an SVM decision boundary, and in Chapter 6 I saw how Decision Trees are easy to interpret but overfit quickly if I do not limit their depth. Dimensionality Reduction in Chapter 8 showed me how PCA can shrink many features into a few while keeping most of the information. Finally, Chapter 10 (Artificial Neural Networks) and Chapter 16 (Natural Language Processing) showed me how layers, activation functions and text vectorization allow a model to learn from numeric data and from written language.

### Skills I developed
The biggest skill I built was data preprocessing, including cleaning data, handling missing values, scaling features and splitting data into training and test sets. I also got much better at model tuning, because I used cross-validation and hyperparameter search (for example, adjusting tree depth, SVM kernels and C values) instead of just accepting default settings. For visualization, I used Matplotlib to plot results, decision boundaries and explained variance so that I could actually see what a model was doing instead of only reading a score. I became more comfortable with NumPy, pandas and scikit-learn, and I learned to read error messages and fix problems like shape mismatches in my own code. I also improved at writing clear explanations in my notebooks so that someone else could follow my reasoning.

### How these projects prepare me for real-world ML tasks
Real business problems rarely come with clean data or a clear question, and these projects gave me practice with the full workflow from start to finish. For each project I had to frame the problem, prepare the data, pick a model, tune it, evaluate it with a metric that fits the goal, and explain the result in plain language. I also learned to compare a simple model with a more complex one and to justify the choice, which matters because in business an interpretable model like a Decision Tree is sometimes better than a more accurate one that nobody can explain. Working through seven different topics also showed me that no single algorithm works for everything, so I now feel more prepared to test several approaches before committing to one. These habits are what I expect to use in an internship, a job or a graduate program.

## AI Statement
I used Claude as a learning and debugging assistant while working on these projects, and I always ran and tested the code myself before using it. For code generation, I asked Claude to help me write starter code for things like a scikit-learn pipeline that scales the data before fitting an SVM, a loop that tests different max_depth values for a Decision Tree, and a basic Keras network for the neural network project. For debugging, Claude helped me fix errors such as a shape mismatch error when I passed a 1D array into a scikit-learn model, a problem where my SVM results were poor because I had not scaled the features, and an input shape error when building my neural network layers. Claude also clarified technical concepts for me, including the difference between precision and recall, why PCA needs scaled data and how to read the explained variance ratio, why a Decision Tree overfits, and how TF-IDF turns text into numbers for the NLP project. I did not just copy the answers, because I checked them against the textbook and course material and changed the code to fit my own datasets. The analysis, interpretation of results and conclusions in each notebook are my own work.

## Projects completed in this course
- Project 1 Chapter 1: Machine Learning Review
- Project 2 Chapter 3: Classification
- Project 3 Chapter 5: Support Vector Machines
- Project 4 Chapter 6: Decision Trees
- Project 5 Chapter 8: Dimensionality Reduction
- Project 6 Chapter 10: Artificial Neural Networks
- Project 7 Chapter 16: Natural Language Processing

## Link to the Project Notebooks
https://drive.google.com/drive/folders/1bBs0JPzszDzmQl5ABo8Shr9cf-nvwyAZ?usp=sharing
