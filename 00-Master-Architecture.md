# Master Architecture & Knowledge Dictionary — Ingeniería en Ciencia de Datos (4-Year Plan)

> **Purpose:** This folder is a complete, first-principles **architecture and technical dictionary** of the 4-year UNITEC *Ingeniería en Ciencia de Datos* curriculum (50 curricular subjects across 12 *cuatrimestres*, excluding the 6 English levels). Every concept is mapped by **what it covers → exact formulas → historical origin → modern industry use → code integration → why it sits in that exact position**.

---

## 1. How the Entire Curriculum Compiles Into One Engineer

Think of the 4-year degree as a **compiler pipeline** with 5 stages. Skipping or memorizing a stage without understanding its connections leaves gaps when building production systems:

```mermaid
flowchart TD
    S1["Stage 1: Mathematical & Logical Primitives (Q1-Q4)<br/>2D/3D Geometry, Algebra, Linear Spaces, Discrete Math, Calc I-III"]
    S2["Stage 2: Computational & Statistical Core (Q3-Q7)<br/>Programming -> Data Structures -> Adv. Prog | Prob -> Stats -> Stochastic | DiffEq -> Numerical Methods"]
    S3["Stage 3: Persistence, Optimization & Complex Modeling (Q6-Q9)<br/>ER/SQL -> NoSQL -> Big Data | Comp Modeling -> Nonlinear/Complex Systems | Ops Research"]
    S4["Stage 4: AI, Deep Learning & Cloud/IoT Systems (Q9-Q12)<br/>AI -> ML -> NLP -> Neural Nets -> Deep Learning | Cloud -> IoT -> Parallel Compute"]
    S5["Stage 5: Production Delivery, Strategy & Governance (Q1-Q12)<br/>Design Thinking -> Viz -> Business Strategy -> Requirements -> Tech PM -> InfoSec -> Public/Private Capstones"]

    S1 --> S2
    S2 --> S3
    S3 --> S4
    S1 --> S3
    S2 --> S4
    S5 --> S4
```

### Why Every Stage Exists in Exact Sequence

1. **Why Geometry & Linear Algebra precede Programming and ML (Q1–Q2 → Q10–Q12):**
   Every dataset of $n$ rows and $d$ features is literally a matrix $X \in \mathbb{R}^{n \times d}$ in a $d$-dimensional vector space. Distance, cosine similarity, PCA, linear regression, and transformer attention are all geometric operations invented in 2D/3D (`Q1–Q2`) and generalized to $\mathbb{R}^d$.
2. **Why Calculus precedes Optimization & Neural Networks (Q2–Q5 → Q8, Q11–Q12):**
   Machine learning training is **function minimization**. Differential calculus (`Q2`) gives derivatives; multivariable calculus (`Q4`) gives the gradient $\nabla L(\theta)$ and chain rule (backpropagation); differential equations (`Q5`) and numerical methods (`Q6`) teach stability and iterative solvers (gradient descent, Newton's method).
3. **Why Discrete Math precedes Data Structures & Databases (Q2 → Q4, Q6):**
   Sets, relations, Boolean logic, and graph theory (`Q2`) are the exact mathematical foundation of hash tables, trees, graphs (`Q4`), SQL relational algebra (`Q6`), and NoSQL graph databases (`Q9`).
4. **Why Software Engineering precedes "Data Science Programming" (Q3–Q5 → Q8–Q10):**
   Learning `Programación` (`Q3`), `Estructura de datos` (`Q4`), and `Programación avanzada` (`Q5`) *before* `Programación para ciencia de datos` (`Q8`) prevents writing fragile, unmaintainable scripts. You learn memory, complexity, OOP, and interfaces first.
5. **Why Statistics precedes Machine Learning (Q4–Q7 → Q9–Q12):**
   ML models optimize predictive loss, while statistics (`Q4–Q7`) teaches sampling bias, variance, confidence, hypothesis testing, identifiability, and stochastic time behavior—so you know *when a model is lying*.
6. **Why Web/App Stack (HTML, CSS, SQL, Java) Connects to Python/R/Julia/Scala:**
   A model trapped in a notebook creates zero organizational value (*Perfil de Egreso*). **SQL** stores and queries truth; **Java/Python/Scala** build backend services and distributed pipelines; **HTML/CSS** (and JS/dashboard frameworks) render interactive analytical applications for decision-makers.

---

## 2. Dictionary Index (All Modules)

| File | Scope | What You Will Find Inside |
|---|---|---|
| [01-Year1-Foundations-and-Math-Dictionary.md](file:///c:/Users/chris/Desktop/Data%20Science%20Engineer%20w%20Antigravity/01-Year1-Foundations-and-Math-Dictionary.md) | **Q1–Q3** | Data Science foundations, 2D/3D vector geometry, algebra, discrete math, differential/integral calculus, linear spaces, programming basics, design thinking, humanism — **formulas, origins, modern uses, Python code**. |
| [02-Year2-Software-Stats-and-DB-Dictionary.md](file:///c:/Users/chris/Desktop/Data%20Science%20Engineer%20w%20Antigravity/02-Year2-Software-Stats-and-DB-Dictionary.md) | **Q4–Q6** | Data structures & Big-O, multivariable calculus, probability, OOP/advanced programming, ODEs, statistical inference & GLMs, visualization, relational DB modeling, numerical methods, computational modeling. |
| [03-Year3-Systems-Optimization-Cloud-AI-Dictionary.md](file:///c:/Users/chris/Desktop/Data%20Science%20Engineer%20w%20Antigravity/03-Year3-Systems-Optimization-Cloud-AI-Dictionary.md) | **Q7–Q9** | DB administration, stochastic processes, nonlinear & complex systems, business strategy, DS programming, requirements engineering, operations research/optimization, classical AI, NoSQL, cloud computing. |
| [04-Year4-BigData-ML-DL-Production-Dictionary.md](file:///c:/Users/chris/Desktop/Data%20Science%20Engineer%20w%20Antigravity/04-Year4-BigData-ML-DL-Production-Dictionary.md) | **Q10–Q12** | IoT & telemetry, machine learning, big data (Spark/Lakehouse), DS app engineering, public & private sector DS, NLP & Transformers, neural networks, deep learning, tech PM, cybersecurity, parallel computing. |
| [05-Languages-Dictionary-HTML-CSS-Java-SQL.md](file:///c:/Users/chris/Desktop/Data%20Science%20Engineer%20w%20Antigravity/05-Languages-Dictionary-HTML-CSS-Java-SQL.md) | **Web, App & Data Stack** | Complete syntax & concept dictionary for **HTML** (every tag part + tab/indentation semantics), **CSS** (cascade, box model, Flexbox/Grid, selectors), **SQL** (write vs. execution order, DDL/DML/DQL/window functions), and **Java** (JVM, OOP, types, collections, streams). |
| [06-Languages-Dictionary-Python-R-Julia-Scala.md](file:///c:/Users/chris/Desktop/Data%20Science%20Engineer%20w%20Antigravity/06-Languages-Dictionary-Python-R-Julia-Scala.md) | **Scientific & Big-Data Stack** | Complete dictionary & comparison of **Python** (indentation-as-syntax, vectorized data/ML), **R** (statistical modeling & `tidyverse`), **Julia** (multiple dispatch, numerical/optimization), and **Scala** (functional JVM & Apache Spark). |

---

## 3. Master Subject Dependency Table (All 50 Curricular Subjects)

| Q | Subject | Modality / Diplomado | Feeds Directly Into |
|---|---|---|---|
| **Q1** | Fundamentos de ciencia de datos\* | Online (`*`) | Entire curriculum (lifecycle framing) |
| **Q1** | Geometría analítica vectorial en 2D | Core | Q2 3D Geometry, Q2 Linear Spaces, ML feature geometry |
| **Q1** | Álgebra para ciencias | Core | Q2 Calculus, Q2 Linear Spaces, Q6 Numerical Methods |
| **Q1** | Comunicación oral y escrita | Core | Q5 Data Viz, Q8 Requirements, Q11 Tech PM |
| **Q2** | Matemáticas discretas | Core | Q4 Data Structures, Q4 Probability, Q6 DB Modeling |
| **Q2** | Cálculo diferencial para ciencias | Core | Q3 Integral Calc, Q4 Multivariable Calc, Q10–Q12 ML/DL |
| **Q2** | Espacios y transformaciones lineales | Core | Q6 Numerical Methods, Q7–Q8 Modeling, Q11–Q12 Deep Learning |
| **Q2** | Geometría analítica vectorial en 3D | Core | Q4 Multivariable Calc, Q6 Computational Modeling |
| **Q3** | Fundamentos de programación | **D1: Programación** | Q4 Data Structures, Q5 Adv. Programming, Q8 DS Programming |
| **Q3** | Cálculo integral para ciencias | Core | Q4 Multivariable Calc, Q4 Probability (PDFs/CDFs), Q5 DiffEq |
| **Q3** | Pensamiento para el diseño e innovación | Core | Q5 Data Viz, Q8 Requirements, Q10 App Engineering |
| **Q3** | Ciencia y técnica con humanismo\* | Online (`*`) | Q4 Sustainability, Q11 Public Sector DS, AI Ethics |
| **Q4** | Estructura de datos | **D1: Programación** | Q5 Adv. Programming, Q6 DB Models, Q9 AI Search |
| **Q4** | Cálculo en varias variables | Core | Q6 Numerical Methods, Q8 Optimization, Q11 Backpropagation |
| **Q4** | Modelos probabilísticos | **D2: Procesos estadísticos** | Q5 Statistical Models, Q7 Stochastic Processes, Q10 ML |
| **Q4** | Responsabilidad social y sustentabilidad\* | Online (`*`) | Q11 Public Sector DS, Q12 Private Sector DS |
| **Q5** | Programación avanzada | **D1: Programación** (Complete) | Q8 DS Programming, Q10 App Engineering |
| **Q5** | Ecuaciones diferenciales | Core | Q6 Computational Modeling, Q7 Nonlinear Systems |
| **Q5** | Modelos estadísticos | **D2: Procesos estadísticos** | Q6 Adv. Statistical Models, Q10 ML |
| **Q5** | Comunicación y visualización de datos | Core | Q7 Analytics, Q11 Public DS, Q12 Private DS |
| **Q6** | Modelos de bases de datos | **D3: Bases de datos** | Q7 DB Management, Q9 NoSQL, Q10 Big Data |
| **Q6** | Métodos numéricos\* | Online (`*`) | Q6 Computational Modeling, Q8 Optimization, Q10 ML |
| **Q6** | Modelos estadísticos avanzados | **D2: Procesos estadísticos** | Q7 Stochastic Processes, Q7–Q8 Analytics, Q10 ML |
| **Q6** | Modelado computacional | **D4: Modelado comp. y datos** | Q7 Nonlinear Systems, Q8 Complex Systems |
| **Q7** | Gestión de bases de datos | **D3: Bases de datos** | Q9 NoSQL, Q10 Big Data, Q12 InfoSec |
| **Q7** | Procesos estocásticos | **D2: Procesos estadísticos** (Complete) | Q8 Adv. Analytics, Q10 IoT/Streams, Finance/Ops Forecasting |
| **Q7** | Modelado y analítica de datos | **D4: Modelado comp. y datos** | Q8 Adv. Modeling & Analytics, Q10 ML |
| **Q7** | Sistemas no lineales | **D4: Modelado comp. y datos** | Q8 Complex Systems, Dynamical ML/Control |
| **Q7** | Estrategia y modelos de negocio\* | Online (`*`) | Q8 Requirements, Q11 Tech PM, Q12 Private Sector DS |
| **Q8** | Programación para ciencia de datos | **D5: Aplicaciones DS** | Q9 Adv. DS Programming, Q10 App Engineering |
| **Q8** | Ingeniería de requerimientos\* | Online (`*`) | Q10 App Engineering, Q11 Tech PM |
| **Q8** | Modelado y analítica de datos avanzada\* | **D4: Modelado comp. y datos** / Online | Q10 ML, Q11–Q12 Capstones |
| **Q8** | Sistemas complejos | **D4: Modelado comp. y datos** (Complete) | Q11 Public Sector DS, Network/Graph ML |
| **Q8** | Investigación de operaciones y optimización | Core | Q10 ML Training, Q12 Private Sector DS |
| **Q9** | Programación para ciencia de datos avanzada | **D5: Aplicaciones DS** | Q10 App Engineering, Q11–Q12 Production Systems |
| **Q9** | Inteligencia artificial | **D6: ML y Profundo** | Q10 ML, Q11 NLP & Neural Nets |
| **Q9** | Bases de datos no relacionales | **D3: Bases de datos** | Q10 Big Data, Q11 NLP (Vector/Doc stores) |
| **Q9** | Cómputo en la nube\* | Online (`*`) | Q10 Big Data & App Eng, Q12 Parallel Compute & Security |
| **Q10** | Internet de las cosas\* | Online (`*`) | Streaming pipelines, Q12 Private Sector (Industry 4.0) |
| **Q10** | Aprendizaje automático | **D6: ML y Profundo** | Q11 NLP & Neural Nets, Q12 Deep Learning |
| **Q10** | Manejo de grandes volúmenes de datos | **D3: Bases de datos** (Complete) | Q12 Parallel Compute, Q12 Private/Public Scale |
| **Q10** | Ingeniería de aplicaciones para ciencia de datos | **D5: Aplicaciones DS** | Q11 Public DS, Q12 Private DS |
| **Q11** | Ciencia de datos en el sector público | **D5: Aplicaciones DS** | Health, Demographic, Policy Deployment |
| **Q11** | Procesamiento de lenguaje natural | **D6: ML y Profundo** | Q12 Deep Learning (Transformers/LLMs) |
| **Q11** | Redes neuronales | **D6: ML y Profundo** | Q12 Deep Learning |
| **Q11** | Gestión de proyectos de tecnología\* | Online (`*`) | Leading DS/ML engineering delivery |
| **Q12** | Seguridad de tecnología de información | Core | Production privacy, IAM, model/API hardening |
| **Q12** | Ciencia de datos en el sector privado | **D5: Aplicaciones DS** (Complete) | Commercial/Marketing/Operations ML Deployment |
| **Q12** | Aprendizaje profundo | **D6: ML y Profundo** (Complete) | Foundation Models, Vision, Multimodal AI |
| **Q12** | Cómputo paralelo | Core | Distributed training, GPU/multi-core acceleration |
