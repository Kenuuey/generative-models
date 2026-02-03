# Car Purchase Prediction — MLP Project 🚗🧠

## 📌 Project Overview
This project introduces **feedforward neural networks (MLP)** and their application to predicting car purchase decisions.  
You will implement your own MLP from scratch, experiment with different activation functions, optimization algorithms, and evaluate performance on a real-world dataset.

---

## 🎯 Goals
- Understand the basics of neural networks and MLP architecture  
- Implement forward and backward propagation manually  
- Apply gradient-based optimization (SGD and Adam)  
- Explore the impact of different activation functions: sigmoid, ReLU, cosine  
- Compare custom MLP with sklearn’s `MLPClassifier` and high-level frameworks (PyTorch/Keras/TensorFlow)  
- Evaluate models using the **Gini score**

---

## 📂 Dataset
- Source: "Don'tGetKicked" car purchase dataset  
- Task: Predict whether a customer will buy a car based on features such as demographics, vehicle info, and purchase history  
- Split dataset by `PurchDate`:  
  - 33% earliest dates → training set  
  - 33% middle dates → validation set  
  - 33% latest dates → test set  

---

## ⚙️ Tasks
1. **Data Preparation**  
   - Encode categorical variables (`LabelEncoder` or `OneHotEncoder`)  
   - Handle unseen categories in validation/test sets  

2. **MLP Implementation**  
   - Create an MLP class with 1 hidden layer  
   - Implement `fit`, `predict_proba`, and `predict` methods  
   - Support configurable hidden layer size and activation function  

3. **Training Loop**  
   - Forward pass, compute loss (Binary Cross Entropy)  
   - Backpropagation, compute gradients, and update parameters  
   - Experiment with batch size, learning rate, and optimizers  

4. **Evaluation**  
   - Compare validation Gini scores for different activation functions and optimizers  
   - Compare custom MLP with sklearn’s `MLPClassifier` and high-level frameworks  

---

## 🛠 Tech Stack
- Python 3  
- NumPy, Pandas  
- Scikit-learn  
- Optional: PyTorch, Keras, TensorFlow  
- Google Colab for GPU acceleration  

---

## 🏆 Bonus
- Implement **Adam optimizer** manually for training the MLP  
- Experiment with alternative activation functions  

---

## 📈 Expected Outcomes
- Achieve at least **0.15 Gini score** on validation data with custom MLP  
- Observe the impact of activation functions and optimizers on model performance  
- Compare results between manual implementation and high-level frameworks  

