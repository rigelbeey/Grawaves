# 🛰️ Grawaves: Gravitational Wave Exploration & AI

[![Web Access](https://img.shields.io/badge/Web_Access-Grawaves_Vercel-000000)](https://grawaves.vercel.app) 
[![GitHub Repo Stars](https://img.shields.io/github/stars/rigelbeey/Grawaves?style=social)](https://github.com/rigelbeey/Grawaves)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

> Demystifying Gravitational Waves and classifying astrophysical signals using client-side Artificial Intelligence.

## ✨ About Grawaves

**Grawaves** is an interactive, web-based educational platform that bridges **Astrophysics** (specifically Gravitational Waves) with **Artificial Intelligence (AI)**. The project aims to democratize complex astrophysical concepts and demonstrate the practical application of Machine Learning (ML) in analyzing physical scientific data.

The platform is built around two core modules:

1.  **Educational Module:** Provides comprehensive, structured, and up-to-date resources regarding Gravitational Wave phenomena, including cosmic sources, detection mechanisms (e.g., LIGO/Virgo interferometers), and historic astronomical breakthroughs.
2.  **AI Prediction Engine:** A hands-on module enabling users to **upload spectrogram images of Gravitational Wave signals**. The integrated Machine Learning model analyzes and classifies the signal types, rendering classifications accompanied by real-time probability/confidence scores.

Grawaves is designed as an educational bridge beneficial for educators, physics students, and software developers interested in machine learning applications within scientific domains.

---

## 🚀 Key Features

* **Real-time Signal Classification:** Zero-latency inference of uploaded Gravitational Wave spectrograms directly in the browser.
* **Probability-Based Output:** Renders detailed confidence metrics across multiple signal categories, including:
  * **Binary Black Hole (BBH)** mergers
  * **Binary Neutron Star (BNS)** mergers
  * **Background Noise** (glitches and environmental artifacts)
* **Interactive Learning Journey:** Engaging scientific content presented with clean, modern layouts and UI animations.
* **Production-Ready Deployment:** Hosted on Vercel for fast, optimized, and globally accessible delivery.

---

## 💻 Tech Stack

Grawaves is built using a modern, optimized technology stack tailored for high performance and real-time client-side analysis:

| Component | Technology | Role / Notes |
| :--- | :--- | :--- |
| **Hosting & Deployment** | **Vercel** | Fast and automated CI/CD deployment platform. |
| **Frontend Framework** | `React` (Next.js), `HTML5`, `CSS3` | Powers the interactive, responsive, and accessible UI. |
| **Machine Learning** | **TensorFlow.js** | Runs model inference directly client-side to ensure user privacy and eliminate server latency. |
| **Backend & Analytics** | **Python** | Utilized for model prototyping, training, and spectrogram preprocessing pipelines. |

---

## ⚙️ Getting Started & Local Setup

### 🌐 Live Web Access
You can interact with Grawaves and test the AI prediction engine directly on the live website:  
👉 **[https://grawaves.vercel.app](https://grawaves.vercel.app)**

### 💻 Local Development
To run this project locally on your machine, follow these steps to clone the repository and install dependencies:

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/rigelbeey/Grawaves.git
    cd Grawaves
    ```
2.  **Install Dependencies:**
    * **Frontend Setup:**
      ```bash
      # Install Node.js packages (Next.js / React)
      npm install
      ```
    * **Backend Setup (if utilizing the Python preprocessing scripts):**
      ```bash
      pip install -r requirements.txt
      ```
3.  **Run the Local Server:**
    * **Frontend:**
      ```bash
      npm run dev
      ```
    * **Backend (Python):**
      ```bash
      python app.py
      ```

---

## 📜 License

This project is open-source and licensed under the **[MIT License](LICENSE)**.

---

## 📧 Contact & Collaboration

If you have questions, suggestions, or would like to collaborate on further integrating astrophysics and AI:
* **GitHub:** [@rigelbeey](https://github.com/rigelbeey)
* **LinkedIn:** [Nisa Setiawati](https://www.linkedin.com/in/nisaaastw/)
