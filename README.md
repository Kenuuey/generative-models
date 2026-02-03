# Generative Models 🎨

## 📌 Project Overview
This project explores **generative models in machine learning**, focusing on **Variational AutoEncoders (VAE)** and **Generative Adversarial Networks (GAN)**.  
You will learn how to model the underlying data distribution and generate new realistic samples, using the **MNIST dataset** for handwritten digit generation.

---

## 📂 Contents
1. **Discriminative vs Generative Models**  
2. **Variational AutoEncoder (VAE)**  
3. **Generative Adversarial Network (GAN)**  
4. **Gradient Reversal Layer**  
5. **Supervised Generative Models**  

---

## 🎯 Goals
- Understand the difference between **discriminative** and **generative** models  
- Implement **VAE** and **GAN** architectures  
- Explore and visualize the **latent space**  
- Train supervised variants of generative models  
- Learn how to control generated outputs with latent variables  
- Understand ELBO loss for VAE and adversarial losses for GAN  

---

## ⚙️ Instructions
- Use **Python 3**  
- Recommended: **Jupyter Notebook** or **Google Colab** for GPU support  
- Organize notebooks clearly; store datasets in a `data/` subfolder  
- Evaluation is **human-based**  

---

## 🧠 Key Concepts

### Discriminative vs Generative Models
- **Discriminative models** → Learn \(P(y|x)\), classify or predict  
- **Generative models** → Learn \(P(x)\) or \(P(x, y)\), generate realistic samples  
- Introduce a **latent variable** \(z\) to capture underlying factors  

### Variational AutoEncoder (VAE)
- Compress input data to **latent vector** \(z\) and reconstruct input  
- Latent space is **probabilistic**: \(z \sim N(\mu, \sigma)\)  
- Use **ELBO loss** for training → balances reconstruction and latent distribution  
- Tasks:  
  - Train VAE on MNIST  
  - Visualize latent space colored by digits  
  - Generate a 15x15 grid of digits from latent space  

### Generative Adversarial Network (GAN)
- **Generator (G)** → generates fake data from random noise  
- **Discriminator (D)** → distinguishes real vs fake data  
- Train **adversarially**: G improves to fool D, D improves to detect fakes  
- Tasks:  
  - Implement Generator and Discriminator  
  - Train GAN on MNIST  
  - Visualize 15x15 grid of generated digits  
  - Track generator and discriminator losses  

### Gradient Reversal Layer
- Combine generator and discriminator training in **single backward pass**  
- Helps stabilize GAN training and achieve similar quality  

### Supervised Generative Models
- Conditional generation of digits based on labels  
- Tasks:  
  - Supervised VAE with latent vector + label  
  - Supervised GAN to control generated digit  
  - Visualize generated digits for all classes  

---

## 📂 Tasks

### VAE Tasks
- Train VAE with 2D latent vector  
- Plot latent space for each digit  
- Generate 15x15 mesh of digits  

### Supervised VAE Tasks
- Train 1D latent VAE with labels as decoder input  
- Generate 15x10 grid of digits  

### GAN Tasks
- Implement Generator and Discriminator  
- Train GAN on MNIST  
- Plot generator & discriminator loss curves  
- Generate 15x15 digit grid  

### Gradient Reversal Tasks
- Explain concept  
- Implement single-step backward with gradient reversal  

### Supervised GAN Tasks
- Modify GAN for conditional generation  
- Visualize 10 digits for same latent input  

---

## 🎁 Bonus Part
- Explore **diffusion models** and implement a simple version on MNIST  

---

## 📚 References
- MNIST dataset: [http://yann.lecun.com/exdb/mnist/](http://yann.lecun.com/exdb/mnist/)  
- VAE paper: Kingma & Welling, 2013  
- GAN paper: Goodfellow et al., 2014  

---

## 💡 Feedback
Please leave feedback to help improve the project experience.
