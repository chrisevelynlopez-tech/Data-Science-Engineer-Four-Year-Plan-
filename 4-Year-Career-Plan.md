# 4-Year Career & Engineering Blueprint: Ingeniería en Ciencia de Datos (UNITEC)

> **Source Baseline:** UNITEC *Ingeniería en Ciencia de Datos* — 4-Year Plan (*Modalidad Mixta – En Línea/Virtual*, 12 *cuatrimestres*, 50 curricular courses + 6 mandatory extracurricular English levels = **56 total subjects**, **6 stackable Diplomados** requiring a minimum **8.0 average** per color-coded block).

---

## 1. The Whole Architecture: How the Parts Connect

Most students experience a university curriculum as 56 disconnected classes. In reality, this 4-year program is a **layered engineering system** designed to turn mathematical intuition and software engineering into production data systems that drive organizational decisions (*Perfil de Egreso*).

```mermaid
flowchart TB
    subgraph L1["Layer 1: Quantitative & Algorithmic Foundation (Q1-Q6)"]
        M1["Linear Algebra & Geometry (Q1-Q2)"]
        M2["Calculus, DiffEq & Numerical Methods (Q2-Q6)"]
        M3["Discrete Math (Q2)"]
        P1["Diplomado 1: Programación (Q3-Q5)"]
    end

    subgraph L2["Layer 2: Statistical & Data Infrastructure Spine (Q4-Q10)"]
        S1["Diplomado 2: Procesos estadísticos (Q4-Q7)"]
        D1["Diplomado 3: Gestión de bases de datos (Q6-Q7, Q9-Q10)"]
        C1["Diplomado 4: Modelado computacional y de datos (Q6-Q8)"]
        O1["Optimization & Ops Research (Q8)"]
    end

    subgraph L3["Layer 3: Intelligence, Cloud & Production Engineering (Q8-Q12)"]
        ML1["Diplomado 6: Aprendizaje automático y profundo (Q9-Q12)"]
        APP1["Diplomado 5: Aplicaciones para ciencia de datos (Q8-Q12)"]
        SYS1["Cloud (Q9), IoT (Q10), InfoSec (Q12), Parallel Compute (Q12)"]
    end

    subgraph L4["Layer 4: Decision-Making, Business, Ethics & Global Reach (Q1-Q12)"]
        B1["Communication, Design Thinking, Data Viz, Business Strategy, Tech PM"]
        E1["Humanism, Sustainability & Inglés I-VI"]
    end

    M1 --> ML1
    M1 --> C1
    M2 --> O1
    M2 --> C1
    M2 --> ML1
    M3 --> P1
    M3 --> S1
    M3 --> D1
    P1 --> D1
    P1 --> APP1
    P1 --> SYS1
    S1 --> C1
    S1 --> ML1
    D1 --> APP1
    D1 --> SYS1
    C1 --> ML1
    O1 --> ML1
    ML1 --> APP1
    SYS1 --> APP1
    B1 --> APP1
    E1 --> APP1
```

### The Five Core Feedback Loops Across the 4 Years

1. **The Mathematical Spine → ML & Simulation Engine**
   - `Geometría 2D/3D` + `Espacios y transformaciones lineales` (Q1–Q2) build the vector-space geometry behind embeddings, PCA/SVD, and tensor operations in `Redes neuronales` (Q11) and `Aprendizaje profundo` (Q12).
   - `Cálculo diferencial` (Q2) → `Integral` (Q3) → `Varias variables` (Q4) → `Ecuaciones diferenciales` (Q5) → `Métodos numéricos*` (Q6) give you gradients, Hessians, numerical stability, and dynamical systems, feeding `Sistemas no lineales` (Q7), `Investigación de operaciones y optimización` (Q8), and backpropagation.
   - `Matemáticas discretas` (Q2) feeds graph theory, combinatorics, and asymptotic analysis into `Estructura de datos` (Q4), relational algebra in `Modelos de bases de datos` (Q6), and sample spaces in `Modelos probabilísticos` (Q4).

2. **Software Engineering → Production Data Systems**
   - You do **not** start with `pandas` in a notebook. You spend Q3–Q5 mastering programming fundamentals, data structures, and advanced programming (*Diplomado 1*) so that by Q8–Q10 (*Diplomado 5*), you write maintainable, testable, object-oriented and distributed applications rather than brittle scripts.

3. **Probability & Statistics → Computational Modeling → Machine Learning**
   - Probability (Q4) → Statistical inference & regression (Q5) → Advanced multivariate/Bayesian modeling (Q6) → Stochastic processes & time series (Q7) (*Diplomado 2*).
   - Combined with `Modelado computacional` (Q6) and `Sistemas complejos` (Q8) (*Diplomado 4*), this prevents you from treating ML (*Diplomado 6*, Q9–Q12) as a black box.

4. **Data Persistence → Distributed Big Data & Cloud**
   - Relational modeling (Q6) → Database administration & warehousing (Q7) → NoSQL (Q9) → Big Data volume management (Q10) (*Diplomado 3*) connects directly to `Cómputo en la nube*` (Q9), `Internet de las cosas*` (Q10), `Cómputo paralelo` (Q12), and `Seguridad de tecnología de información` (Q12).

5. **Human Communication, Strategy & English → Organizational Impact**
   - `Comunicación oral y escrita` (Q1) → `Pensamiento para el diseño e innovación` (Q3) → `Comunicación y visualización de datos` (Q5) → `Estrategia y modelos de negocio*` (Q7) → `Ingeniería de requerimientos*` (Q8) → `Gestión de proyectos de tecnología*` (Q11), backed by **Inglés I–VI¹** (Q1–Q6) and ethics (`Ciencia y técnica con humanismo*`, `Responsabilidad social y sustentabilidad*`). This is how technical work translates into executive decisions and high-compensation international roles.

---

## 2. The 6 Stackable *Diplomados* (≥ 8.0 GPA Strategy)

From Page 7 of the program guide: achieving a **minimum average of 8.0** in each color-coded block earns a formal **Diplomado**. Target an **8.5–9.0+ overall GPA**—this simultaneously protects any **UNITEC academic scholarship** (*Beca académica de primer ingreso*, renewed each cycle) and guarantees all 6 *diplomados*.

| # | Diplomado Title | Exact Courses (Cuatrimestre) | Count | Role in the Whole System | Flagship Portfolio Proof |
|---|---|---|---|---|---|
| 1 | **Programación** | `Fundamentos de programación` (Q3)<br>`Estructura de datos` (Q4)<br>`Programación avanzada` (Q5) | 3 | Software engineering discipline, algorithms, memory/complexity, OOP & design patterns | CLI/library package in Python & Java with unit tests, clean data structures, and GitHub CI |
| 2 | **Procesos estadísticos** | `Modelos probabilísticos` (Q4)<br>`Modelos estadísticos` (Q5)<br>`Modelos estadísticos avanzados` (Q6)<br>`Procesos estocásticos` (Q7) | 4 | Uncertainty quantification, hypothesis testing, GLMs, Bayesian inference, Markov & time-series modeling | End-to-end statistical inference & forecasting report (Python + R) with reproducible notebooks |
| 3 | **Gestión de bases de datos** | `Modelos de bases de datos` (Q6)<br>`Gestión de bases de datos` (Q7)<br>`Bases de datos no relacionales` (Q9)<br>`Manejo de grandes volúmenes de datos` (Q10) | 4 | Data modeling, SQL optimization, NoSQL architectures, and distributed big-data storage/ETL | Polyglot data warehouse + Lakehouse pipeline (PostgreSQL + MongoDB/Redis + Spark/Scala) |
| 4 | **Modelado computacional y de datos** | `Modelado computacional` (Q6)<br>`Modelado y analítica de datos` (Q7)<br>`Sistemas no lineales` (Q7)<br>`Modelado y analítica de datos avanzada*` (Q8)<br>`Sistemas complejos` (Q8) | 5 | Numerical simulation, dynamical/nonlinear systems, agent-based models, and advanced analytics | High-performance simulation & complex-systems analytics engine (Python/Julia) |
| 5 | **Aplicaciones para ciencia de datos** | `Programación para ciencia de datos` (Q8)<br>`Programación para ciencia de datos avanzada` (Q9)<br>`Ingeniería de aplicaciones para ciencia de datos` (Q10)<br>`Ciencia de datos en el sector público` (Q11)<br>`Ciencia de datos en el sector privado` (Q12) | 5 | Packaging models into APIs, dashboards, and domain-specific public/private decision products | Two deployed full-stack data products (FastAPI/Docker + Cloud): 1 Public/Health, 1 Private/Commercial |
| 6 | **Aprendizaje automático y profundo** | `Inteligencia artificial` (Q9)<br>`Aprendizaje automático` (Q10)<br>`Procesamiento de lenguaje natural` (Q11)<br>`Redes neuronales` (Q11)<br>`Aprendizaje profundo` (Q12) | 5 | Classical AI search/reasoning, supervised/unsupervised ML, NLP/LLMs, neural architectures, deep learning | Production ML + Deep Learning/NLP system with experiment tracking, evaluation, and latency benchmarks |

*(Note: 26 of the 50 curricular courses belong directly to the 6 Diplomados. The remaining 24 curricular courses + 6 English courses form the mathematical, cloud/systems, security, business, and humanities backbone that holds the 6 tracks together.)*

---

## 3. Multi-Language Mastery Roadmap

Page 3 explicitly identifies **Python, R, Julia, Java, and Scala** (plus SQL implied by the database track). Trying to learn all five at once causes shallow fluency. Map each language to the exact *cuatrimestres* where its paradigm shines:

| Language | Primary Activation Window | Why This Language Here | Target Competency |
|---|---|---|---|
| **Python** | Q3 → Q12 (Continuous backbone) | General programming, data manipulation, ML, NLP, DL, FastAPI services | Production-grade Python (typing, pytest, async APIs, PyTorch/scikit-learn/Polars) |
| **Java** | Q4 → Q5 (`Estructura de datos`, `Programación avanzada`) | Strict typing, OOP architecture, memory & JVM fundamentals | Solid OOP, collections, concurrency basics, JVM fluency (bridges to Scala) |
| **SQL** | Q6 → Q10 (`Modelos de BD` → `Grandes volúmenes`) | Relational algebra, query planning, window functions, warehousing | Advanced analytical SQL, indexing, partitioning, dbt-style modeling |
| **R** | Q5 → Q7 (`Modelos estadísticos`, `Avanzados`, `Estocásticos`) | Unmatched statistical inference, GLMs, econometrics, demographic/health stats | `tidyverse`, statistical modeling, R Markdown/Quarto analytical reports |
| **Julia** | Q6 → Q8 (`Métodos numéricos*`, `Modelado computacional`, `Sistemas no lineales`, `Optimización`) | C-speed numerical computing, DiffEq solvers, mathematical optimization | `DifferentialEquations.jl`, `JuMP.jl`, vectorized scientific computing |
| **Scala** | Q10 → Q12 (`Grandes volúmenes`, `Cómputo paralelo`) | Native language of Apache Spark and functional distributed data engineering | Spark DataFrames/RDDs, functional pipelines, distributed transformations |

---

## 4. Year-by-Year & Cuatrimestre-by-Cuatrimestre Execution Plan

Legend:
- `*` = Online course (*Asignaturas a cursar en línea*)
- `¹` = Mandatory extracurricular (*Materia extracurricular obligatoria*)
- `[D1–D6]` = Diplomado track membership

---

### YEAR 1 (Q1–Q3): Mathematical Rigor, First Principles & Habits
**Primary Goal:** Build an unbreakable math + English + workflow foundation so Years 2–4 don't bottleneck on algebra, calculus, or reading technical docs.

#### Q1 (Cuatrimestre 1)
- **Courses:**
  1. `Fundamentos de ciencia de datos*` *(Online — overview of the field & lifecycle)*
  2. `Geometría analítica vectorial en 2D` *(Vectors, dot products, projections)*
  3. `Álgebra para ciencias` *(Systems, matrices, polynomials, algebraic manipulation)*
  4. `Comunicación oral y escrita` *(Technical writing & clear argumentation)*
  5. `Inglés I¹` *(Mandatory extracurricular)*
- **How Parts Connect:** 2D vectors and algebra are the literal building blocks of feature spaces and linear regression. `Comunicación` trains you to explain quantitative ideas clearly.
- **Outside-Class Execution:**
  - Set up Git, GitHub, VS Code, Linux/WSL2 terminal, and Markdown note-taking.
  - Because `Fundamentos de ciencia de datos*` is online (`*`), establish a strict weekly schedule (treat online classes like synchronous lectures).
  - Read English technical articles daily to accelerate beyond `Inglés I¹`.

#### Q2 (Cuatrimestre 2)
- **Courses:**
  1. `Matemáticas discretas` *(Logic, sets, relations, graphs, induction, combinatorics)*
  2. `Cálculo diferencial para ciencias` *(Limits, derivatives, rates of change, optimization)*
  3. `Espacios y transformaciones lineales` *(Vector spaces, bases, eigenvalues, matrix maps)*
  4. `Geometría analítica vectorial en 3D` *(3D planes, surfaces, cross products, spatial geometry)*
  5. `Inglés II¹` *(Mandatory extracurricular)*
- **How Parts Connect:** **Most critical math term of the degree.** `Espacios y transformaciones lineales` + `Cálculo diferencial` + `3D` are the exact toolkit behind gradient descent, PCA, and neural layers. `Matemáticas discretas` unlocks algorithms and databases.
- **Outside-Class Execution:**
  - Visualize linear transformations and derivatives geometrically (e.g., 3Blue1Brown *Essence of Linear Algebra* & *Calculus*).
  - Start light Python scripting (variables, loops, functions) so Q3 `Fundamentos de programación` is effortless.

#### Q3 (Cuatrimestre 3)
- **Courses:**
  1. `Fundamentos de programación` **[D1: Programación]**
  2. `Cálculo integral para ciencias` *(Integrals, areas, probability density accumulation)*
  3. `Pensamiento para el diseño e innovación` *(Human-centered problem framing)*
  4. `Ciencia y técnica con humanismo*` *(Online — ethics and societal role of tech)*
  5. `Inglés III¹` *(Mandatory extracurricular)*
- **How Parts Connect:** First Diplomado course begins (`Fundamentos de programación`). Integral calculus prepares you for continuous probability distributions in Q4. Design thinking trains you to define the *right problem* before writing code.
- **Outside-Class Execution:**
  - **Year 1 Capstone Project:** Build a clean, Git-versioned CLI mathematical & exploratory data tool in Python (e.g., matrix solver + basic CSV profiler) with documented README.
  - Target **≥ 8.5** in Q3 to lock in the start of **D1**.

---

### YEAR 2 (Q4–Q6): Software Craft, Statistical Inference & Data Persistence
**Primary Goal:** Transition from student scripts to structured software, statistical reasoning, and database modeling—and land your **first part-time/junior analytical role** by Q5–Q6.

#### Q4 (Cuatrimestre 4)
- **Courses:**
  1. `Estructura de datos` **[D1: Programación]** *(Arrays, linked lists, trees, graphs, hash maps, complexity)*
  2. `Cálculo en varias variables` *(Partial derivatives, gradients, Jacobians, multiple integrals)*
  3. `Modelos probabilísticos` **[D2: Procesos estadísticos]** *(Probability spaces, Bayes, distributions)*
  4. `Responsabilidad social y sustentabilidad*` *(Online — ESG, sustainable systems)*
  5. `Inglés IV¹` *(Mandatory extracurricular)*
- **How Parts Connect:** `Cálculo en varias variables` + `Modelos probabilísticos` fuse together into continuous multivariate probability & optimization. `Estructura de datos` uses Q2 `Matemáticas discretas` to make code fast and memory-aware.
- **Outside-Class Execution:**
  - Implement core data structures in Python and/or Java; solve 2–3 algorithmic problems/week (arrays, hash maps, trees, graphs).
  - Practice deriving gradients by hand and verifying numerically.

#### Q5 (Cuatrimestre 5)
- **Courses:**
  1. `Programación avanzada` **[D1: Programación]** *(OOP, design patterns, modularity, error handling, testing)*
  2. `Ecuaciones diferenciales` *(ODEs, dynamic rates, stability)*
  3. `Modelos estadísticos` **[D2: Procesos estadísticos]** *(Sampling, estimation, hypothesis tests, linear regression)*
  4. `Comunicación y visualización de datos` *(Visual perception, dashboards, executive storytelling)*
  5. `Inglés V¹` *(Mandatory extracurricular)*
- **How Parts Connect:** Completing `Programación avanzada` finishes **Diplomado 1 (Programación)**! Meanwhile, `Modelos estadísticos` + `Comunicación y visualización de datos` give you the core **Data Analyst** skillset right at the midpoint of Year 2.
- **Outside-Class Execution:**
  - Introduce **R** for statistical modeling alongside Python (`matplotlib`/`seaborn`/`plotly` + Power BI or Tableau/Looker Studio).
  - **Portfolio Project #1 (BI & Statistical Analysis):** Analyze a real public Mexican/global dataset (e.g., INEGI demographic or public health data), run hypothesis tests + regression, and publish an interactive dashboard + executive brief.
  - **Career Trigger:** Apply via **UNITEC Bolsa de Trabajo de Medio Tiempo** and external boards for **Junior Data Analyst / BI Intern** roles (part-time, compatible with *Modalidad Mixta*).

#### Q6 (Cuatrimestre 6)
- **Courses:**
  1. `Modelos de bases de datos` **[D3: Gestión de bases de datos]** *(ER diagrams, normalization, relational algebra)*
  2. `Métodos numéricos*` *(Online — root finding, interpolation, numerical integration, matrix solvers)*
  3. `Modelos estadísticos avanzados` **[D2: Procesos estadísticos]** *(GLMs, ANOVA, multivariate methods)*
  4. `Modelado computacional` **[D4: Modelado computacional y de datos]** *(Simulation, discrete/continuous computational models)*
  5. `Inglés VI¹` *(Mandatory extracurricular — final English level)*
- **How Parts Connect:** Two new Diplomados launch here (**D3 Databases** and **D4 Computational Modeling**). `Métodos numéricos*` turns Q2–Q5 pure math into executable algorithms (using **Julia** and NumPy/SciPy). Finishing `Inglés VI¹` completes your formal English track—aim for B2+/C1 technical fluency.
- **Outside-Class Execution:**
  - Master SQL joins, CTEs, window functions, and schema normalization (PostgreSQL).
  - **Year 2 Capstone Project:** Build a normalized PostgreSQL database + Julia/Python numerical simulation + R/Python statistical audit notebook, all in one clean GitHub repo.
  - Verify GPA ≥ 8.0 across **D1** (complete!) and on track for **D2, D3, D4**.

---

### YEAR 3 (Q7–Q9): Systems Thinking, Optimization, Cloud & AI Foundations
**Primary Goal:** Bridge from analyst to **Data Scientist / Data Engineer**—combining stochastic modeling, complex systems, business requirements, cloud architecture, and initial AI/NoSQL engineering.

#### Q7 (Cuatrimestre 7)
- **Courses:**
  1. `Gestión de bases de datos` **[D3: Gestión de bases de datos]** *(SQL tuning, indexing, transactions, warehousing)*
  2. `Procesos estocásticos` **[D2: Procesos estadísticos]** *(Markov chains, Poisson processes, queueing, time series)*
  3. `Modelado y analítica de datos` **[D4: Modelado computacional y de datos]** *(End-to-end analytical modeling workflows)*
  4. `Sistemas no lineales` **[D4: Modelado computacional y de datos]** *(Chaos, bifurcations, nonlinear dynamics)*
  5. `Estrategia y modelos de negocio*` *(Online — unit economics, KPIs, competitive strategy)*
- **How Parts Connect:** Completing `Procesos estocásticos` finishes **Diplomado 2 (Procesos estadísticos)**! `Estrategia y modelos de negocio*` anchors your models to ROI, churn, LTV, and operational KPIs so you solve problems businesses actually value.
- **Outside-Class Execution:**
  - Build a stochastic demand/churn or queueing simulation tied to business unit economics (`Estrategia`).
  - Earn an industry SQL/Data Warehousing credential or complete an intermediate cloud fundamentals cert (e.g., AWS Cloud Practitioner / GCP Associate prep).

#### Q8 (Cuatrimestre 8)
- **Courses:**
  1. `Programación para ciencia de datos` **[D5: Aplicaciones para ciencia de datos]** *(Vectorized pipelines, clean data APIs)*
  2. `Ingeniería de requerimientos*` *(Online — functional/non-functional specs, stakeholder discovery)*
  3. `Modelado y analítica de datos avanzada*` **[D4: Modelado computacional y de datos]** *(Online)*
  4. `Sistemas complejos` **[D4: Modelado computacional y de datos]** *(Networks, emergence, agent-based modeling)*
  5. `Investigación de operaciones y optimización` *(Linear/integer programming, simplex, network flows)*
- **How Parts Connect:** Completing `Modelado y analítica de datos avanzada*` + `Sistemas complejos` finishes **Diplomado 4 (Modelado computacional y de datos)**! Meanwhile, **D5** begins, and `Investigación de operaciones` gives you prescriptive analytics (*what action to take*, not just *what will happen*).
- **Outside-Class Execution:**
  - Use **Julia (`JuMP.jl`)** or Python (`OR-Tools` / `PuLP`) to solve a real routing, scheduling, or inventory optimization problem.
  - Write formal requirement specs (`Ingeniería de requerimientos*`) before coding your projects—this is a massive differentiator in technical interviews.
  - **Career Trigger:** Upgrade from Analyst/Intern to **Junior Data Scientist / Junior Data Engineer** (part-time or full-time flexible).

#### Q9 (Cuatrimestre 9)
- **Courses:**
  1. `Programación para ciencia de datos avanzada` **[D5: Aplicaciones para ciencia de datos]** *(Modular pipelines, packaging, performance)*
  2. `Inteligencia artificial` **[D6: Aprendizaje automático y profundo]** *(Search, heuristics, knowledge representation, reasoning)*
  3. `Bases de datos no relacionales` **[D3: Gestión de bases de datos]** *(Document, key-value, columnar, graph DBs)*
  4. `Cómputo en la nube*` *(Online — IaaS/PaaS, containers, object storage, serverless, cloud IAM)*
- **How Parts Connect:** **D6 (ML & Deep Learning)** launches with `Inteligencia artificial`. Simultaneously, `Bases de datos no relacionales` + `Cómputo en la nube*` teach you where unstructured data and deployed models actually live.
- **Outside-Class Execution:**
  - Learn Docker, Linux containers, and deploy a REST API (FastAPI) backed by a NoSQL store (MongoDB/Redis) + Cloud object storage (S3/GCS).
  - **Year 3 Capstone Project:** Cloud-deployed analytical & optimization service with formal requirements doc, SQL + NoSQL hybrid storage, and automated tests.

---

### YEAR 4 (Q10–Q12): Big Data, Deep Learning, Production Security & Domain Capstones
**Primary Goal:** Operate at **production scale**—big data clusters, IoT streams, ML/NLP/Deep Learning, cybersecurity, and real-world public & private sector deployments—graduating with **6 Diplomados** and **1.5–2+ years of work experience**.

#### Q10 (Cuatrimestre 10)
- **Courses:**
  1. `Internet de las cosas*` *(Online — sensors, MQTT/telemetry, edge-to-cloud streaming)*
  2. `Aprendizaje automático` **[D6: Aprendizaje automático y profundo]** *(Supervised/unsupervised ML, ensembles, validation, regularization)*
  3. `Manejo de grandes volúmenes de datos` **[D3: Gestión de bases de datos]** *(Distributed storage, Spark, batch/stream processing)*
  4. `Ingeniería de aplicaciones para ciencia de datos` **[D5: Aplicaciones para ciencia de datos]** *(MLOps basics, APIs, CI/CD, reproducibility)*
- **How Parts Connect:** Completing `Manejo de grandes volúmenes de datos` finishes **Diplomado 3 (Gestión de bases de datos)**! This term is the operational heart of modern Data/ML Engineering: IoT streams → Big Data (Spark/**Scala** & PySpark) → `Aprendizaje automático` → `Ingeniería de aplicaciones`.
- **Outside-Class Execution:**
  - Implement a Spark/Scala (or PySpark) ETL pipeline ingesting simulated IoT/event streams into a Lakehouse, feeding a tracked ML model (MLflow), served via FastAPI + Docker.
  - Lock in rigorous cross-validation, data-leakage prevention, and drift monitoring habits.

#### Q11 (Cuatrimestre 11)
- **Courses:**
  1. `Ciencia de datos en el sector público` **[D5: Aplicaciones para ciencia de datos]** *(Public policy, health, demographics, open data)*
  2. `Procesamiento de lenguaje natural` **[D6: Aprendizaje automático y profundo]** *(Tokenization, embeddings, transformers, LLMs, RAG)*
  3. `Redes neuronales` **[D6: Aprendizaje automático y profundo]** *(MLPs, backprop, CNNs/RNNs, regularization, PyTorch)*
  4. `Gestión de proyectos de tecnología*` *(Online — Agile/Scrum, roadmaps, risk, delivery)*
- **How Parts Connect:** `Redes neuronales` + `Procesamiento de lenguaje natural` unify your linear algebra (Q1–Q2), multivariable calculus (Q4), and ML (Q10) into modern deep learning and language systems. `Ciencia de datos en el sector público` aligns with Page 4's **Health** and **Demographic** career domains.
- **Outside-Class Execution:**
  - **Flagship Public-Sector Portfolio Project:** Build an NLP + spatial/demographic analytics app (e.g., analyzing public health records, transit complaints, or open government procurement data) managed with Agile sprints (`Gestión de proyectos*`).
  - Target an AWS/GCP Data Engineer or ML Specialty certification if applying to multinational teams.

#### Q12 (Cuatrimestre 12)
- **Courses:**
  1. `Seguridad de tecnología de información` *(Encryption, IAM, data privacy, secure pipelines, OWASP)*
  2. `Ciencia de datos en el sector privado` **[D5: Aplicaciones para ciencia de datos]** *(Production, marketing, commercial optimization)*
  3. `Aprendizaje profundo` **[D6: Aprendizaje automático y profundo]** *(Advanced DL architectures, vision/multimodal, fine-tuning, scaling)*
  4. `Cómputo paralelo` *(Multithreading, multiprocessing, GPU/CUDA concepts, distributed compute)*
- **How Parts Connect:** Finishing Q12 completes **Diplomado 5 (Aplicaciones)** and **Diplomado 6 (Aprendizaje automático y profundo)**—all **6 Diplomados**! `Cómputo paralelo` unlocks distributed training and high-throughput inference; `Seguridad de tecnología de información` ensures GDPR/LFPDPPP compliance and secure production systems; `Sector privado` connects to Page 4's **Commercial, Production & Marketing** sectors.
- **Outside-Class Execution:**
  - **Flagship Private-Sector Capstone:** End-to-end commercial ML/Deep Learning application (e.g., demand forecasting + NLP customer intelligence or computer-vision quality inspection) running on parallel/cloud compute with RBAC/encryption and full ROI documentation.
  - **Graduation Target:** Transition from intern/junior into **Mid-Level Data Scientist, Machine Learning Engineer, or Data Engineer** with 6 official *diplomados*, bilingual fluency, and 3–4 production-grade repositories.

---

## 5. Career Target Mapping (Page 4 Sectors → Role Specialization)

By Year 4, your 6 *diplomados* allow you to pivot into whichever role pays best and fits your strengths:

| Target Career Path | Strongest Diplomado Pillars | Target Sectors (PDF Page 4) | Key Differentiation Over Bootcamp Grads |
|---|---|---|---|
| **Machine Learning / AI Engineer** | D1 (Prog) + D5 (Apps) + D6 (ML/DL) + Q9 Cloud + Q12 Parallel | Public & Private ML Algorithms, Commercial AI | Deep math spine (Linear Algebra, Multivariable Calc, Numerical Methods) + software & cloud engineering |
| **Data Engineer / Big Data Architect** | D1 (Prog) + D3 (Databases) + D5 (Apps) + Q9 Cloud + Q10 IoT + Q12 Parallel/Sec | Private Sector Production/Commercial, Health Data Pipelines | Polyglot SQL + NoSQL + Spark/Scala + Security + Cloud infrastructure |
| **Data Scientist / Decision Scientist** | D2 (Stats) + D4 (Modeling) + D5 (Apps) + D6 (ML) + Q7 Strategy + Q8 Ops Research | Marketing Consumer Behavior, Health, Demographic & Policy | Rigorous statistical inference (`R`/Python), stochastic processes, complex systems, and optimization |

---

## 6. Operational Guardrails & Risk Mitigation

1. **The "Online Course Drift" Trap (`*` Courses):** 10 courses are online (`*`), including critical ones like `Fundamentos de ciencia de datos*` (Q1), `Métodos numéricos*` (Q6), `Modelado avanzado*` (Q8), and `Cómputo en la nube*` (Q9). Treat every `*` course as having two fixed 90-minute calendar blocks per week so they never pile up before finals.
2. **The 8.0 Diplomado Threshold:** One bad grade (e.g., 6.0) in a 3-course Diplomado like **Programación** (D1) forces you to average **9.0** in the other two just to hit 8.0. Protect Q3–Q5 grades fiercely.
3. **Math Bottleneck Prevention (Q1–Q6):** Never memorize formulas passively. Every math topic in Q1–Q6 should be coded at least once in Python/Julia (e.g., implement Gaussian elimination, gradient descent, Monte Carlo integration, and a Markov chain from scratch).
4. **English I–VI¹ as a Multiplier:** Do not treat `Inglés I–VI¹` as a checkbox. Bilingual engineers in Mexico/LATAM accessing US/global remote or multinational teams earn significantly higher compensation and read primary ML research months/years before translations appear.
5. **Anti-"Tutorial Hell" Rule:** From Q5 onward, follow the **1:1 Rule**—for every course or tutorial, build one original mini-project using messy, non-toy data, pushed to GitHub with tests, documentation, and a 3-bullet business takeaway.
