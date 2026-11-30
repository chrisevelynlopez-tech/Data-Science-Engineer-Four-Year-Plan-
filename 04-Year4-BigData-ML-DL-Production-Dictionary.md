# Year 4 Dictionary (Q10–Q12): Big Data, Machine Learning, Deep Learning & Production Engineering

> **Role in the Whole:** Year 4 is where all prior layers converge at **industrial scale**—streaming IoT ingestion, distributed Spark Lakehouses, classical & deep ML/NLP, cybersecurity, parallel GPU/cluster computing, and public/private sector deployment.

---

## Q10 — Cuatrimestre 10

### 10.1 Internet de las cosas\* (Online)
- **What It Covers:** Sensor/actuator hardware, edge computing, telemetry protocols (MQTT, CoAP, HTTP/WebSockets), time-series ingestion, Nyquist sampling theorem, signal filtering, predictive maintenance streams.
- **Core Formula (Nyquist–Shannon Sampling Theorem):**
  $$f_s \ge 2 f_{\max}$$
  *(To reconstruct a signal with maximum frequency $f_{\max}$ without aliasing, you must sample at least twice as fast.)*
- **Origin:** Harry Nyquist (1928) & Claude Shannon (1949); Kevin Ashton coined "Internet of Things" (1999); Andy Stanford-Clark & Arlen Nipper created MQTT (1999) for low-bandwidth oil-pipeline telemetry.
- **Modern Use:** Smart factories (Industry 4.0 vibration/thermal anomaly detection), fleet GPS telemetry, wearable health sensors feeding Big Data pipelines (`10.3`).

---

### 10.2 Aprendizaje automático **[Diplomado 6: Aprendizaje automático y profundo]**
- **What It Covers:** Bias–Variance decomposition, Empirical Risk Minimization, Regularization ($L_1$ Lasso, $L_2$ Ridge), Decision Trees (Gini/Entropy), Random Forests, Gradient Boosting (XGBoost/LightGBM), Support Vector Machines (kernel trick), K-Means & Hierarchical Clustering, PCA, hyperparameter tuning & data-leakage prevention.
- **Core Formulas:**
  - **Bias–Variance Tradeoff:**
    $$\mathbb{E}[(y - \hat{f}(x))^2] = \big(\text{Bias}[\hat{f}(x)]\big)^2 + \text{Var}[\hat{f}(x)] + \sigma_\varepsilon^2$$
  - **Ridge ($L_2$) vs. Lasso ($L_1$) Objective:**
    $$L_{\text{Ridge}} = \sum (y_i - \hat{y}_i)^2 + \lambda \|\mathbf{w}\|_2^2, \qquad L_{\text{Lasso}} = \sum (y_i - \hat{y}_i)^2 + \lambda \|\mathbf{w}\|_1$$
  - **Gini Impurity & Shannon Entropy (Decision Trees):**
    $$\text{Gini}(p) = 1 - \sum_{k} p_k^2, \qquad H(p) = -\sum_{k} p_k \log_2 p_k$$
  - **Binary Cross-Entropy (Log Loss):**
    $$\mathcal{L}_{\text{BCE}} = -\frac{1}{N}\sum_{i=1}^N \Big[y_i \log(\hat{p}_i) + (1 - y_i)\log(1 - \hat{p}_i)\Big]$$
- **Origin:** Arthur Samuel coined "Machine Learning" (1959); Leo Breiman (CART 1984, Random Forests 2001); Cortes & Vapnik (SVM 1995); Jerome Friedman (Gradient Boosting 2001); Tianqi Chen (XGBoost 2014).
- **Modern Use:** Tabular business prediction (churn, credit scoring, fraud, demand forecasting, pricing)—still where **Gradient Boosted Trees** outperform deep learning on structured business tables.
- **Code Integration:**
  ```python
  from sklearn.pipeline import Pipeline
  from sklearn.preprocessing import StandardScaler
  from sklearn.linear_model import LogisticRegression
  # Pipeline prevents test-set statistics from leaking into training scaling!
  clf = Pipeline([("scaler", StandardScaler()), ("lr", LogisticRegression(C=1.0))])
  ```

---

### 10.3 Manejo de grandes volúmenes de datos **[Diplomado 3: Gestión de bases de datos — Complete]**
- **What It Covers:** The 5 Vs (Volume, Velocity, Variety, Veracity, Value), distributed file systems (HDFS/Object Storage), MapReduce paradigm, Apache Spark (RDDs, DataFrames, lazy DAG execution, shuffle minimization), columnar formats (Parquet/ORC), Lakehouse architecture (Delta Lake/Iceberg), Kafka streaming.
- **Core Execution Formula (Shuffle Cost Awareness):**
  $$\text{Job Latency} \approx \text{Compute} + \underbrace{\text{Network Shuffle} + \text{Serialization}}_{\text{Dominant bottleneck in distributed joins/groupBys}}$$
- **Origin:** Google GFS (2003) & MapReduce (2004, Dean & Ghemawat); Doug Cutting (Hadoop, 2006); Matei Zaharia (Apache Spark, UC Berkeley AMPLab, 2009–2014).
- **Modern Use:** Processing terabytes/petabytes in **Scala** or PySpark on Databricks/EMR/BigQuery, powering feature stores and batch/streaming ETL.

---

### 10.4 Ingeniería de aplicaciones para ciencia de datos **[Diplomado 5: Aplicaciones para ciencia de datos]**
- **What It Covers:** Model serialization, REST/gRPC serving (FastAPI), containerization (Docker), CI/CD for ML, experiment tracking (MLflow), data/model drift monitoring (PSI/KL divergence), interactive frontends (HTML/CSS/React/Streamlit), MLOps lifecycle.
- **Core Formula (Population Stability Index — Drift Detection):**
  $$\text{PSI} = \sum_{i} (P_{\text{actual}, i} - P_{\text{expected}, i}) \ln\!\left(\frac{P_{\text{actual}, i}}{P_{\text{expected}, i}}\right)$$
  *($\text{PSI} < 0.1$ stable; $0.1\text{–}0.25$ monitor; $> 0.25$ retrain!)*
- **Origin:** Sculley et al. (*Hidden Technical Debt in Machine Learning Systems*, Google, 2015) sparked the MLOps discipline.
- **Modern Use:** Turning trained `.pkl`/`.pt` models into resilient, monitored, versioned production web services.

---

## Q11 — Cuatrimestre 11

### 11.1 Ciencia de datos en el sector público **[Diplomado 5: Aplicaciones para ciencia de datos]**
- **What It Covers:** Open government data standards, census/demographic modeling, public health epidemiology, urban mobility, algorithmic fairness & disparate impact auditing, privacy-preserving analytics (differential privacy, k-anonymity).
- **Core Formulas:**
  - **Disparate Impact Ratio (Fairness Check):**
    $$\text{DI} = \frac{P(\hat{Y}=1 \mid A=\text{protected})}{P(\hat{Y}=1 \mid A=\text{reference})} \ge 0.80 \quad (\text{"80\% / Four-Fifths Rule"})$$
  - **$\varepsilon$-Differential Privacy:**
    $$\frac{P[\mathcal{M}(D_1) \in S]}{P[\mathcal{M}(D_2) \in S]} \le e^\varepsilon \quad \text{for adjacent datasets } D_1, D_2$$
- **Origin:** Cynthia Dwork et al. (2006, Differential Privacy); US EEOC 4/5ths rule adapted into algorithmic auditing (Barocas, Hardt & Narayanan).
- **Modern Use:** Public health triage, tax/procurement anomaly detection, transit optimization, and demographic policy modeling (Page 4 Health & Demographic sectors).

---

### 11.2 Procesamiento de lenguaje natural **[Diplomado 6: Aprendizaje automático y profundo]**
- **What It Covers:** Text normalization, tokenization (BPE/WordPiece), Bag-of-Words & TF-IDF, word embeddings (Word2Vec/GloVe), sequence models, Self-Attention & Transformers, BERT/GPT architectures, Retrieval-Augmented Generation (RAG), evaluation (BLEU, ROUGE, perplexity).
- **Core Formulas:**
  - **TF-IDF Weight:**
    $$\text{tf-idf}(t, d, D) = \text{tf}(t, d) \times \log\!\left(\frac{|D|}{1 + |\{d' \in D : t \in d'\}|}\right)$$
  - **Scaled Dot-Product Self-Attention (Vaswani et al., 2017):**
    $$\text{Attention}(Q, K, V) = \text{softmax}\!\left(\frac{QK^T}{\sqrt{d_k}}\right)V$$
  - **Perplexity (Language Model Quality):**
    $$\text{PPL}(W) = \exp\!\left(-\frac{1}{N}\sum_{i=1}^N \log P(w_i \mid w_{<i})\right)$$
- **Origin:** Zipf's Law (1935) & Karen Spärck Jones (IDF, 1972); Mikolov et al. (Word2Vec, 2013); Bahdanau (Attention, 2014); Vaswani et al. (*Attention Is All You Need*, Google, 2017).
- **Modern Use:** Enterprise RAG assistants over Vector DBs (`Q9`), automated document classification/extraction, sentiment intelligence, and agentic LLM systems.

---

### 11.3 Redes neuronales **[Diplomado 6: Aprendizaje automático y profundo]**
- **What It Covers:** Biological vs. McCulloch–Pitts neuron, Perceptron, Multi-Layer Perceptrons (MLPs), Universal Approximation Theorem, activation functions (ReLU, GELU, Sigmoid, Softmax), Backpropagation, weight initialization (Xavier/He), Batch/Layer Normalization, Optimizers (SGD, Momentum, RMSProp, Adam/AdamW).
- **Core Formulas:**
  - **Forward Layer & Softmax:**
    $$\mathbf{z}^{(l)} = W^{(l)}\mathbf{a}^{(l-1)} + \mathbf{b}^{(l)}, \quad \mathbf{a}^{(l)} = \phi(\mathbf{z}^{(l)}), \qquad \text{softmax}(z_i) = \frac{e^{z_i}}{\sum_j e^{z_j}}$$
  - **Backpropagation Error Signal (Multivariable Chain Rule from Q4!):**
    $$\boldsymbol{\delta}^{(l)} = \Big((W^{(l+1)})^T \boldsymbol{\delta}^{(l+1)}\Big) \odot \phi'(\mathbf{z}^{(l)}), \qquad \frac{\partial \mathcal{L}}{\partial W^{(l)}} = \boldsymbol{\delta}^{(l)} (\mathbf{a}^{(l-1)})^T$$
  - **Adam Optimizer Update:**
    $$m_t = \beta_1 m_{t-1} + (1-\beta_1)g_t,\quad v_t = \beta_2 v_{t-1} + (1-\beta_2)g_t^2,\quad \theta_{t+1} = \theta_t - \eta \frac{\hat{m}_t}{\sqrt{\hat{v}_t} + \epsilon}$$
- **Origin:** McCulloch & Pitts (1943); Frank Rosenblatt (Perceptron, 1958); Rumelhart, Hinton & Williams (popularized Backpropagation, 1986); Kingma & Ba (Adam, 2014).
- **Modern Use:** Core engine of PyTorch/JAX—unifying linear algebra (`Q2`), multivariable calculus (`Q4`), and optimization (`Q8`).

---

### 11.4 Gestión de proyectos de tecnología\* (Online)
- **What It Covers:** Agile/Scrum vs. Waterfall vs. CRISP-DM, sprint planning, estimation, risk matrices, dependency mapping, stakeholder communication, technical debt management.
- **Origin:** Agile Manifesto (2001); Scrum (Sutherland & Schwaber, 1995).
- **Modern Use:** Shipping iterative data products on schedule without over-promising uncertain R&D accuracy targets.

---

## Q12 — Cuatrimestre 12

### 12.1 Seguridad de tecnología de información
- **What It Covers:** CIA Triad (Confidentiality, Integrity, Availability), symmetric/asymmetric cryptography (AES, RSA/ECC), cryptographic hashing (SHA-256), TLS/HTTPS, OAuth2/JWT authentication, RBAC, OWASP Top 10 (SQL injection!), prompt injection & model extraction defenses, data masking/PII governance.
- **Core Concepts & Formulas:**
  - **Diffie–Hellman / RSA Modular Exponentiation Principle:** Easy forward ($m^e \bmod n$), computationally infeasible backward (factoring large $n = pq$) without private key $d$.
  - **SQL Injection Defense:** Never concatenate user input into SQL strings; always use **parameterized queries / prepared statements**.
- **Origin:** Whitfield Diffie & Martin Hellman (1976); Rivest, Shamir & Adleman (RSA, 1977); OWASP (2001).
- **Modern Use:** Securing data lakes, customer PII, ML APIs, and preventing adversarial/prompt-injection attacks in production.

---

### 12.2 Ciencia de datos en el sector privado **[Diplomado 5: Aplicaciones para ciencia de datos — Complete]**
- **What It Covers:** Commercial DS applications—customer lifetime value, churn prevention, dynamic pricing, recommender systems (collaborative filtering / matrix factorization), supply-chain demand forecasting, marketing mix modeling (MMM), A/B experimentation at scale.
- **Core Formula (Matrix Factorization for Recommendations):**
  $$\min_{P, Q} \sum_{(u,i) \in \Omega} (r_{ui} - \mathbf{p}_u^T \mathbf{q}_i)^2 + \lambda(\|\mathbf{p}_u\|_2^2 + \|\mathbf{q}_i\|_2^2)$$
- **Modern Use:** Direct revenue & margin generation across retail, fintech, telecom, manufacturing, and digital marketing (Page 4 Private Sector & Marketing).

---

### 12.3 Aprendizaje profundo **[Diplomado 6: Aprendizaje automático y profundo — Complete]**
- **What It Covers:** Convolutional Neural Networks (CNNs, ResNets), Recurrent/Seq2Seq models (LSTM/GRU), Generative models (VAEs, GANs, Diffusion Models), Large-scale Transformers, Transfer Learning & Fine-Tuning (LoRA), Multimodal architectures, mixed-precision training (`bf16`/`fp16`).
- **Core Formulas:**
  - **2D Discrete Convolution (CNNs):**
    $$(I * K)(i, j) = \sum_{m}\sum_{n} I(i+m, j+n) K(m, n)$$
  - **ResNet Skip Connection (Solving Vanishing Gradients):**
    $$\mathbf{y} = \mathcal{F}(\mathbf{x}, \{W_i\}) + \mathbf{x}$$
  - **LoRA Low-Rank Adaptation (Linear Algebra SVD intuition from Q2!):**
    $$W = W_0 + \Delta W = W_0 + BA, \qquad B \in \mathbb{R}^{d \times r},\; A \in \mathbb{R}^{r \times k},\; r \ll \min(d, k)$$
- **Origin:** Yann LeCun (LeNet, 1989); Hochreiter & Schmidhuber (LSTM, 1997); Krizhevsky, Sutskever & Hinton (AlexNet, 2012); He et al. (ResNet, 2015); Hu et al. (LoRA, 2021).
- **Modern Use:** Computer vision, speech, multimodal foundation models, and parameter-efficient fine-tuning of enterprise AI models.

---

### 12.4 Cómputo paralelo
- **What It Covers:** Parallel architectures (Flynn's taxonomy: SISD/SIMD/MIMD), shared-memory threads (race conditions, mutexes, deadlocks) vs. distributed-memory message passing (MPI), GPU SIMT architecture (CUDA warps/kernels), Data Parallelism vs. Model/Pipeline Parallelism, Amdahl's & Gustafson's Laws.
- **Core Formulas:**
  - **Amdahl's Law (Fixed Workload Speedup Limit):**
    $$S_{\text{latency}}(N) = \frac{1}{(1 - p) + \frac{p}{N}} \xrightarrow{N \to \infty} \frac{1}{1 - p}$$
    *(If 10% of your pipeline is serial, even infinite GPUs cap speedup at $10\times$!)*
  - **Gustafson's Law (Scaled Workload Speedup):**
    $$S(N) = (1 - p) + p N$$
- **Origin:** Michael Flynn (1966, taxonomy); Gene Amdahl (1967); John Gustafson (1988); NVIDIA CUDA (2006).
- **Modern Use:** Distributed multi-GPU deep learning (`DistributedDataParallel`), high-throughput Scala/Spark jobs (`10.3`), and eliminating serial Python bottlenecks in production data pipelines.
