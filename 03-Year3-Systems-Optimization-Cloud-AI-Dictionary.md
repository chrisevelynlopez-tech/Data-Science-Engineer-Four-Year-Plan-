# Year 3 Dictionary (Q7–Q9): Systems, Optimization, Cloud & AI Foundations

> **Role in the Whole:** Year 3 is the architectural pivot of the degree. It fuses Year 2's statistics, calculus, and databases into **time-dependent stochastic systems**, **constrained optimization**, **complex nonlinear modeling**, **cloud/NoSQL infrastructure**, and **classical Artificial Intelligence**.

---

## Q7 — Cuatrimestre 7

### 7.1 Gestión de bases de datos **[Diplomado 3: Gestión de bases de datos]**
- **What It Covers:** RDBMS internals, SQL query optimization & execution plans (`EXPLAIN ANALYZE`), B-Tree/Hash/GIN indexing, ACID transactions, isolation levels & locking, views, stored procedures, partitioning, backup/recovery, RBAC permissions.
- **Core Principles & Formulas:**
  - **ACID Guarantees:** **A**tomicity (all-or-nothing), **C**onsistency (constraints preserved), **I**solation (concurrent txns don't corrupt), **D**urability (committed writes survive crashes via Write-Ahead Logging / WAL).
  - **B-Tree Index Height:** $h \le \lceil \log_B(N) \rceil$ (with branching factor $B \approx 500$, 100 million rows require $\le 3$–$4$ page reads).
- **Origin:** Jim Gray formalized ACID & transaction processing (1970s–1981, Turing Award); Stonebraker built Ingres/Postgres (1970s–1980s).
- **Modern Use:** Ensuring transactional consistency in OLTP apps, tuning analytical queries from minutes down to milliseconds, and designing partitioned tables before scaling to distributed warehouses.

---

### 7.2 Procesos estocásticos **[Diplomado 2: Procesos estadísticos — Complete]**
- **What It Covers:** Stochastic processes $\{X_t\}_{t \in T}$, Discrete- and Continuous-Time Markov Chains, Chapman–Kolmogorov equations, stationary distributions, absorbing states, Poisson & renewal processes, Birth–Death / Queueing theory ($M/M/1$), Brownian motion, Time Series (stationarity, ACF/PACF, ARMA/ARIMA).
- **Core Formulas:**
  - **Markov Property & Transition Evolution:**
    $$P(X_{t+1} = j \mid X_t = i, X_{t-1}, \dots) = P(X_{t+1} = j \mid X_t = i) = P_{ij}$$
    $$\boldsymbol{\pi}^{(n)} = \boldsymbol{\pi}^{(0)} P^n, \qquad \text{Stationary: } \boldsymbol{\pi} P = \boldsymbol{\pi}$$
  - **Little's Law (Queueing Systems):**
    $$L = \lambda W \qquad (\text{Avg items in system} = \text{arrival rate} \times \text{avg wait time})$$
  - **$M/M/1$ Queue Utilization & Wait:**
    $$\rho = \frac{\lambda}{\mu} < 1, \qquad L = \frac{\rho}{1 - \rho}$$
  - **AR($p$) / Autoregressive Time Series:**
    $$X_t = c + \sum_{i=1}^p \phi_i X_{t-i} + \varepsilon_t$$
- **Origin:** Andrey Markov (1906, Markov chains—originally analyzing vowel/consonant sequences in Pushkin's *Eugene Onegin*!); A.K. Erlang (1909, telephone traffic queueing); George Box & Gwilym Jenkins (1970, ARIMA forecasting).
- **Modern Use:**
  - **Markov Decision Processes (MDPs)** are the mathematical foundation of **Reinforcement Learning** (Q9/Q12).
  - **Queueing theory** sizes cloud API workers and microservice clusters (`Q9`, `Q10`).
  - **Time-series & stochastic calculus** drive retail demand forecasting, finance, and **Diffusion AI models**.
- **Code Integration:**
  ```python
  import numpy as np
  # Compute stationary distribution of a 2-state Markov transition matrix P
  P = np.array([[0.9, 0.1],   # Stay Active -> Churn
                [0.3, 0.7]])  # Resurrect -> Stay Churned
  pi = np.array([0.5, 0.5])
  for _ in range(100):
      pi = pi @ P             # Converges to [0.75, 0.25]
  ```

---

### 7.3 Modelado y analítica de datos **[Diplomado 4: Modelado computacional y de datos]**
- **What It Covers:** Structured analytical workflow—data cleaning, missingness mechanisms (MCAR/MAR/MNAR), feature engineering, dimensionality reduction, clustering, supervised baseline modeling, error analysis, and cross-validation.
- **Core Formulas:**
  - **k-Fold Cross-Validation Error:**
    $$\text{CV}_{(k)} = \frac{1}{k}\sum_{i=1}^k \mathcal{L}_i$$
  - **Precision, Recall & $F_1$ Score (Imbalanced Data):**
    $$P = \frac{TP}{TP + FP}, \quad R = \frac{TP}{TP + FN}, \quad F_1 = \frac{2PR}{P+R}$$
- **Origin:** Mervyn Stone (1974) & Seymour Geisser (1975) formalized cross-validation; C.J. van Rijsbergen (1979) introduced $F$-measure in information retrieval.
- **Modern Use:** Turning raw dirty enterprise tables into leak-free, cross-validated analytical pipelines that survive production distribution shifts.

---

### 7.4 Sistemas no lineales **[Diplomado 4: Modelado computacional y de datos]**
- **What It Covers:** Nonlinear ODEs, fixed points & linearization via Jacobian eigenvalues, stability/bifurcations, limit cycles, attractors, deterministic chaos (Lorenz system, logistic map), Lyapunov exponents.
- **Core Formulas:**
  - **Logistic Map (Discrete Chaos):**
    $$x_{n+1} = r x_n (1 - x_n) \qquad (\text{chaotic for } r > 3.56995\dots)$$
  - **Local Stability via Jacobian Eigenvalues ($\dot{\mathbf{x}} = \mathbf{f}(\mathbf{x})$ at $\mathbf{x}^*$):**
    $$\text{Re}(\lambda_i(J(\mathbf{x}^*))) < 0 \;\forall i \implies \text{locally asymptotically stable}$$
  - **Lyapunov Exponent (Divergence of Nearby Trajectories):**
    $$|\delta \mathbf{x}(t)| \approx |\delta \mathbf{x}_0| e^{\lambda t}$$
- **Origin:** Henri Poincaré (1890s, qualitative dynamics & three-body problem); Edward Lorenz (1963, atmospheric convection & "butterfly effect"); Mitchell Feigenbaum (1975, period-doubling universality).
- **Modern Use:** Understanding why complex real-world systems (markets, epidemics, supply chains, climate) defy naive linear extrapolation, and diagnosing gradient explosions/instabilities in recurrent neural networks.

---

### 7.5 Estrategia y modelos de negocio\* (Online)
- **What It Covers:** Value propositions, unit economics (CAC, LTV, churn, payback period), competitive moats, KPI trees, ROI of data/AI initiatives, build-vs-buy decisions.
- **Core Formula (SaaS / Commercial Unit Economics):**
  $$\text{LTV} = \frac{\text{ARPU} \times \text{Gross Margin}}{\text{Churn Rate}}, \qquad \text{Healthy Ratio: } \frac{\text{LTV}}{\text{CAC}} \ge 3$$
- **Modern Use:** Connecting an ML model's $F_1$ score or RMSE directly to revenue saved, cost avoided, or customer retention—essential for Q8 *Requirements* and Q12 *Private Sector DS*.

---

## Q8 — Cuatrimestre 8

### 8.1 Programación para ciencia de datos **[Diplomado 5: Aplicaciones para ciencia de datos]**
- **What It Covers:** Vectorized array computing (NumPy broadcasting), tabular data manipulation (Pandas / Polars), lazy vs. eager evaluation, functional transforms, memory optimization (dtypes, chunking), reproducible pipeline scripts.
- **Core Concept (Vectorization vs. Python Loops):** Replacing interpreted element-wise Python loops with contiguous C/SIMD memory operations yields $50\times$–$1000\times$ speedups.
- **Modern Use:** Building clean, modular ETL and feature-engineering libraries (`pipelines/features.py`) rather than monolithic fragile notebooks.

---

### 8.2 Ingeniería de requerimientos\* (Online)
- **What It Covers:** Functional vs. non-functional requirements (latency, throughput, uptime, privacy, interpretability), stakeholder elicitation, use cases/user stories, acceptance criteria, traceability, data contracts.
- **Origin:** Winston Royce (1970, software lifecycle); IEEE 830 / ISO 29148 requirements engineering standards.
- **Modern Use:** Defining an ML/Data project **SLA** *before* modeling: e.g., *"Fraud score API must return in $<50\text{ms}$ p99 with $\ge 90\%$ recall at $\le 2\%$ false positive rate, logging all predictions for audit."*

---

### 8.3 Modelado y analítica de datos avanzada\* **[Diplomado 4 / Online]**
- **What It Covers:** High-dimensional feature spaces, nonlinear manifold/kernel methods, advanced clustering (DBSCAN, GMMs/EM), anomaly detection, survival/uplift modeling, causal inference fundamentals (propensity scores, DiD).
- **Core Formula (Gaussian Mixture / Expectation–Maximization Log-Likelihood & Difference-in-Differences):**
  $$\hat{\tau}_{\text{DiD}} = (\bar{Y}_{\text{treat, post}} - \bar{Y}_{\text{treat, pre}}) - (\bar{Y}_{\text{ctrl, post}} - \bar{Y}_{\text{ctrl, pre}})$$
- **Modern Use:** Separating **correlation from causal impact** in marketing campaigns, pricing experiments, and public-policy interventions when randomized A/B tests aren't possible.

---

### 8.4 Sistemas complejos **[Diplomado 4: Modelado computacional y de datos — Complete]**
- **What It Covers:** Complex networks (degree distributions, power laws, small-world Watts–Strogatz, scale-free Barabási–Albert), centrality metrics (betweenness, eigenvector/PageRank), community detection, Agent-Based Modeling (ABM), emergence & tipping points.
- **Core Formulas:**
  - **Scale-Free Degree Distribution:** $P(k) \sim k^{-\gamma}$
  - **Clustering Coefficient & PageRank:**
    $$PR(u) = \frac{1-d}{N} + d \sum_{v \in B_u} \frac{PR(v)}{L(v)}$$
- **Origin:** Duncan Watts & Steven Strogatz (1998); Albert-László Barabási & Réka Albert (1999); Sergey Brin & Larry Page (1998, PageRank).
- **Modern Use:** Fraud rings in fintech, viral diffusion & influencer networks in marketing, supply-chain systemic fragility, and epidemiology.

---

### 8.5 Investigación de operaciones y optimización
- **What It Covers:** Linear Programming (LP), Simplex algorithm, Duality, Integer/Mixed-Integer Programming (MILP), network flows (shortest path, max-flow min-cut), nonlinear convex optimization, KKT conditions.
- **Core Formulations:**
  - **Linear Program (Standard Form):**
    $$\min_{\mathbf{x}} \mathbf{c}^T\mathbf{x} \quad \text{s.t. } A\mathbf{x} \le \mathbf{b},\; \mathbf{x} \ge \mathbf{0}$$
  - **KKT Stationarity & Complementary Slackness (Nonlinear Inequality Constraints $g_i(\mathbf{x}) \le 0$):**
    $$\nabla f(\mathbf{x}^*) + \sum_i \mu_i \nabla g_i(\mathbf{x}^*) = \mathbf{0}, \qquad \mu_i g_i(\mathbf{x}^*) = 0,\; \mu_i \ge 0$$
- **Origin:** Leonid Kantorovich (1939, resource allocation, Nobel Prize); George Dantzig (1947, Simplex method for US Air Force logistics); Kuhn & Tucker (1951, KKT conditions).
- **Modern Use:** **Prescriptive analytics**—airline crew scheduling, delivery vehicle routing (VRP), warehouse inventory allocation, ad-budget bidding, and deriving **Support Vector Machines**.
- **Code Integration (Python `scipy.optimize` / Julia `JuMP`):**
  ```python
  from scipy.optimize import linprog
  # Minimize c^T x subject to A_ub x <= b_ub, x >= 0
  res = linprog(c=[-3, -5], A_ub=[[1, 0], [0, 2], [3, 2]], b_ub=[4, 12, 18])
  ```

---

## Q9 — Cuatrimestre 9

### 9.1 Programación para ciencia de datos avanzada **[Diplomado 5: Aplicaciones para ciencia de datos]**
- **What It Covers:** Software packaging (`pyproject.toml`, modules), type safety (`typing`/Pydantic), logging, profiling & memory optimization, parallel/async execution, reproducible environments (`uv`/Docker), automated testing (`pytest`) of data transformations.
- **Modern Use:** Elevating DS code into reliable production Python packages ready to be wrapped into microservices in Q10.

---

### 9.2 Inteligencia artificial **[Diplomado 6: Aprendizaje automático y profundo]**
- **What It Covers:** Intelligent agents, uninformed search (BFS, DFS, UCS), informed heuristic search ($A^*$), adversarial game search (Minimax, Alpha–Beta pruning), Constraint Satisfaction Problems (CSPs), propositional/first-order logic inference, planning, MDPs & Value Iteration.
- **Core Formulas:**
  - **$A^*$ Evaluation Function ($h(n)$ admissible $\implies$ optimal):**
    $$f(n) = g(n) + h(n)$$
  - **Bellman Optimality Equation (MDPs):**
    $$V^*(s) = \max_{a} \sum_{s'} P(s' \mid s, a)\Big[R(s,a,s') + \gamma V^*(s')\Big]$$
- **Origin:** Dartmouth Workshop (1956, John McCarthy, Marvin Minsky); Hart, Nilsson & Raphael (1968, $A^*$); Richard Bellman (1957, Dynamic Programming & Bellman equation).
- **Modern Use:** Route planning, automated scheduling/SAT solvers, game AI, robotics planning, and **Reinforcement Learning / RLHF** used to align modern LLMs.

---

### 9.3 Bases de datos no relacionales **[Diplomado 3: Gestión de bases de datos]**
- **What It Covers:** CAP & PACELC theorems, Document stores (MongoDB), Key–Value stores (Redis/DynamoDB), Wide-Column stores (Cassandra), Graph DBs (Neo4j), Vector Databases (pgvector/Qdrant/Milvus), eventual consistency, sharding & replication.
- **Core Principle (CAP Theorem):** In the presence of a network **P**artition, a distributed datastore must choose between **C**onsistency (linearizability) and **A**vailability.
- **Origin:** Eric Brewer (2000 CAP conjecture), proved by Gilbert & Lynch (2002); fueled by Google Bigtable (2006) & Amazon Dynamo (2007).
- **Modern Use:**
  - **Redis:** low-latency feature stores & API caching.
  - **MongoDB:** flexible JSON telemetry/events.
  - **Neo4j:** fraud/knowledge graphs.
  - **Vector DBs:** storing dense embeddings for **LLM RAG pipelines** (Q11).

---

### 9.4 Cómputo en la nube\* (Online)
- **What It Covers:** Virtualization & containers (Docker), IaaS / PaaS / SaaS / Serverless, Object Storage (S3/GCS), VPC networking, IAM least-privilege security, managed data/ML services, Infrastructure as Code (Terraform), FinOps cost awareness.
- **Core Reliability Formula (Serial vs. Redundant Availability):**
  $$A_{\text{serial}} = \prod_i A_i, \qquad A_{\text{parallel}} = 1 - \prod_i (1 - A_i)$$
- **Origin:** Utility computing vision (John McCarthy, 1961) realized via AWS EC2/S3 (2006) and Linux cgroups/Docker containers (2013).
- **Modern Use:** Every modern Data Warehouse, Spark cluster (Q10), ML training GPU, and FastAPI inference endpoint runs in the cloud.
