# Year 1 Dictionary (Q1–Q3): Mathematical, Logical & Programming Foundations

> **Role in the Whole:** Year 1 builds the raw coordinate spaces, algebraic rules, continuous change mechanics, discrete structures, and first programming abstractions that every statistical, database, and AI system later relies on.

---

## Q1 — Cuatrimestre 1

### 1.1 Fundamentos de ciencia de datos\* (Online)
- **What It Covers:** The end-to-end data science lifecycle (CRISP-DM / OSEMN), data types (structured, semi-structured, unstructured; nominal, ordinal, interval, ratio), descriptive metrics, reproducibility, and ethics.
- **Core Formulas:**
  - **Arithmetic Mean & Sample Variance:**
    $$\bar{x} = \frac{1}{n}\sum_{i=1}^n x_i, \qquad s^2 = \frac{1}{n-1}\sum_{i=1}^n (x_i - \bar{x})^2$$
  - **Min-Max Normalization & Z-Score Standardization:**
    $$x' = \frac{x - x_{\min}}{x_{\max} - x_{\min}}, \qquad z = \frac{x - \mu}{\sigma}$$
- **Origin:** Formalized from John Tukey's *Exploratory Data Analysis* (1962–1977), William Cleveland's call to unify statistics and computing (2001), and the industry CRISP-DM standard (1999). Bessel's correction ($n-1$) removes downward bias in sample variance (Carl Friedrich Gauss / Friedrich Bessel, 19th century).
- **Modern Use:** Feature scaling before distance-based ML (KNN, K-Means, SVM, Neural Networks), exploratory data auditing, and scoping business problems into measurable KPIs.
- **Why Learned Here:** Gives you the "map of the territory" before diving into 2 years of pure math and programming.
- **Code Integration (Python):**
  ```python
  import numpy as np
  x = np.array([10.0, 20.0, 30.0, 40.0])
  z_scores = (x - x.mean()) / x.std(ddof=1)   # ddof=1 -> Bessel's (n-1)
  min_max = (x - x.min()) / (x.max() - x.min())
  ```

---

### 1.2 Geometría analítica vectorial en 2D
- **What It Covers:** Cartesian plane, vectors in $\mathbb{R}^2$, magnitude, dot product, projections, lines, circles, parabolas, ellipses, hyperbolas, and coordinate transformations.
- **Core Formulas:**
  - **Euclidean Norm (Distance/Length):**
    $$\|\mathbf{u}\|_2 = \sqrt{u_x^2 + u_y^2}, \qquad d(\mathbf{u}, \mathbf{v}) = \|\mathbf{u} - \mathbf{v}\|_2$$
  - **Dot Product & Cosine Similarity:**
    $$\mathbf{u} \cdot \mathbf{v} = u_x v_x + u_y v_y = \|\mathbf{u}\|\|\mathbf{v}\|\cos\theta \implies \cos\theta = \frac{\mathbf{u} \cdot \mathbf{v}}{\|\mathbf{u}\|\|\mathbf{v}\|}$$
  - **Vector Projection of $\mathbf{u}$ onto $\mathbf{v}$:**
    $$\text{proj}_{\mathbf{v}}(\mathbf{u}) = \frac{\mathbf{u} \cdot \mathbf{v}}{\|\mathbf{v}\|^2}\mathbf{v}$$
  - **Line / Hyperplane Equation in 2D:**
    $$\mathbf{w} \cdot \mathbf{x} + b = w_1 x_1 + w_2 x_2 + b = 0$$
- **Origin:** René Descartes (*La Géométrie*, 1637) and Pierre de Fermat unified algebra and geometry by turning shapes into equations. Vector notation was formalized by Josiah Willard Gibbs & Oliver Heaviside (late 1800s) from Hamilton's quaternions.
- **Modern Use:**
  - $\mathbf{w} \cdot \mathbf{x} + b = 0$ is **literally the decision boundary of linear classifiers (Logistic Regression, SVM, Perceptron)**.
  - Cosine similarity powers **RAG / semantic search / LLM embeddings**.
  - Projections are the geometric mechanism behind **PCA** and **least-squares regression**.
- **Code Integration:**
  ```python
  import numpy as np
  u, v = np.array([3.0, 4.0]), np.array([1.0, 2.0])
  cos_sim = np.dot(u, v) / (np.linalg.norm(u) * np.linalg.norm(v))
  proj_u_on_v = (np.dot(u, v) / np.dot(v, v)) * v
  ```

---

### 1.3 Álgebra para ciencias
- **What It Covers:** Polynomials, rational expressions, exponentials/logarithms, systems of linear equations, determinants, matrices, complex numbers, and inequalities.
- **Core Formulas:**
  - **Logarithm Laws (Base Conversion & Product-to-Sum):**
    $$\log_b(xy) = \log_b x + \log_b y, \qquad \log_b(x) = \frac{\ln x}{\ln b}$$
  - **Quadratic Formula:**
    $$x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$$
  - **$2\times 2$ Linear System & Determinant:**
    $$A\mathbf{x} = \mathbf{b}, \qquad \det\begin{pmatrix}a & b\\ c & d\end{pmatrix} = ad - bc$$
- **Origin:** Al-Khwarizmi (*Al-Jabr*, ~820 CE, Baghdad—origin of the word *algebra* and *algorithm* via Latinization of his name); John Napier (1614) invented logarithms to turn multiplication into addition; Gauss formalized elimination for linear systems.
- **Modern Use:**
  - Logarithms prevent **floating-point underflow** when multiplying thousands of small probabilities ($\log \prod p_i = \sum \log p_i$ → **log-likelihood** and **cross-entropy loss**).
  - Solving $A\mathbf{x}=\mathbf{b}$ underpins linear regression, finite elements, and network flow balances.
- **Code Integration:**
  ```python
  import numpy as np
  A = np.array([[2.0, 1.0], [1.0, 3.0]])
  b = np.array([5.0, 7.0])
  x = np.linalg.solve(A, b)   # Numerically stable Gaussian elimination (never invert A directly)
  ```

---

### 1.4 Comunicación oral y escrita
- **What It Covers:** Academic/technical structure, thesis-evidence-conclusion argumentation, citation standards, oral delivery, and audience adaptation.
- **Origin:** Classical rhetoric (Aristotle's *logos/ethos/pathos*) adapted to scientific technical writing.
- **Modern Use:** Writing Architecture Decision Records (ADRs), PR descriptions, stakeholder executive summaries, and model cards. Directly feeds Q5 *Data Visualization* and Q8 *Requirements Engineering*.

---

## Q2 — Cuatrimestre 2

### 2.1 Matemáticas discretas
- **What It Covers:** Propositional & predicate logic, set theory, relations, functions, mathematical induction, combinatorics, modular arithmetic, and graph theory.
- **Core Formulas:**
  - **De Morgan's Laws:**
    $$\neg(P \land Q) \equiv \neg P \lor \neg Q, \qquad \neg(P \lor Q) \equiv \neg P \land \neg Q$$
  - **Permutations & Combinations:**
    $$P(n, k) = \frac{n!}{(n-k)!}, \qquad \binom{n}{k} = \frac{n!}{k!(n-k)!}$$
  - **Handshaking Lemma (Graphs):**
    $$\sum_{v \in V} \deg(v) = 2|E|$$
  - **Inclusion–Exclusion Principle:**
    $$|A \cup B| = |A| + |B| - |A \cap B|$$
- **Origin:** Leonhard Euler launched graph theory solving the *Seven Bridges of Königsberg* (1736); George Boole formalized logic as algebra (1854); Georg Cantor created set theory (1874).
- **Modern Use:**
  - Boolean logic drives `WHERE` clauses in SQL, bitmasks, and CPU gates.
  - Set theory & relations are **literally relational database tables** (E.F. Codd, 1970).
  - Graph theory powers **PageRank, social/fraud networks, DAG orchestrators (Airflow/Spark), and Graph Neural Networks**.
- **Code Integration:**
  ```python
  from math import comb
  ways_to_pick_features = comb(20, 5)  # Feature subset search space size
  # De Morgan in Python filtering:
  # not (is_null and is_expired) == (not is_null) or (not is_expired)
  ```

---

### 2.2 Cálculo diferencial para ciencias
- **What It Covers:** Limits, continuity, derivatives, differentiation rules (product, quotient, chain), implicit differentiation, extrema, Taylor polynomials, L'Hôpital's rule.
- **Core Formulas:**
  - **Definition of Derivative:**
    $$f'(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h}$$
  - **Chain Rule (The Engine of Backpropagation):**
    $$\frac{d}{dx} f(g(x)) = f'(g(x)) \cdot g'(x)$$
  - **First-Order Taylor Approximation:**
    $$f(x + \Delta x) \approx f(x) + f'(x)\Delta x + \frac{f''(x)}{2}(\Delta x)^2$$
- **Origin:** Independently co-invented by Isaac Newton (1665–1669, *fluxions* for planetary motion) and Gottfried Wilhelm Leibniz (1675–1684, giving us $\frac{dy}{dx}$ notation); rigorously grounded via $\epsilon$-$\delta$ limits by Cauchy & Weierstrass (19th century).
- **Modern Use:**
  - Finding minima of cost functions ($f'(x) = 0, f''(x) > 0$).
  - The **Chain Rule** computes exact weight updates across 100-layer deep neural networks via automatic differentiation (PyTorch `autograd`).
  - Taylor expansion justifies why **gradient descent** decreases loss for small step sizes $\eta$.
- **Code Integration:**
  ```python
  # 1D Gradient Descent minimizing L(w) = (w - 3)^2
  w, lr = 0.0, 0.1
  for _ in range(50):
      grad = 2 * (w - 3)   # dL/dw
      w -= lr * grad
  ```

---

### 2.3 Espacios y transformaciones lineales
- **What It Covers:** Vector spaces, subspaces, linear independence, basis, dimension, linear maps $T: V \to W$, kernel/nullspace, image/column space, rank-nullity theorem, eigenvalues & eigenvectors, diagonalization, inner product spaces.
- **Core Formulas:**
  - **Matrix Multiplication (Composition of Linear Maps):**
    $$(AB)_{ij} = \sum_{k} A_{ik} B_{kj}$$
  - **Rank–Nullity Theorem:**
    $$\text{rank}(A) + \text{nullity}(A) = n \quad (\text{for } A \in \mathbb{R}^{m \times n})$$
  - **Eigenvalue Equation:**
    $$A\mathbf{v} = \lambda \mathbf{v} \iff \det(A - \lambda I) = 0$$
  - **Singular Value Decomposition (SVD) Bridge:**
    $$A = U \Sigma V^T$$
- **Origin:** Arthur Cayley formalized matrix algebra (1858); Hermann Grassmann developed abstract vector spaces (1844); Eugenio Beltrami & Camille Jordan discovered SVD (1873–1874).
- **Modern Use:**
  - **Neural network dense layers** are linear transformations $W\mathbf{x} + \mathbf{b}$ followed by nonlinearities.
  - **PCA** finds eigenvectors of the covariance matrix $\Sigma$; **SVD** powers recommender systems, LoRA fine-tuning of LLMs, and pseudoinverses ($A^+$) for ill-conditioned regressions.
- **Code Integration:**
  ```python
  import numpy as np
  X = np.random.randn(100, 4)
  X_centered = X - X.mean(axis=0)
  cov = np.cov(X_centered, rowvar=False)
  eigvals, eigvecs = np.linalg.eigh(cov)   # Symmetric -> eigh is faster & exact
  ```

---

### 2.4 Geometría analítica vectorial en 3D
- **What It Covers:** Vectors in $\mathbb{R}^3$, cross product, triple scalar product, planes, lines in space, quadric surfaces, cylindrical and spherical coordinates.
- **Core Formulas:**
  - **Cross Product (Orthogonal Normal Vector):**
    $$\mathbf{u} \times \mathbf{v} = \begin{vmatrix}\mathbf{i} & \mathbf{j} & \mathbf{k}\\ u_1 & u_2 & u_3\\ v_1 & v_2 & v_3\end{vmatrix}, \qquad \|\mathbf{u} \times \mathbf{v}\| = \|\mathbf{u}\|\|\mathbf{v}\|\sin\theta$$
  - **Plane Equation with Normal $\mathbf{n}$:**
    $$\mathbf{n} \cdot (\mathbf{x} - \mathbf{x}_0) = 0 \implies ax + by + cz + d = 0$$
  - **Point-to-Plane Distance (SVM Margin Intuition):**
    $$D = \frac{|ax_0 + by_0 + cz_0 + d|}{\sqrt{a^2 + b^2 + c^2}}$$
- **Origin:** Alexis Clairaut (1731) extended Descartes' 2D geometry to 3D space curves; Gibbs formalized the 3D cross product for electromagnetism and mechanics.
- **Modern Use:**
  - **SVM margin formula** $\frac{|\mathbf{w}\cdot\mathbf{x} + b|}{\|\mathbf{w}\|}$ is literally point-to-hyperplane distance generalized from 3D.
  - Robotics, LiDAR/IoT spatial sensors (Q10), 3D computer vision, and loss-surface geometry visualization.

---

## Q3 — Cuatrimestre 3

### 3.1 Fundamentos de programación **[Diplomado 1: Programación]**
- **What It Covers:** Variables, data types, memory representation, control flow (`if/else`, `for/while`), functions, scope, recursion, modularity, debugging, basic I/O.
- **Core Concepts & Complexity Baseline:**
  - **Iteration vs. Recursion:** Every recursive function requires a **base case** and a **recursive step** reducing the problem toward the base case, consuming stack frames $O(\text{depth})$.
  - **IEEE 754 Floating-Point Reality:** Computers cannot represent `0.1 + 0.2 == 0.3` exactly in binary; always compare floats via `abs(a - b) < 1e-9` (`math.isclose`).
- **Origin:** Ada Lovelace wrote the first published algorithm (1843); Alan Turing formalized computability (1936); structured programming (Dijkstra, 1968) eliminated `goto` spaghetti code into sequence, selection, and iteration.
- **Modern Use:** Turning mathematical formulas into deterministic, debuggable, reusable functions. Foundation for *Diplomado 1*.
- **Code Integration:**
  ```python
  import math
  def approx_equal(a: float, b: float, tol: float = 1e-9) -> bool:
      return math.isclose(a, b, rel_tol=tol, abs_tol=tol)
  ```

---

### 3.2 Cálculo integral para ciencias
- **What It Covers:** Antiderivatives, Riemann sums, Fundamental Theorem of Calculus, integration techniques (substitution, parts, partial fractions), improper integrals, areas, volumes, arc length.
- **Core Formulas:**
  - **Riemann Sum → Definite Integral:**
    $$\int_a^b f(x)\,dx = \lim_{n \to \infty} \sum_{i=1}^n f(x_i^*) \Delta x$$
  - **Fundamental Theorem of Calculus:**
    $$\int_a^b f(x)\,dx = F(b) - F(a) \quad \text{where } F'(x) = f(x)$$
  - **Integration by Parts:**
    $$\int u\,dv = uv - \int v\,du$$
- **Origin:** Archimedes used the method of exhaustion (~240 BCE); Bernhard Riemann formalized the integral definition (1854); Newton & Leibniz proved differentiation and integration are inverses.
- **Modern Use:**
  - **Continuous Probability (Q4):** $P(a \le X \le b) = \int_a^b f(x)\,dx$, expected value $\mathbb{E}[X] = \int_{-\infty}^\infty x f(x)\,dx$.
  - **ROC-AUC** is literally the area under the True Positive Rate vs. False Positive Rate curve (approximated numerically via the trapezoidal rule).
- **Code Integration:**
  ```python
  import numpy as np
  # Numerical integration (trapezoidal rule, e.g., ROC-AUC)
  x = np.linspace(0, 1, 1000)
  y = x ** 2
  auc = np.trapezoid(y, x)   # Analytical answer: 1/3 = 0.3333...
  ```

---

### 3.3 Pensamiento para el diseño e innovación
- **What It Covers:** Design Thinking (Empathize → Define → Ideate → Prototype → Test), root-cause analysis, user personas, rapid MVP validation.
- **Origin:** Herbert Simon (*The Sciences of the Artificial*, 1969) and Stanford d.school / IDEO (Tim Brown, David Kelley).
- **Modern Use:** Prevents building a 95%-accurate ML model that nobody uses because it solves the wrong operational bottleneck. Bridges directly into Q5 *Visualización* and Q8 *Ingeniería de requerimientos\**.

---

### 3.4 Ciencia y técnica con humanismo\* (Online)
- **What It Covers:** Epistemology of science, human dignity, ethical frameworks (deontology, consequentialism, virtue ethics), social responsibility of engineers.
- **Modern Use:** Algorithmic bias auditing, informed consent in health/demographic data (Page 4), explainability vs. black-box automation, and AI governance.
