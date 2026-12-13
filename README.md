# 🧠 Modern Neural Network Architectures Course

A comprehensive course on modern neural network architectures, covering the evolution from classical CNNs to advanced Transformers, diffusion models, and state-of-the-art generative AI.

## 📚 Course Lectures

### [📖 Lecture 0: Introduction](./0/)
Welcome to the Modern Neural Network Architectures course! This introductory lecture provides an overview of the course structure, expectations, and resources.

### [🧠 Lecture 1: Convolutional Neural Networks](./1/)
This lecture explores the evolution of convolutional neural networks from the pioneering LeNet (1990) to the state-of-the-art EfficientNet (2019). We'll dive deep into the architectural innovations, design principles, and breakthroughs that shaped modern CNN development over three decades.

### [🔄 Lecture 2: Transformers Basic](./2/)
This lecture introduces the revolutionary Transformer architecture that has transformed the field of natural language processing and beyond. We'll explore tokenization, Byte Pair Encoding (BPE), positional encoding, and dive deep into the architecture of Transformers, BERT, and GPT models, including parameter scaling discussions.

### [🚀 Lecture 3: Transformers Advanced](./3/)
This lecture explores advanced concepts in modern Transformer architectures and how they drive today's large language models. We'll cover Scaling Laws, inference optimization techniques (KV-cache, speculative decoding), architectural innovations (GQA/MQA, sliding-window, sparse attention, Mixture of Experts), and parameter-efficient fine-tuning methods like LoRA.

### [🎨 Lecture 4: Generative Computer Vision Basic](./4/)
This lecture explores the fundamental theory of generative models and their classification based on density approximation approaches. We'll examine how generative models are categorized into three main types: those that compute density directly (ARMs), those that approximate it using ELBO (VAE, Diffusion Models), and those that don't rely on density estimation (GANs). The lecture covers ARMs (Pixel CNN), GANs (including WGAN and Earth Mover's Distance), and VAEs (Bayesian Framework, ELBO, Reparameterization Trick).

### [🌊 Lecture 5: Diffusion Models](./5/)
This lecture explores diffusion models — one of the most powerful approaches to generative modeling in modern computer vision. We'll dive deep into the theoretical foundations of diffusion processes, covering model training procedures, the Diffusion Transformer (DiT) architecture, and applications in video generation.

### [🔗 Lecture 6: Multimodal Architecture](./6/)
This lecture explores multimodal neural network architectures that can process and understand both visual and textual information simultaneously. We'll dive deep into CLIP (Contrastive Language-Image Pre-training) and BLIP (Bootstrapping Language-Image Pre-training) models, covering their architectures, training procedures, and applications in image-text retrieval, zero-shot classification, image captioning, and visual question answering.

### [🎯 Lecture 7: Efficient Deep Learning — Quantization, Pruning & Distillation](./7/)
This lecture explores essential model compression and optimization techniques for deploying large neural networks efficiently. We'll cover Quantization (number formats FP32/FP16/INT8, linear quantization, PTQ vs QAT, AWQ/GPTQ/GGUF), Pruning (magnitude pruning, iterative pruning), Knowledge Distillation (teacher-student frameworks, feature-based and relation-based distillation), and Mixed Precision Training (FP16 with FP32 master weights, 30–50% VRAM savings). These techniques are critical for deploying LLMs on limited resources, reducing inference costs, and working with mobile and edge devices.

---

## 🔗 Main Course Resources
- **📁 Google Drive:** [For Homework](https://drive.google.com/drive/folders/11te9R9Wwx58D4VAjEQ5IdL0lmaTxpuX2?usp=sharing)
- **📊 Assignment Tracker:** [Homework Progress Table](https://docs.google.com/spreadsheets/d/1pc_zJbCpdEBaWPRkKPSP1UM-KCUeqMoUo9EPHxbbfE8/edit?usp=sharing)

## 📝 Exam Questions

[Google Drive Document](https://docs.google.com/document/d/1dplSEI0buxK7vDD1hLSEURBMh7kS2FLxuRRLR28Ev4I/edit?usp=sharing)

1. Свертка в нейронных сетях: определение, математический смысл, основные параметры (stride, padding, dilation, kernel size), роль feature extraction. Pooling. Transpose Convolution.
2. Архитектуры CNN: LeNet, AlexNet, VGG-16, GoogleNet, Inception, Inception v2, ResNet, MobileNet, EfficientNet — их ключевые свойства, отличия, эволюция идей.
3. Byte Pair Encoding (BPE) и Positional Encoding.
4. Архитектура трансформера: ключевые блоки, идея attention, self-attention, multi-head self-attention, feed-forward layers.
5. GPT-модели: архитектура, masked self-attention, механизмы семплинга (Top-P, Top-K, Temperature).
6. Scaling Laws для LLM: основные выводы, что именно масштабировали, какие следствия для практики.
7. K-value cache и speculative decoding: зачем нужны, для чего используются, особенности.
8. Разновидности self-attention: Grouped Query Attention (GQA), Multi Query Attention (MQA), Sliding Window attention, Sparse Attention, Mixture of Experts (MoE), Multi-Head Latent Attention (MLA).
9. Дообучение моделей c помощью LoRa: как работает, инициализация, когда стоит использовать.
10. Авторегрессионные модели: как работают, принцип предсказания следующего токена, особенности генерации.
11. GAN-архитектура: основной принцип, состязательное обучение, проблема likelihood; ключевые проблемы GAN: mode collapse, неустойчивая сходимость, vanishing gradients.
12. Wasserstein GAN: Wasserstein distance, W-loss, процесс обучения.
13. VAE: ELBO, reparameterization trick, структура энкодера/декодера, особенности тренировки.
14. Диффузионные модели: архитектура, процесс прямой и обратной диффузии, обучение и инференс, ключевые особенности.
15. DIT, Stable Diffusion 1.5 / 2.1 / XL: архитектуры, различия, сильные и слабые стороны, основные принципы улучшений.
16. Fine-tuning в диффузии: LoRA для диффузии, IP-Adapter, ControlNet — как работают, зачем применяются.
17. CLIP: архитектура, обучение, свойства, применение.
18. BLIP / BLIP-2 / BLIP-Instruct: архитектура, как работает vision-language обучение, отличия между версиями.
19. Grounding DINO, YOLO-World, SAM: ключевые идеи, архитектуры, сферы применения.
20. Linear Quantization: как работает, способы применения, особенности хранения параметров, борьба с outliers.
21. Palettization: как работает, сценарии применения, плюсы и минусы.
22. Pruning: что это такое, алгоритмы.
23. Knowledge Distillation: что это, способы применения, преимущества, основные схемы teacher–student.
24. Mixed Precision: что это, зачем используется, особенности FP16/BF16, влияние на скорость и память.

---

*Navigate through the lectures using the links above to access course materials, practice notebooks, and homework assignments.*