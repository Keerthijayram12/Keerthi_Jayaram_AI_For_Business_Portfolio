# Applied AI for Business — Learning Portfolio

**Keerthi Jayaram** · CIS 5523 · Southwest Baptist University · Fall 2026

This portfolio brings together machine learning coursework and practical examples of data preparation, supervised learning, model evaluation, dimensionality reduction, neural networks and natural language processing. My professional interest is applying these techniques to reliable AI systems and backend development.

## Projects

| Project | Chapter | Focus | Portfolio artifact |
|---|---:|---|---|
| 1 | 1 | Week 1 machine learning project: California housing and model evaluation | [Submitted Word document](Project_1_Machine_Learning_Review.docx) |
| 2 | 3 | Handwritten digit classification | [Classification notebook](Project_2_Classification.ipynb) |
| 3 | 5 | Support vector machines and wine classification | [SVM notebook](Project_3_Support_Vector_Machines.ipynb) |
| 4 | 6 | Decision trees and ensemble voting on the moons dataset | [Decision trees notebook](Project_4_Decision_Trees.ipynb) |
| 5 | 8 | PCA and t-SNE on MNIST | [Dimensionality reduction notebook](Project_5_Dimensionality_Reduction.ipynb) |
| 6 | 10 | Keras multilayer perceptron on MNIST | [ANN notebook](Project_6_Artificial_Neural_Networks.ipynb) |
| 7 | 16 | SMS spam detection using text preprocessing, Bag-of-Words and a neural network | [NLP notebook](Project_7_Natural_Language_Processing.ipynb) |

**Portfolio provenance:** This portfolio contains the seven previous course projects, including the original submitted Week 1 document and the latest supplied Chapter 3 and Chapter 8 notebooks. The Week 1 document is internally titled Chapter 2 End to End Machine Learning Project Evidence, although the final portfolio instructions list Project 1 under Chapter 1. The submitted document is retained unchanged. The Chapter 3 and Chapter 8 notebooks contain saved Colab outputs, even though their execution counters are blank. No substitute exercises are included.

## Project highlights

- **Support vector machines:** The tuned wine classifier achieved 97.78% held-out accuracy; feature scaling and cross-validation helped choose the model.
- **Classification:** The MNIST number-3 binary classifier reports 95.83% accuracy, 91.11% precision, 65.54% recall, 76.24% F1 and 95.99% ROC-AUC. These saved results illustrate why overall accuracy alone can mask missed positive cases.
- **NLP:** The SMS spam classifier achieved 98.72% test accuracy, 99.13% spam precision and 90.48% spam recall. Its limitations matter because misclassifying a legitimate message and missing spam have different practical consequences.

## Reflection

One of my biggest takeaways from this course is that a successful machine learning project requires more than selecting a complicated algorithm. The quality of the data, how it is represented and the way the model is evaluated can make a significant difference. I now understand why training and testing must be separated, why preprocessing belongs inside a reproducible workflow and why accuracy alone is not enough to judge every classification problem. The SVM exercise illustrates the importance of scaling, while decision trees demonstrate how model complexity can affect generalization.

The dimensionality reduction project shows the trade-off between retaining useful information and reducing computational cost. Neural networks introduced me to the relationship between model architecture, training and validation. The NLP project is particularly relevant to my professional interest in conversational AI and travel planning. Converting natural-language messages into numerical features and examining false positives and false negatives helps me think about how a real application should be tested. For example, in a travel assistant, a response that misinterprets an important user constraint may have a greater impact than a minor wording mistake.

Moving forward, I plan to apply these concepts to backend and AI engineering, especially by building representative test datasets, improving evaluation workflows and using evidence to investigate failures. I also want to strengthen my understanding of how trained models are deployed, monitored and maintained. This portfolio gives me a foundation for that next stage of learning and reminds me to prioritize reliability, transparency and responsible use of data.

## AI application statement

I used ChatGPT to assist with notebook preparation, Python code, troubleshooting, explanations of machine learning concepts, visualizations, and organization of the final portfolio. AI also helped organize the seven original coursework artifacts, verify the saved outputs and draft this reflection. The numerical results highlighted here are drawn from saved notebook outputs, not estimated performance on unseen data. I acknowledge the assistance rather than presenting AI-generated material as entirely independent work. Before submitting, I will review the artifacts, and ensure that the shared material is appropriate for public access.

## How to explore the portfolio

Open any `.ipynb` file in GitHub to inspect saved results, or upload it to Google Colab and run the cells from top to bottom. Some notebooks require downloading datasets and installing dependencies. The NLP interface requires a connected runtime. Original textbook adaptations and dataset references remain credited inside the notebooks.
