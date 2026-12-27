<div align="center">

# Mani Basir · Machine Learning & AI Engineer

<img src="https://skillicons.dev/icons?i=python,tensorflow,pytorch,opencv,sklearn,docker&theme=dark" alt="" />

<br>
<br>

</div>

I build end-to-end machine learning applications that turn images, text and structured data into actionable predictions.

My work focuses on **Computer Vision, Natural Language Processing (NLP) and Multimodal AI**, with a growing interest in robotics, intelligent systems and machine perception.

I take projects from raw data to deployed applications, covering data preprocessing, exploratory analysis, model development, experimentation, performance evaluation and deployment.

My background in **industrial automation (Siemens PLC and EPLAN)** shapes my engineering approach, with an emphasis on reliability, reproducibility and real-world constraints.

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mani-basir/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:manibasiir@gmail.com)

</div>

---

## ⚡ If you only have 60 seconds

| Area | Project | What it demonstrates |
|:---|:---|:---|
| 🧠 [**Natural Language Processing**](#idann) | [IDANN](https://github.com/manibasiir-ux/IDANN-Injury-Classifier) | **105,944 OSHA injury reports**, 1D CNN, baseline comparison, class imbalance handling and interactive deployment |
| 👁️ [**Computer Vision**](#cifar10) | [CIFAR-10 Webcam Classifier](https://github.com/manibasiir-ux/CIFAR10_CNN_Webcam_Classifier) | CNN trained from scratch, layer-specific fine-tuning, **81.94% test accuracy** and real-time webcam inference |
| ⚙️ [**Industrial Machine Learning**](#manine) | [Manine AI](https://github.com/manibasiir-ux/Manine) | Predictive maintenance, cost-sensitive model selection, SHAP explainability and an interactive dashboard |
| 📊 [**Unsupervised Learning**](#clustering) | [AI Jobs Market Clustering](https://github.com/manibasiir-ux/AI_Jobs_Market_Clustering) | **90,000 records**, three preprocessing pipelines, three clustering algorithms and quantitative cluster validation |
| 🎧 [**Software Engineering**](#timbre) | [TIMBRE](https://github.com/manibasiir-ux/TIMBRE) | **520 automated tests**, CI/CD, performance budgets, Docker and a Lighthouse accessibility score of **100** |

---

## 🚀 Featured Projects

<a id="idann"></a>

### 01. [IDANN](https://github.com/manibasiir-ux/IDANN-Injury-Classifier) · Injury Description Analysis Neural Network

<img src="https://skillicons.dev/icons?i=python,tensorflow,sklearn&theme=dark" height="36" alt="" />

<br>

An end-to-end NLP application that classifies workplace injury narratives into seven occupational injury event categories using the Occupational Injury and Illness Classification System (OIICS).

I processed **105,944 injury reports from OSHA**, covering **11 years of incident data**, and developed a 1D convolutional neural network to classify injury descriptions directly from raw English text.

<details>
<summary><b>Implemented chronological data splitting to evaluate generalization across time.</b></summary>

<br>

- Addressed class imbalance through weighted training.
- Developed a TensorFlow/Keras CNN achieving **91.22% validation accuracy**.
- Benchmarked against TF-IDF and Logistic Regression, which achieved **93.46% validation accuracy**.
- Evaluated performance using accuracy, macro-F1 and per-class metrics.
- Deployed an interactive application using Gradio and Hugging Face Spaces.

</details>

<br>

> The traditional ML baseline outperformed the CNN. I documented the comparison, investigated classification errors and explained which model I would consider for an accuracy-focused deployment.

**Tech Stack:** `Python` · `TensorFlow` · `Keras` · `Scikit-learn` · `Pandas` · `Gradio` · `Hugging Face Spaces`

[![Repository](https://img.shields.io/badge/Repository-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/manibasiir-ux/IDANN-Injury-Classifier)
[![Live Demo](https://img.shields.io/badge/Live_Demo-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://maniiib-idann.hf.space/)
[![Training Notebook](https://img.shields.io/badge/Training_Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://github.com/manibasiir-ux/IDANN-Injury-Classifier/blob/main/notebooks/injury_coder.ipynb)
[![Results and Error Analysis](https://img.shields.io/badge/Results_and_Error_Analysis-2563EB?style=for-the-badge)](https://github.com/manibasiir-ux/IDANN-Injury-Classifier/blob/main/docs/SPEC.md)

---

<a id="cifar10"></a>

### 02. [CIFAR-10 CNN Webcam Classifier](https://github.com/manibasiir-ux/CIFAR10_CNN_Webcam_Classifier) · Real-Time Computer Vision

<img src="https://skillicons.dev/icons?i=python,tensorflow,opencv&theme=dark" height="36" alt="" />

<br>

A convolutional neural network trained from scratch for image classification and real-time webcam inference.

I built the complete pipeline, from image preprocessing and CNN architecture design to model optimization and live inference using OpenCV.

<details>
<summary><b>Designed and trained a custom CNN without pretrained weights.</b></summary>

<br>

- Implemented a two-stage training strategy with separate optimizers per layer during fine-tuning.
- Achieved **81.94% test accuracy** across 10,000 CIFAR-10 images.
- Integrated real-time webcam inference using OpenCV.
- Implemented a confidence threshold to reject uncertain predictions.

</details>

<br>

> The project also documents the gap between benchmark performance and real-world inference. During webcam testing, the model classified my face as a cat. I investigated why this happens and what a confidence threshold can and cannot solve.

**Tech Stack:** `Python` · `TensorFlow` · `Keras` · `OpenCV` · `NumPy`

[![Repository](https://img.shields.io/badge/Repository-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/manibasiir-ux/CIFAR10_CNN_Webcam_Classifier)

---

<a id="manine"></a>

### 03. [Manine AI](https://github.com/manibasiir-ux/Manine) · Industrial Predictive Maintenance

<img src="https://skillicons.dev/icons?i=python,sklearn&theme=dark" height="36" alt="" />

<br>

An explainable machine learning platform for predicting industrial machine failures using sensor data.

Drawing on my industrial automation background, I developed a system that estimates failure risk for drills, lathes and milling machines using temperature, vibration, power consumption and humidity measurements.

<details>
<summary><b>Performed exploratory data analysis and feature preprocessing.</b></summary>

<br>

- Compared classification models on an imbalanced dataset.
- Prioritized failure detection when selecting the final model.
- Integrated SHAP explainability to identify the features influencing individual predictions.
- Developed an interactive Streamlit dashboard for monitoring and inference.

</details>

<br>

> The dataset had a **70/30 class distribution**. Some models achieved higher overall accuracy while missing too many failures. I selected a class-balanced model based on the operational consequences of those errors and documented the trade-offs.

**Tech Stack:** `Python` · `Scikit-learn` · `Pandas` · `NumPy` · `SHAP` · `Streamlit`

[![Repository](https://img.shields.io/badge/Repository-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/manibasiir-ux/Manine)

---

<a id="clustering"></a>

### 04. [AI Jobs Market Clustering](https://github.com/manibasiir-ux/AI_Jobs_Market_Clustering) · Unsupervised Machine Learning

<img src="https://skillicons.dev/icons?i=python,sklearn&theme=dark" height="36" alt="" />

<br>

An unsupervised learning project analyzing approximately **90,000 AI job records** to investigate hiring difficulty, salary competitiveness and occupational risk.

I designed three preprocessing and clustering pipelines around three distinct business questions.

<details>
<summary><b>Applied feature engineering and dimensionality reduction using PCA and TruncatedSVD.</b></summary>

<br>

- Compared K-Means, DBSCAN and hierarchical clustering.
- Evaluated cluster quality using Silhouette Score, Davies-Bouldin Index and Calinski-Harabasz Index.
- Interpreted cluster characteristics and translated the findings into business-oriented analysis.

</details>

<br>

> The project explores how preprocessing decisions, feature representation and algorithm selection influence the structure and interpretation of clusters.

**Tech Stack:** `Python` · `Scikit-learn` · `Pandas` · `NumPy` · `PCA` · `TruncatedSVD`

[![Repository](https://img.shields.io/badge/Repository-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/manibasiir-ux/AI_Jobs_Market_Clustering)

---

<a id="timbre"></a>

### 05. [TIMBRE](https://github.com/manibasiir-ux/TIMBRE) · Audio-Reactive Web Application

<img src="https://skillicons.dev/icons?i=ts,nextjs,docker,githubactions&theme=dark" height="36" alt="" />

<br>

An interactive WebGL application that transforms live audio analysis into a dynamic visual sculpture, developed from a written specification through deployment.

This project demonstrates the software engineering practices I bring to machine learning applications.

<details>
<summary><b>Implemented 520 automated tests, including 326 unit tests and 194 end-to-end tests.</b></summary>

<br>

- Validated application behavior across Chromium and WebKit.
- Integrated CI pipelines with automated bundle-size checks.
- Achieved a Lighthouse accessibility score of **100**.
- Containerized the application using Docker.
- Conducted manual screen-reader testing that identified two issues missed by automated checks.

</details>

<br>

**Tech Stack:** `TypeScript` · `Next.js` · `WebGL` · `Playwright` · `Docker` · `GitHub Actions`

[![Repository](https://img.shields.io/badge/Repository-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/manibasiir-ux/TIMBRE)

---

## 🛠️ Technical Skills

<div align="center">

<img src="https://skillicons.dev/icons?i=python,tensorflow,pytorch,sklearn,opencv,docker,git,github,githubactions,ts,nextjs&perline=6&theme=dark" alt="" />

</div>

<br>

| Category | Technologies and Methods |
|:---|:---|
| 🐍 **Programming** | Python · TypeScript |
| 📊 **Machine Learning** | Scikit-learn · Classification · Regression · Clustering · Feature Engineering · Hyperparameter Tuning |
| 🧠 **Deep Learning** | TensorFlow · Keras · PyTorch · CNNs · Fine-tuning |
| 👁️ **Computer Vision** | OpenCV · Image Classification · Image Preprocessing · Real-Time Inference |
| 💬 **Natural Language Processing** | Text Classification · Tokenization · Text Vectorization · Word Embeddings · TF-IDF |
| 📈 **Data Analysis** | Pandas · NumPy · Exploratory Data Analysis · Dimensionality Reduction |
| 🎯 **Model Evaluation** | Cross-Validation · Precision · Recall · F1-Score · Confusion Matrices · Error Analysis · SHAP |
| 🤖 **AI Systems** | LLM APIs · Multimodal Pipelines (Text and Audio) · n8n |
| 🐳 **Deployment** | Docker · Streamlit · Gradio · Hugging Face Spaces |
| 💻 **Software Engineering** | Git · GitHub Actions · CI/CD · Playwright · Next.js · Automated Testing |
| ⚙️ **Industrial Automation** | Siemens S7 PLCs · TIA Portal · STEP 7 · EPLAN Electric P8 |

---

## 🔬 How I Work

| Area | My Approach |
|:---|:---|
| 🎯 **Problem Definition** | Understand the operational problem, available data and consequences of incorrect predictions before selecting a model. |
| 🔍 **Data Quality** | Investigate missing values, duplicates, class imbalance, data leakage and potential sources of bias. |
| 🧪 **Experimentation** | Establish a baseline, compare alternative approaches and document the reasoning behind model selection. |
| 📊 **Evaluation** | Choose metrics that reflect the cost of errors, investigate failure cases and report weak results alongside successful ones. |
| 💡 **Explainability** | Investigate which features influence predictions and communicate model limitations clearly. |
| 🛠️ **Software Engineering** | Build maintainable applications with version control, automated testing and continuous integration. |
| 🚀 **Deployment** | Turn trained models into interactive applications that people can use and evaluate. |
| 🏭 **Real-World Context** | Apply my industrial automation experience to consider reliability, operating conditions and the people using the system. |

---

## 🔭 Current Interests

I am particularly interested in the intersection of machine learning, perception and physical systems.

- 👁️ **Computer Vision:** Object detection, image segmentation and real-time visual perception.

- 🧠 **Deep Learning:** Neural network architectures, transfer learning and model optimization.

- 🔗 **Multimodal AI:** Combining visual, textual, audio and sensor information.

- 🤖 **Robotics and Perception:** Machine perception, sensor fusion and intelligent robotic systems.

- ⚡ **Edge AI:** Efficient inference and deployment on resource-constrained hardware.

- 🏭 **Industrial AI:** Predictive maintenance, anomaly detection and intelligent automation.

> My long-term goal is to develop intelligent systems that can perceive, interpret and respond to their physical environments.

---

## 💼 What I'm Looking For

I'm open to opportunities in:

- **Machine Learning Engineering**
- **AI Engineering**
- **Computer Vision Engineering**
- **Deep Learning Engineering**
- **Robotics and Perception Engineering**

I am especially interested in joining teams working on **robotics, intelligent automation, computer vision and applied AI.**

> 🌍 **Work preferences:** Remote or international relocation.
>
> 📍 **Preferred locations:** United States, Europe (particularly Germany) and Japan, with visa sponsorship for relocation.

---

<div align="center">

## 🤝 Let's Connect

I'm always open to discussing machine learning, robotics, industrial AI, research collaborations and engineering opportunities.

<br>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mani-basir/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/manibasiir-ux)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:manibasiir@gmail.com)

</div>
