# Year 2 Dictionary (Q4–Q6): Software Engineering, Probability, Statistics & Databases

> **Role in the Whole:** Year 2 transforms raw Year 1 math and syntax into **algorithmic complexity**, **statistical inference**, **dynamical/numerical simulation**, and **relational database design**.

---

## Q4 — Cuatrimestre 4

### 4.1 Estructura de datos **[Diplomado 1: Programación]**
- **What It Covers:** Asymptotic complexity ($O, \Omega, \Theta$), arrays vs. linked lists, stacks, queues, hash tables, binary search trees, heaps, balanced trees (AVL/B-trees), graphs, sorting & searching algorithms.
- **Core Formulas & Complexities:**
  - **Big-O Formal Definition:**
    $$f(n) = O(g(n)) \iff \exists\, c > 0,\, n_0 \ge 0 \text{ s.t. } \forall n \ge n_0,\; f(n) \le c \cdot g(n)$$
  - **Key Lookup/Insert Complexities:**
    - Hash Map: $O(1)$ average, $O(n)$ worst-case
    - Binary Search / Balanced BST / B-Tree: $O(\log n)$
    - Merge Sort / Timsort: $O(n \log n)$
    - Graph BFS / DFS: $O(|V| + |E|)$
- **Origin:** Paul Bachmann (1894) introduced Big-O notation; Donald Knuth popularized it in computer science (*The Art of Computer Programming*, 1968–1973); Bayer & McCreight invented B-Trees (1972) specifically for disk-backed database indexes.
- **Modern Use:**
  - **B-Trees & Hash Indexes** make SQL queries scan millions of rows in milliseconds (Q6–Q7).
  - **Heaps / Priority Queues** power Dijkstra & A* search (Q9).
  - **HNSW Graphs** power modern vector similarity search in RAG/NLP (Q11).
- **Code Integration (Python):**
  ```python
  from collections import deque
  import heapq
  # Hash lookup O(1) vs list scan O(n)
  seen = {"u1", "u2"}          # O(1) membership test
  queue = deque(["task1"])     # O(1) popleft (list.pop(0) is O(n)!)
  ```

---

### 4.2 Cálculo en varias variables
- **What It Covers:** Multivariable functions $f: \mathbb{R}^n \to \mathbb{R}$, partial derivatives, directional derivatives, gradient vector, Jacobian matrix, Hessian matrix, multivariable chain rule, constrained optimization (Lagrange multipliers), multiple integrals.
- **Core Formulas:**
  - **Gradient Vector (Direction of Steepest Ascent):**
    $$\nabla f(\mathbf{x}) = \begin{bmatrix} \frac{\partial f}{\partial x_1} & \frac{\partial f}{\partial x_2} & \cdots & \frac{\partial f}{\partial x_n} \end{bmatrix}^T$$
  - **Jacobian Matrix ($f: \mathbb{R}^n \to \mathbb{R}^m$) & Hessian Matrix ($f: \mathbb{R}^n \to \mathbb{R}$):**
    $$J_{ij} = \frac{\partial f_i}{\partial x_j}, \qquad H_{ij} = \frac{\partial^2 f}{\partial x_i \partial x_j}$$
  - **Lagrange Multipliers (Constrained Optimization):**
    $$\mathcal{L}(\mathbf{x}, \lambda) = f(\mathbf{x}) - \lambda (g(\mathbf{x}) - c), \qquad \nabla_{\mathbf{x},\lambda}\mathcal{L} = \mathbf{0}$$
- **Origin:** Leonhard Euler & Alexis Clairaut (1730s–1740s, partial derivatives & mixed partial symmetry); Carl Gustav Jacob Jacobi (1841, Jacobian); Ludwig Otto Hesse (1844, Hessian); Joseph-Louis Lagrange (1788, *Mécanique Analytique*).
- **Modern Use:**
  - **Gradient Descent** updates weights $\theta_{t+1} = \theta_t - \eta \nabla_\theta L(\theta_t)$ across millions of parameters.
  - **Lagrange Multipliers** derive SVM dual optimization (Q10), Principal Component Analysis, and Maximum Entropy models.
  - **Jacobians** govern normalizing flows and vector-Jacobian products (VJPs) inside PyTorch/JAX autodiff.

---

### 4.3 Modelos probabilísticos **[Diplomado 2: Procesos estadísticos]**
- **What It Covers:** Probability axioms (Kolmogorov), conditional probability, independence, Bayes' Theorem, discrete/continuous random variables, PMF/PDF/CDF, expectation, variance, covariance, joint/marginal distributions, Binomial, Poisson, Exponential, Normal/Gaussian distributions.
- **Core Formulas:**
  - **Bayes' Theorem:**
    $$P(A \mid B) = \frac{P(B \mid A)P(A)}{P(B)} = \frac{P(B \mid A)P(A)}{\sum_i P(B \mid A_i)P(A_i)}$$
  - **Expectation, Variance & Covariance:**
    $$\mathbb{E}[X] = \sum x p(x) \text{ or } \int x f(x)\,dx, \qquad \text{Var}(X) = \mathbb{E}[X^2] - (\mathbb{E}[X])^2$$
    $$\text{Cov}(X, Y) = \mathbb{E}[(X-\mu_X)(Y-\mu_Y)]$$
  - **Poisson & Gaussian PDFs:**
    $$P(X=k) = \frac{\lambda^k e^{-\lambda}}{k!}, \qquad f(x) = \frac{1}{\sigma\sqrt{2\pi}}\exp\!\left(-\frac{(x-\mu)^2}{2\sigma^2}\right)$$
- **Origin:** Blaise Pascal & Pierre de Fermat (1654, gambling letters); Thomas Bayes & Pierre-Simon Laplace (1763/1812); Andrey Kolmogorov (1933, measure-theoretic axioms).
- **Modern Use:**
  - **Maximum Likelihood Estimation (MLE)** and **Cross-Entropy** derive directly from log-probabilities.
  - **Poisson** models click/arrival/defect counts; **Gaussian** underlies linear regression residuals, Kalman filters, and diffusion models.
- **Code Integration:**
  ```python
  from scipy import stats
  # Probability of >= 12 server errors/hour when mean rate lambda = 6
  p_spike = 1 - stats.poisson.cdf(11, mu=6)
  ```

---

### 4.4 Responsabilidad social y sustentabilidad\* (Online)
- **What It Covers:** Triple bottom line (economic, social, environmental), ESG metrics, circular economy, carbon/energy accounting, ethical data governance.
- **Modern Use:** Measuring GPU/cloud compute carbon footprint, algorithmic fairness across protected demographics (Q11), and privacy compliance (LFPDPPP / GDPR).

---

## Q5 — Cuatrimestre 5

### 5.1 Programación avanzada **[Diplomado 1: Programación — Complete]**
- **What It Covers:** Object-Oriented Programming (encapsulation, inheritance, polymorphism, abstraction), SOLID principles, design patterns (Factory, Strategy, Observer, Singleton), exception handling, unit testing, concurrency basics, file/network I/O.
- **Origin:** Alan Kay coined "Object-Oriented" (late 1960s, Smalltalk); Gang of Four (*Design Patterns*, 1994); Robert C. Martin formalized SOLID (2000).
- **Modern Use:**
  - Every `scikit-learn` estimator (`fit`, `predict`, `transform`) uses the **Strategy / Template Method pattern**.
  - PyTorch `nn.Module` uses inheritance + composition (`forward`).
  - Clean OOP + type hints + `pytest` separate production ML engineers from notebook-only coders.

---

### 5.2 Ecuaciones diferenciales
- **What It Covers:** First-order ODEs (separable, linear, integrating factors), second-order linear ODEs, homogeneous/non-homogeneous solutions, Laplace transforms, systems of linear ODEs ($\mathbf{x}' = A\mathbf{x}$), phase portraits.
- **Core Formulas:**
  - **Exponential Growth/Decay & Logistic Growth:**
    $$\frac{dy}{dt} = ry \implies y(t) = y_0 e^{rt}, \qquad \frac{dP}{dt} = rP\left(1 - \frac{P}{K}\right)$$
  - **Linear System of ODEs:**
    $$\frac{d\mathbf{x}}{dt} = A\mathbf{x} \implies \mathbf{x}(t) = e^{At}\mathbf{x}_0 = \sum_i c_i e^{\lambda_i t}\mathbf{v}_i$$
- **Origin:** Newton & Leibniz (1670s); Leonhard Euler & Daniel Bernoulli (18th century) for mechanics, acoustics, and population dynamics (Verhulst, 1838, logistic equation).
- **Modern Use:**
  - Epidemiology (SIR models in Health DS), continuous-time customer churn/adoption curves, **Neural ODEs**, and **Score-based Diffusion Models** (which reverse a stochastic differential equation to generate images/text).

---

### 5.3 Modelos estadísticos **[Diplomado 2: Procesos estadísticos]**
- **What It Covers:** Central Limit Theorem (CLT), sampling distributions, point/interval estimation (Confidence Intervals), hypothesis testing ($z$, $t$, $\chi^2$, $F$), p-values, Type I/II errors ($\alpha, \beta$), statistical power, correlation, Simple & Multiple Linear Regression (OLS).
- **Core Formulas:**
  - **Central Limit Theorem & Standard Error:**
    $$\bar{X} \xrightarrow{d} \mathcal{N}\!\left(\mu, \frac{\sigma^2}{n}\right), \qquad \text{SE} = \frac{s}{\sqrt{n}}$$
  - **Two-Sample t-Statistic (A/B Testing):**
    $$t = \frac{\bar{X}_1 - \bar{X}_2}{\sqrt{\frac{s_1^2}{n_1} + \frac{s_2^2}{n_2}}}$$
  - **Ordinary Least Squares (OLS) Closed-Form Solution:**
    $$\hat{\boldsymbol{\beta}} = (X^T X)^{-1} X^T \mathbf{y}$$
  - **Coefficient of Determination ($R^2$):**
    $$R^2 = 1 - \frac{\sum (y_i - \hat{y}_i)^2}{\sum (y_i - \bar{y})^2}$$
- **Origin:** William Sealy Gosset ("Student", 1908, $t$-test at Guinness Brewery); Ronald Fisher (1920s, ANOVA, p-values, MLE); Legendre (1805) & Gauss (1809) for Least Squares.
- **Modern Use:** **A/B testing** in marketing/product teams, causal/econometric impact analysis, baseline interpretable regression models, and confidence bounds on forecasts.
- **Code Integration (Python / R):**
  ```python
  import statsmodels.api as sm
  X_const = sm.add_constant(X)
  model = sm.OLS(y, X_const).fit()
  print(model.summary())   # Coefficients, SEs, t-stats, p-values, R^2
  ```

---

### 5.4 Comunicación y visualización de datos
- **What It Covers:** Pre-attentive visual attributes (position, length, color, area), chart taxonomy (distributions, comparisons, trends, relationships), dashboard hierarchy, avoiding misleading scales, narrative framing.
- **Origin:** William Playfair invented bar, line, and pie charts (1786–1801); Jacques Bertin (*Sémiologie Graphique*, 1967); Edward Tufte (1983, data-ink ratio); Leland Wilkinson (*The Grammar of Graphics*, 1999 → `ggplot2`, Altair, Plotly).
- **Modern Use:** Executive BI dashboards (Power BI / Tableau / Looker), diagnostic model plots (residuals, calibration, SHAP summary plots), and turning statistical findings into action.

---

## Q6 — Cuatrimestre 6

### 6.1 Modelos de bases de datos **[Diplomado 3: Gestión de bases de datos]**
- **What It Covers:** Entity-Relationship (ER) modeling, cardinality (1:1, 1:N, M:N), Relational Model, Relational Algebra ($\sigma, \pi, \bowtie, \cup, -$), functional dependencies, Normalization (1NF, 2NF, 3NF, BCNF), denormalization tradeoffs (OLTP vs. OLAP star/snowflake schemas).
- **Core Relational Algebra Operations:**
  - Selection (filter rows): $\sigma_{\text{age} > 30}(R)$ $\leftrightarrow$ `WHERE age > 30`
  - Projection (pick columns): $\pi_{\text{id, name}}(R)$ $\leftrightarrow$ `SELECT id, name`
  - Natural/Equi-Join: $R \bowtie_{R.\text{id} = S.\text{user\_id}} S$ $\leftrightarrow$ `JOIN`
- **Origin:** Edgar F. Codd (*A Relational Model of Data for Large Shared Data Banks*, IBM, 1970) grounded databases in mathematical set theory and predicate logic; Peter Chen introduced ER diagrams (1976).
- **Modern Use:** Designing clean OLTP application schemas (3NF) and analytical Data Warehouses (Kimball Star Schema: Fact + Dimension tables) that prevent data corruption and duplicate counting.

---

### 6.2 Métodos numéricos\* (Online)
- **What It Covers:** Floating-point error & conditioning, root finding (Bisection, Newton-Raphson, Secant), linear system solvers (LU, Cholesky, Jacobi/Gauss-Seidel), interpolation (Lagrange, splines), numerical integration (Trapezoid, Simpson), numerical ODE solvers (Euler, Runge-Kutta RK4).
- **Core Formulas:**
  - **Newton–Raphson Root Finding & Optimization:**
    $$x_{k+1} = x_k - \frac{f(x_k)}{f'(x_k)}, \qquad \mathbf{x}_{k+1} = \mathbf{x}_k - H^{-1}(\mathbf{x}_k)\nabla f(\mathbf{x}_k)$$
  - **Condition Number of Matrix $A$:**
    $$\kappa(A) = \|A\| \|A^{-1}\|$$
    *(If $\kappa(A)$ is huge, small noise in data explodes solution error—explaining why collinearity breaks OLS and why Ridge regularization $X^TX + \lambda I$ works!)*
- **Origin:** Isaac Newton & Joseph Raphson (1690); Carl Runge & Martin Kutta (1895–1901); John von Neumann & Alan Turing (1947, matrix conditioning).
- **Modern Use:** Every solver inside `SciPy`, `Julia`, `XGBoost` (2nd-order Newton boosting!), and L-BFGS optimization.
- **Code Integration (Julia / Python):**
  ```python
  # Newton-Raphson for f(x) = x^3 - 2x - 5
  x = 2.0
  for _ in range(10):
      x -= (x**3 - 2*x - 5) / (3*x**2 - 2)
  ```

---

### 6.3 Modelos estadísticos avanzados **[Diplomado 2: Procesos estadísticos]**
- **What It Covers:** Generalized Linear Models (GLMs: Logistic, Poisson), ANOVA & experimental design, Ridge/Lasso regularization intuition, multivariate statistics (MANOVA, PCA, Factor Analysis, Discriminant Analysis), survival analysis, Bayesian inference basics, information criteria (AIC/BIC).
- **Core Formulas:**
  - **Logistic Regression (Log-Odds & Sigmoid):**
    $$\ln\!\left(\frac{p}{1-p}\right) = \mathbf{w}^T\mathbf{x} + b \iff p = \sigma(\mathbf{w}^T\mathbf{x} + b) = \frac{1}{1 + e^{-(\mathbf{w}^T\mathbf{x} + b)}}$$
  - **Akaike & Bayesian Information Criteria (Model Selection):**
    $$\text{AIC} = 2k - 2\ln(\hat{L}), \qquad \text{BIC} = k\ln(n) - 2\ln(\hat{L})$$
- **Origin:** Nelder & Wedderburn unified linear/logistic/Poisson models into GLMs (1972); Hirotugu Akaike introduced AIC (1974); Gideon Schwarz introduced BIC (1978).
- **Modern Use:** Credit risk scoring, clinical survival/hazard modeling, marketing attribution, and calibrated binary classification where probabilities and feature effects must be auditable.

---

### 6.4 Modelado computacional **[Diplomado 4: Modelado computacional y de datos]**
- **What It Covers:** Translating physical, economic, or operational phenomena into computational simulations: Monte Carlo simulation, cellular automata, discrete-event simulation, numerical PDE/ODE integration, sensitivity analysis, verification & validation.
- **Core Formula (Monte Carlo Estimator):**
  $$\hat{I}_N = \frac{b-a}{N}\sum_{i=1}^N f(X_i), \qquad \text{Error} \propto \frac{1}{\sqrt{N}} \text{ (independent of dimension } d\text{!)}$$
- **Origin:** Stanislaw Ulam, John von Neumann & Nicholas Metropolis (1946, Manhattan Project, Los Alamos—named after the Monte Carlo Casino).
- **Modern Use:** Financial Value-at-Risk (VaR), supply-chain stress testing, Reinforcement Learning rollouts (MCTS), and Bayesian MCMC sampling when high-dimensional integrals cannot be solved analytically.
- **Code Integration:**
  ```python
  import numpy as np
  # Monte Carlo estimate of pi
  pts = np.random.uniform(-1, 1, size=(1_000_000, 2))
  pi_est = 4.0 * np.mean(np.sum(pts**2, axis=1) <= 1.0)
  ```
