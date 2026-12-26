# Deep Learning --- 2,000 Question Bank

## Overview

This repository contains a structured **2,000-question assessment bank**
aligned with the *Deep Learning with Python, TensorFlow and Keras*
masterclass.

The question bank is designed for self-assessment, classroom practice,
revision, technical interviews and instructor-led evaluation. It covers
foundational concepts through practical deep-learning workflows, model
evaluation, cross-validation and applied projects.

## Learning Coverage

The bank is organized across 21 curriculum areas:

1.  Foundations of Deep Learning
2.  Problem Framing and Data
3.  Python and NumPy
4.  TensorFlow
5.  Keras
6.  Neural-Network Mathematics
7.  Optimization and Backpropagation
8.  Training and Regularization
9.  Evaluation and Cross-Validation
10. CNNs and Computer Vision
11. Sequences and Recurrent Networks
12. Autoencoders and Generative Models
13. NLP and Embeddings
14. Attention and Transformers
15. Advanced Architectures
16. Production and MLOps
17. Applied Deep-Learning Projects
18. Cross-Validation and Experiment Design
19. Security and Intrusion Detection
20. ECG and Time-Series Practice
21. Stock and Forecasting Practice

## Question Bank Structure

-   **Total questions:** 2,000
-   **Question format:** Multiple choice
-   **Options:** Four choices per question
-   **Difficulty:** Beginner, Intermediate and Advanced
-   **Answer key:** Included
-   **Explanations:** Included for every question
-   **Question styles:** Definitions, concept identification, practical
    applications, scenarios, best practices, comparisons, diagnostics
    and engineering workflows

Questions are grouped by curriculum area and tagged with their primary
topic. The bank is intended to test both conceptual understanding and
practical decision-making.

## Interactive Evaluator

The project includes a browser-based evaluator implemented as a
standalone HTML page.

### Evaluator capabilities

-   Select a curriculum area or use the complete question bank.
-   Filter by difficulty.
-   Create randomized quizzes of different lengths.
-   Check answers and receive immediate feedback.
-   View the correct answer and its explanation.
-   Receive a final score and percentage.
-   Review correct, incorrect and unanswered questions.
-   Export an individual quiz's evaluation results as a CSV report.

### Running the evaluator

Open `Deep_Learning_2000_Question_Evaluator.html` in a modern browser
such as Firefox or Chrome.

The evaluator runs locally in the browser. It does not require a web
server, account, database or external service.

## Project Files

  ----------------------------------------------------------------------------------
  File                                           Description
  ---------------------------------------------- -----------------------------------
  `Deep_Learning_2000_Question_Evaluator.html`   Standalone browser-based quiz and
                                                 evaluation interface

  `Deep_Learning_2000_Question_Bank.xlsx`        Spreadsheet version with filters,
                                                 answers and explanations

  `deep_learning_2000_questions.csv`             CSV representation of all questions

  `deep_learning_2000_questions.json`            Structured JSON representation for
                                                 programmatic use

  `README.md`                                    Project documentation
  ----------------------------------------------------------------------------------

## Question Data Schema

The CSV and JSON records contain the following fields:

  Field                Description
  -------------------- ------------------------------------
  `id`                 Unique question identifier
  `module`             Curriculum area
  `topic`              Main concept assessed
  `type`               Question style
  `question`           Question text
  `A`, `B`, `C`, `D`   Four answer options
  `answer`             Correct option letter
  `correct_answer`     Correct answer text
  `explanation`        Explanation supporting the answer
  `difficulty`         Beginner, Intermediate or Advanced

## Suggested Assessment Approach

A useful learning progression is:

1.  Begin with short quizzes in individual curriculum areas.
2.  Review explanations for incorrect or uncertain answers.
3.  Repeat quizzes with randomized questions to reinforce retention.
4.  Move to mixed-topic assessments after completing the individual
    areas.
5.  Use advanced questions to test architecture, debugging, evaluation
    and deployment decisions.
6.  Record scores over time to identify topics that need further study.

For instructor-led use, distribute a student copy of the spreadsheet
with the answer fields hidden. Keep the answer key available to
instructors or evaluators.

## Technical Scope

The assessment content includes topics and examples involving:

-   Python, NumPy, TensorFlow and Keras
-   Tensors, automatic differentiation and GPU execution
-   Neural-network layers, activations, loss functions and optimizers
-   Backpropagation and gradient-based learning
-   Regularization, callbacks and hyperparameter tuning
-   CNNs, object detection and computer vision
-   RNNs, LSTMs and GRUs
-   Autoencoders and generative learning
-   NLP, embeddings, attention and transformers
-   Model evaluation, metrics and cross-validation
-   Data leakage, group-aware validation and time-series evaluation
-   Model packaging, deployment, monitoring and reproducibility

Applied scenarios include news-topic classification, face detection,
California Housing regression, network intrusion detection, ECG
classification, stock-direction experiments and hyperparameter
optimization.

## Responsible Use and Limitations

This is an educational question bank, not an official certification
examination or a guarantee of professional competence. Review the
questions and answer explanations before using them in high-stakes
assessments.

Some applied examples use sensitive or consequential domains:

-   **Face detection:** The educational exercise concerns locating faces
    and bounding boxes, not identifying individuals.
-   **ECG classification:** Example labels and models are educational.
    They are not clinically validated and must not be used for diagnosis
    or treatment decisions.
-   **Intrusion detection:** Dataset performance does not by itself
    establish production security effectiveness.
-   **Stock forecasting:** Historical experiments are research exercises
    and do not guarantee future returns or constitute investment
    recommendations.

Always validate models and assessment material against the requirements
of the intended real-world use.

## Version

**Question bank edition:** 2,000 questions\
**Related course:** Deep Learning with Python, TensorFlow and Keras\
**Coverage:** Foundational, intermediate, advanced and applied
implementation topics
