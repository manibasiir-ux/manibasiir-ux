# Mani Basir · Machine Learning & AI Engineer

I build end-to-end machine learning applications that turn images, text and structured data into actionable predictions.

My work focuses on **Computer Vision, Natural Language Processing (NLP) and Multimodal AI**, with a growing interest in robotics, intelligent systems and machine perception.

I take projects from raw data to deployed applications, covering data preprocessing, exploratory analysis, model development, experimentation, performance evaluation and deployment.

My background in **industrial automation (Siemens PLC and EPLAN)** shapes my engineering approach, with an emphasis on reliability, reproducibility and real-world constraints.

[LinkedIn](https://www.linkedin.com/in/mani-basir/) · [Email](mailto:manibasiir@gmail.com)

---

## If you only have 60 seconds

| Area | Project | What it demonstrates |
|---|---|---|
| Natural Language Processing | [IDANN](https://github.com/manibasiir-ux/IDANN-Injury-Classifier) | 105,944 OSHA injury reports, 1D CNN, baseline comparison, class imbalance handling and interactive deployment |
| Computer Vision | [CIFAR-10 Webcam Classifier](https://github.com/manibasiir-ux/CIFAR10_CNN_Webcam_Classifier) | CNN trained from scratch, layer-specific fine-tuning, 81.94% test accuracy and real-time webcam inference |
| Industrial Machine Learning | [Manine AI](https://github.com/manibasiir-ux/Manine) | Predictive maintenance, cost-sensitive model selection, SHAP explainability and an interactive dashboard |
| Unsupervised Learning | [AI Jobs Market Clustering](https://github.com/manibasiir-ux/AI_Jobs_Market_Clustering) | 90,000 records, three preprocessing pipelines, three clustering algorithms and quantitative cluster validation |
| Software Engineering | [TIMBRE](https://github.com/manibasiir-ux/TIMBRE) | 520 automated tests, CI/CD, performance budgets, Docker and a Lighthouse accessibility score of 100 |

---

## Featured Projects

### 01. [IDANN](https://github.com/manibasiir-ux/IDANN-Injury-Classifier) · Injury Description Analysis Neural Network

An end-to-end NLP application that classifies workplace injury narratives into seven occupational injury event categories using the Occupational Injury and Illness Classification System (OIICS).

I processed 105,944 injury reports from OSHA, covering 11 years of incident data, and developed a 1D convolutional neural network to classify injury descriptions directly from raw English text.

- Implemented chronological data splitting to evaluate generalization across time.
- Addressed class imbalance through weighted training.
- Developed a TensorFlow/Keras CNN achieving **91.22% validation accuracy**.
- Benchmarked against TF-IDF and Logistic Regression, which achieved **93.46% validation accuracy**.
- Evaluated performance using accuracy, macro-F1 and per-class metrics.
- Deployed an interactive application using Gradio and Hugging Face Spaces.

The traditional ML baseline outperformed the CNN. I documented the comparison, investigated classification errors and explained which model I would consider for an accuracy-focused deployment.

**Tech Stack:** Python · TensorFlow · Keras · Scikit-learn · Pandas · Gradio · Hugging Face Spaces

[Repository](https://github.com/manibasiir-ux/IDANN-Injury-Classifier) · [Live Demo](https://maniiib-idann.hf.space/) · [Training Notebook](https://github.com/manibasiir-ux/IDANN-Injury-Classifier/blob/main/notebooks/injury_coder.ipynb) · [Results and Error Analysis](https://github.com/manibasiir-ux/IDANN-Injury-Classifier/blob/main/docs/SPEC.md)

---

### 02. [CIFAR-10 CNN Webcam Classifier](https://github.com/manibasiir-ux/CIFAR10_CNN_Webcam_Classifier) · Real-Time Computer Vision

A convolutional neural network trained from scratch for image classification and real-time webcam inference.

I built the complete pipeline, from image preprocessing and CNN architecture design to model optimization and live inference using OpenCV.

- Designed and trained a custom CNN without pretrained weights.
- Implemented a two-stage training strategy with separate optimizers per layer during fine-tuning.
- Achieved **81.94% test accuracy** across 10,000 CIFAR-10 images.
- Integrated real-time webcam inference using OpenCV.
- Implemented a confidence threshold to reject uncertain predictions.

The project also documents the gap between benchmark performance and real-world inference. During webcam testing, the model classified my face as a cat. I investigated why this happens and what a confidence threshold can and cannot solve.

**Tech Stack:** Python · TensorFlow · Keras · OpenCV · NumPy

[Repository](https://github.com/manibasiir-ux/CIFAR10_CNN_Webcam_Classifier)

---

### 03. [Manine AI](https://github.com/manibasiir-ux/Manine) · Industrial Predictive Maintenance

An explainable machine learning platform for predicting industrial machine failures using sensor data.

Drawing on my industrial automation background, I developed a system that estimates failure risk for drills, lathes and milling machines using temperature, vibration, power consumption and humidity measurements.

- Performed exploratory data analysis and feature preprocessing.
- Compared classification models on an imbalanced dataset.
- Prioritized failure detection when selecting the final model.
- Integrated SHAP explainability to identify the features influencing individual predictions.
- Developed an interactive Streamlit dashboard for monitoring and inference.

The dataset had a 70/30 class distribution. Some models achieved higher overall accuracy while missing too many failures. I selected a class-balanced model based on the operational consequences of those errors and documented the trade-offs.

**Tech Stack:** Python · Scikit-learn · Pandas · NumPy · SHAP · Streamlit

[Repository](https://github.com/manibasiir-ux/Manine)

---

### 04. [AI Jobs Market Clustering](https://github.com/manibasiir-ux/AI_Jobs_Market_Clustering) · Unsupervised Machine Learning

An unsupervised learning project analyzing approximately 90,000 AI job records to investigate hiring difficulty, salary competitiveness and occupational risk.

I designed three preprocessing and clustering pipelines around three distinct business questions.

- Applied feature engineering and dimensionality reduction using PCA and TruncatedSVD.
- Compared K-Means, DBSCAN and hierarchical clustering.
- Evaluated cluster quality using Silhouette Score, Davies-Bouldin Index and Calinski-Harabasz Index.
- Interpreted cluster characteristics and translated the findings into business-oriented analysis.

The project explores how preprocessing decisions, feature representation and algorithm selection influence the structure and interpretation of clusters.

**Tech Stack:** Python · Scikit-learn · Pandas · NumPy · PCA · TruncatedSVD

[Repository](https://github.com/manibasiir-ux/AI_Jobs_Market_Clustering)

---

### 05. [TIMBRE](https://github.com/manibasiir-ux/TIMBRE) · Audio-Reactive Web Application

An interactive WebGL application that transforms live audio analysis into a dynamic visual sculpture, developed from a written specification through deployment.

This project demonstrates the software engineering practices I bring to machine learning applications.

- Implemented **520 automated tests**, including 326 unit tests and 194 end-to-end tests.
- Validated application behavior across Chromium and WebKit.
- Integrated CI pipelines with automated bundle-size checks.
- Achieved a Lighthouse accessibility score of **100**.
- Containerized the application using Docker.
- Conducted manual screen-reader testing that identified two issues missed by automated checks.

**Tech Stack:** TypeScript · Next.js · WebGL · Playwright · Docker · GitHub Actions

[Repository](https://github.com/manibasiir-ux/TIMBRE)

---

## Technical Skills

| Category | Technologies and Methods |
|---|---|
| **Programming** | Python · TypeScript |
| **Machine Learning** | Scikit-learn · Classification · Regression · Clustering · Feature Engineering · Hyperparameter Tuning |
| **Deep Learning** | TensorFlow · Keras · PyTorch · CNNs · Fine-tuning |
| **Computer Vision** | OpenCV · Image Classification · Image Preprocessing · Real-Time Inference |
| **Natural Language Processing** | Text Classification · Tokenization · Text Vectorization · Word Embeddings · TF-IDF |
| **Data Analysis** | Pandas · NumPy · Exploratory Data Analysis · Dimensionality Reduction |
| **Model Evaluation** | Cross-Validation · Precision · Recall · F1-Score · Confusion Matrices · Error Analysis · SHAP |
| **AI Systems** | LLM APIs · Multimodal Pipelines (Text and Audio) · n8n |
| **Deployment** | Docker · Streamlit · Gradio · Hugging Face Spaces |
| **Software Engineering** | Git · GitHub Actions · CI/CD · Playwright · Next.js · Automated Testing |
| **Industrial Automation** | Siemens S7 PLCs · TIA Portal · STEP 7 · EPLAN Electric P8 |

---

## How I Work

| Area | My Approach |
|---|---|
| **Problem Definition** | Understand the operational problem, available data and consequences of incorrect predictions before selecting a model. |
| **Data Quality** | Investigate missing values, duplicates, class imbalance, data leakage and potential sources of bias. |
| **Experimentation** | Establish a baseline, compare alternative approaches and document the reasoning behind model selection. |
| **Evaluation** | Choose metrics that reflect the cost of errors, investigate failure cases and report weak results alongside successful ones. |
| **Explainability** | Investigate which features influence predictions and communicate model limitations clearly. |
| **Software Engineering** | Build maintainable applications with version control, automated testing and continuous integration. |
| **Deployment** | Turn trained models into interactive applications that people can use and evaluate. |
| **Real-World Context** | Apply my industrial automation experience to consider reliability, operating conditions and the people using the system. |

---

## Current Interests

I am particularly interested in the intersection of machine learning, perception and physical systems.

- **Computer Vision:** Object detection, image segmentation and real-time visual perception.
- **Deep Learning:** Neural network architectures, transfer learning and model optimization.
- **Multimodal AI:** Combining visual, textual, audio and sensor information.
- **Robotics and Perception:** Machine perception, sensor fusion and intelligent robotic systems.
- **Edge AI:** Efficient inference and deployment on resource-constrained hardware.
- **Industrial AI:** Predictive maintenance, anomaly detection and intelligent automation.

My long-term goal is to develop intelligent systems that can perceive, interpret and respond to their physical environments.

---

## What I'm Looking For

I'm open to opportunities in:

- Machine Learning Engineering
- AI Engineering
- Computer Vision Engineering
- Deep Learning Engineering
- Robotics and Perception Engineering


**Work preferences:** Remote or international relocation.

**Preferred locations:** United States, Europe (particularly Germany) and Japan, with visa sponsorship for relocation.

---

## Let's Connect

I'm always open to discussing machine learning, robotics, industrial AI, research collaborations and engineering opportunities.

[LinkedIn](https://www.linkedin.com/in/mani-basir/) · [GitHub](https://github.com/manibasiir-ux) · [Email](mailto:manibasiir@gmail.com)
