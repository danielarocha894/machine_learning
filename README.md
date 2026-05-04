🇩🇪 A1 Deutsch Helper – Intelligent German Learning Tool using NLP and Deep Learning
🎯 Project Goal
Learning German as a beginner is extremely challenging — especially when it comes to mastering grammatical gender:

der, die, das — three articles for nouns that seem random and confusing to learners.
There is no universal rule, and guessing often leads to mistakes.

To address this, we use a dataset containing over 1 million German words and sentences to train a model that learns the correct article usage based on context and linguistic patterns.

We are building an intelligent assistant that can:

✅ Predict the correct article
✅ Provide real-time article correction
This allows beginners to learn through active feedback with memorization.

📘 1. Neural Networks (06_NeuralNetworks.pdf) – Main resource This file explains how neural networks work — the core of Deep Learning. It covers how the model learns from input data (like German sentences), detects patterns (like grammar structure), and gives outputs (like corrections or suggestions). This is exactly what we need for real-time grammar feedback and intelligent sentence correction in the app.

📗 2. Supervised & Unsupervised Learning (01_Supervised_UnSupervised_Learning.pdf) – Basic foundation This material helps us understand the difference between learning with labeled data (like “correct” or “incorrect” sentences) vs. discovering patterns in unlabeled data (like grouping similar mistakes). It gives the foundation to train and evaluate models properly.

📙 3. Machine Learning Process (03_ML_Process.pdf) – Practical guidance This one walks us through the ML pipeline: defining the problem, collecting data, preprocessing, model training, evaluation, and deployment. It’s super helpful to structure the Deutsch Helper project from start to finish.

📘 4. BERT (10_AttentionIsAllYouNeed.pdf.pdf) – Improve the accuracy of dataset Self-Attention**: The model learns which words in a sentence are most relevant to predicting the correct article. Positional Encoding: Word order in German matters. Transformers use positional vectors so the model understands whether a word appears before or after a noun — critical for article placement.
