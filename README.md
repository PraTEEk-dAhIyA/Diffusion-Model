# 🧠 Diffusion Model from Scratch

A deep learning project implementing a **Denoising Diffusion Probabilistic Model (DDPM)** from scratch using **PyTorch**.
This repository demonstrates how diffusion-based generative models work — starting from Gaussian noise and progressively denoising it to generate realistic images.

---
## 🧩 Architecture Overview

Diffusion models work in two main phases:

1. **Forward Diffusion (Noise Addition):**
   Gradually adds Gaussian noise to input data over `T` steps, making it indistinguishable from pure noise.

   [
   q(x_t | x_{t-1}) = \mathcal{N}(\sqrt{1 - \beta_t} x_{t-1}, \beta_t I)
   ]

2. **Reverse Diffusion (Denoising Process):**
   The model learns to reverse this process by predicting the noise component at each timestep.

   [
   p_\theta(x_{t-1} | x_t) = \mathcal{N}(\mu_\theta(x_t, t), \Sigma_\theta(x_t, t))
   ]

---

## Special thanks

Special thanks to the following repositories:

1. https://github.com/CompVis/stable-diffusion/
1. https://github.com/divamgupta/stable-diffusion-tensorflow
1. https://github.com/kjsman/stable-diffusion-pytorch
1. https://github.com/huggingface/diffusers/
1. https://github.com/hkproj/pytorch-stable-diffusion/blob/
