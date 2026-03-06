# Cocoa Doctor: Build Your First Smart System 🍫🔬

Welcome to the **Cocoa Doctor** workshop! This repository contains all the resources you need to build, train, and test an AI model designed to detect cocoa pod diseases.

## 📅 Workshop Overview
- **Track:** Technology & Innovation
- **Lead Facilitator:** Joy Tari-Bagshaw
- **Time:** 11:00 AM – 11:45 AM

---

## 🚀 Getting Started

### 1. Prerequisites
- A laptop with a modern browser (Chrome preferred).
- Access to [Google Teachable Machine](https://teachablemachine.withgoogle.com/).

### 2. Workshop Outline
- **I. AI Beyond the Hype (10m):** Understanding AI, ML, and Deep Learning in the context of Smart Agriculture.
- **II. Live Demo (15m):** Training the "Cocoa Doctor" model using Teachable Machine.
- **III. Hands-on Activity (15m):** Students train their own classifiers using provided datasets.
- **IV. Wrap-up (5m):** Career paths and next steps in AI.

---

## 📂 Project Structure
- `dataset/`: Contains pre-labeled images for training and testing.
  - `healthy/`: Images of healthy cocoa pods.
  - `diseased/`: Images showing common cocoa diseases (e.g., Black Pod).
  - `test/`: New images to "stress test" your model.
- `docs/`: Supplementary materials.
  - `ROADMAP.md`: A step-by-step guide to continuing your AI journey.
- `index.html`: A premium web application interface for your trained model.

---

## ⚠️ Troubleshooting & Setup

> [!IMPORTANT]
> **Missing Images?** If the `dataset/` folders are empty, ensure you have downloaded and extracted `dataset.zip` into the root directory.
> 
> **Web App Setup:** To use `index.html`, you must export your model from Teachable Machine (Tensorflow.js format) and place the files (`model.json`, `metadata.json`, `weights.bin`) into a folder named `my_model/`.

---

## 🎓 Hands-on Task
1. Download the `dataset.zip` from the provided QR code/link.
2. Open [Teachable Machine](https://teachablemachine.withgoogle.com/train/image).
3. Create two classes: **Healthy** and **Diseased**.
4. Use the "Upload" method to add images from the corresponding folders.
5. Click **Train Model**.
6. Export and test your model with an image from the `test/` folder!

---

## 🌍 Why This Matters
AI in Africa is solving real-world challenges. From crop disease detection in Ghana to healthcare innovations, the tools you learn today are building the future of the continent.

---

## 🔗 Resources
- 📜 [AI Learning Roadmap](docs/ROADMAP.md)
- 🧪 [Google AI Studio](https://aistudio.google.com/)
- 🎓 [ALX Africa](https://www.alxafrica.com/)
- 🏛️ [Google Teachable Machine](https://teachablemachine.withgoogle.com/)
