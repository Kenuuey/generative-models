# Unsupervised Learning — Dimensionality Reduction Project

📌 **Project Overview**  
This project introduces **unsupervised learning** with a focus on **dimensionality reduction**.  
You will learn how to reduce high-dimensional data into lower dimensions while preserving meaningful structure, explore linear and nonlinear methods, and apply them to real datasets like MNIST, book recommendations, and video backgrounds.

---

🎯 **Goals**

- Understand the **curse of dimensionality** and its impact on models  
- Explore linear dimensionality reduction methods: **PCA, SVD, Randomized-SVD, NMF**  
- Explore nonlinear dimensionality reduction: **t-SNE, UMAP, Locally Linear Embedding (LLE)**  
- Apply dimensionality reduction to:
  - Classification with sparse features (Book Recommendation dataset)  
  - Visualization of handwritten digits (MNIST)  
  - Image compression  
  - Background detection in videos  
- Compare models based on performance, computation time, and explained variance  

---

📂 **Datasets**

- **Book Recommendation Dataset** — user-book ratings for age prediction  
  - [Ratings.csv](https://www.kaggle.com/datasets/arashnic/book-recommendation-dataset)  
  - [Users.csv](https://www.kaggle.com/datasets/arashnic/book-recommendation-dataset)  
- **MNIST** — handwritten digits (vectorized for dimensionality reduction)  
  - [Download MNIST](http://yann.lecun.com/exdb/mnist/)  
- **Background Models Challenge Video** — street camera video for background detection  
  - [BMC Dataset](http://backgroundmodelschallenge.eu/)  

---

🧠 **Concepts Covered**

- Curse of dimensionality and its effects  
- Linear decomposition methods: SVD, PCA, NMF  
- Nonlinear manifold learning: t-SNE, UMAP, LLE  
- Sparse matrix representations for high-dimensional data  
- Image compression and low-rank approximations  
- Visualization techniques for high-dimensional data  

---

⚙️ **Tasks**

**Exploration & Questions**  
- Identify which models are affected by the curse of dimensionality  
- Compare PCA vs SVD, NMF vs SVD  
- Explain the structure of Locally Linear Embedding (LLE)  

**Dimensionality Reduction with Sparse Features**  
- Build user-book interaction matrix  
- Split dataset into train/validation/test sets  
- Train **linear and random forest models** on original and reduced features  
- Apply **PCA and UMAP** and evaluate fitting time and performance  

**Visualization of MNIST Digits**  
- Transform image vectors into 2D space using PCA, SVD, t-SNE, UMAP, LLE  
- Compare separation of classes and model effectiveness  

**Image Compression**  
- Apply SVD to grayscale images  
- Vary rank and reconstruct images  
- Plot singular value spectrum and explained variance  

**Background Detection in Video**  
- Load video and represent as matrix  
- Apply low-rank SVD approximation  
- Reconstruct background and analyze optimal rank  

**Submission**  
- Save one of your dimensionality reduction models  
- Ensure it can compress a new sample for evaluation  

**Bonus**  
- Compress face expression data and explore transformations (sad ↔ happy)  

---

🛠 **Tech Stack**

- Python 3  
- NumPy & Pandas  
- scikit-learn (PCA, SVD, NMF)  
- UMAP-learn  
- Matplotlib / Seaborn  
- OpenCV2 (for video processing)  

---

