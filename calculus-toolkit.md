# Calculus Toolkit for ML, LLMs & Generative AI

A concise master reference summarizing the core calculus tools behind optimization, reinforcement learning, diffusion models, and flow matching.

### Guides Included
1. [Gradient & Gradient of Log](./gradient_and_log_gradient.md) — Directional derivatives, gradients, log-probability, and score functions.
2. [Flux Integral & Divergence Theorem](./flux_integral.md) — Measuring flow across borders, divergence, and Gauss's Theorem.
3. [First- & Second-Order Taylor's Theorem](./taylor_theorem_first_order.md) — Linear/quadratic approximations and exact error bounds.
4. [A Drifting Thermometer](./drifting_thermometer.md) — Total derivatives, Leibniz integral rule, and Jacobian-Vector Products (JVPs).

---

## 1. Gradients, Directional Derivatives & Log-Gradients
*Full guide: [gradient_and_log_gradient.md](./gradient_and_log_gradient.md)*

### Core Formulas
- **Directional Derivative:**
  $$D_u h(p) = \lim_{s \to 0}\frac{h(p + su) - h(p)}{s} = \nabla h(p) \cdot u \qquad (\|u\| = 1)$$
- **Gradient:**
  $$\nabla h(p) = \left(\frac{\partial h}{\partial x_1}(p),\ \dots,\ \frac{\partial h}{\partial x_n}(p)\right)$$
- **Gradient of Log (Log-Derivative Identity / Score Function):**
  $$\nabla \log f = \frac{\nabla f}{f} \qquad \Longleftrightarrow \qquad \nabla f = f \cdot \nabla \log f$$

### Key Intuitions
- **Gradient $\nabla h(p)$:** A vector of all first-order partial derivatives pointing in the direction of **steepest increase** (its length is that max rate).
- **Dot product $a \cdot b = \|a\|\|b\|\cos\theta$:** Positive ($\theta < 90^\circ$, same direction), zero ($\theta = 90^\circ$, perpendicular), negative ($\theta > 90^\circ$, opposite direction).
- **Log-probability $\log p(x) \le 0$:** Equals **negative surprise** ($-\log p(x)$ is *surprisal*: $0$ when certain, large positive when rare).
- **Score function $\nabla \log p$:** Points in the exact same uphill direction as $\nabla p$ (since $\frac{1}{p} > 0$), guiding you toward higher probability / lower surprise.

### ML & AI Applications
- **Gradient Descent & Backprop:** Step downhill via $\theta \leftarrow \theta - \eta \nabla_\theta L(\theta)$.
- **LLM Cross-Entropy Loss:** Taking $\log$ turns long token-probability products into numerically stable sums ($\sum \log p_t$).
- **Policy Gradients (REINFORCE, PPO, GRPO):** Uses $\nabla p_\theta = p_\theta \nabla \log p_\theta$ to turn $\nabla_\theta \mathbb{E}_{p_\theta}[R]$ into a sampleable expectation $\mathbb{E}_{p_\theta}[R\,\nabla_\theta \log p_\theta]$.
- **Diffusion Models:** Taking $\nabla_x \log p(x)$ eliminates intractable normalizing constants $Z$.

---

## 2. Flux Integral & The Divergence Theorem
*Full guide: [flux_integral.md](./flux_integral.md)*

### Core Formulas
- **Flux Integral (Outward Flow Across a Border):**
  $$\Phi(\Omega) = \oint_{\partial \Omega} j \cdot n\, ds$$
- **Divergence (Flux per Unit Area at a Point):**
  $$\nabla \cdot j = \frac{\partial j_x}{\partial x} + \frac{\partial j_y}{\partial y}$$
- **Divergence Theorem (Gauss's Theorem):**
  $$\oint_{\partial \Omega} j \cdot n\, ds = \int_{\Omega} \nabla \cdot j\, dA$$

### Key Intuitions
- **Flux $\Phi(\Omega)$:** A scalar measuring **net outflow** (outflow minus inflow) across the closed boundary $\partial \Omega$.
  - $\Phi > 0$: **source** inside (emptying); $\Phi < 0$: **sink** inside (filling up); $\Phi = 0$: **balanced**.
- **Why $(j \cdot n)\, ds$?** By parallelogram geometry ($\text{base} \times \text{perpendicular height} = ds \cdot \|j\|\cos\theta$), only the flow component crossing straight out through the wall counts.
- **Why Divergence Theorem is true:** Tile $\Omega$ with tiny rectangles. Each tiny rectangle has outward flux $(\nabla \cdot j)\, dA$. When summed together, every **shared interior wall cancels** ($+j \cdot n - j \cdot n = 0$), leaving only the outer border $\partial \Omega$.

### ML & AI Applications
- **Continuity Equation (Diffusion & Flow Matching):** Tracks how probability density $p(x, t)$ flows over time:
  $$\frac{\partial p}{\partial t} = -\nabla \cdot (p\, v)$$

---

## 3. First- & Second-Order Taylor's Theorem
*Full guide: [taylor_theorem_first_order.md](./taylor_theorem_first_order.md)*

### Core Formulas
- **1st-Order (Linear / Tangent Line):**
  $$f(t + h) = f(t) + h f'(t) + R_1(h), \qquad R_1(h) = \frac{h^2}{2} f''(\xi), \quad \xi \in [t,\ t + h]$$
- **2nd-Order (Quadratic / Parabola):**
  $$f(t + h) = f(t) + h f'(t) + \frac{h^2}{2} f''(t) + R_2(h), \qquad |R_2(h)| \le \frac{h^3}{6} \max_{[t, t+h]} |f'''|$$

### Key Intuitions
- **Car-driving picture:** $f(t)$ is current position, $h f'(t)$ is straight-line travel at current speed, $\frac{h^2}{2} f''(t)$ adds curvature/acceleration ($\frac{1}{2}at^2$), and $f'''$ is *jerk* (change in acceleration).
- **Error scaling:** Halving step size $h$ cuts 1st-order error ($O(h^2)$) by **$4\times$** and 2nd-order error ($O(h^3)$) by **$8\times$**.
- **Why it's true:** Follows directly from **Rolle's Theorem** (any smooth error function that is $0$ at both endpoints must have slope $0$ at some interior point $\xi$).

### ML & AI Applications
- **Learning Rate Bounds ($L$-Smoothness):** Curvature $f''$ bounds how large a gradient descent step $\eta$ can be before training diverges.
- **Newton's Method:** Fits the 2nd-order parabola locally to jump directly toward the minimum.
- **ODE Solvers:** Euler's method has $O(h^2)$ local error; 2nd-order solvers (Heun / RK2 / DPM-Solver) drop local error to $O(h^3)$ for fast diffusion sampling.

---

## 4. Total Derivatives, Integral Differentiation & JVPs
*Full guide: [drifting_thermometer.md](./drifting_thermometer.md)*

### Core Formulas
- **Total / Material Derivative (Drifting Thermometer):**
  $$\frac{d}{dt} T\big(x(t),\ t\big) = \frac{\partial T}{\partial t} + \nabla_x T \cdot \dot{x}(t)$$
- **Leibniz Integral Rule (Moving Window $[a(t), b(t)]$):**
  $$\frac{d}{dt}\int_{a(t)}^{b(t)} T(x, t)\, dx = \int_{a(t)}^{b(t)} \frac{\partial T}{\partial t}\, dx + T\big(b(t), t\big)b'(t) - T\big(a(t), t\big)a'(t)$$
  *(Fixed boundaries: $\frac{d}{dt}\int_a^b T\, dx = \int_a^b \frac{\partial T}{\partial t}\, dx$; 2D/3D moving region: Reynolds Transport Theorem.)*
- **Jacobian-Vector Product (JVP — Multi-Sensor Probe $f: \mathbb{R}^n \to \mathbb{R}^m$):**
  $$\frac{d}{dt} f\big(x(t)\big) = J_f(x)\, v = \lim_{s \to 0}\frac{f(x + sv) - f(x)}{s}$$

### Key Intuitions
- **$\frac{\partial T}{\partial t}$ vs. $\frac{dT}{dt}$:** Partial = standing still; Total = riding along with the drifting trajectory.
- **Leibniz Rule:** Total heat inside a moving window changes from heating inside $+$ what the right edge sweeps in $-$ what the left edge leaves behind.
- **JVP vs. VJP:**
  - **JVP** ($J v$, forward-mode autodiff via dual numbers): 1 input direction $\to$ how **all $m$ outputs** change, computed in $O(1)$ forward passes **without ever building $J_f(x)$**.
  - **VJP** ($u^\top J$, reverse-mode / backprop): 1 scalar loss $\to$ how **all $n$ inputs** affect it (ideal for training LLMs where $n \gg m$).

### ML & AI Applications
- **Differentiating Expectations:** $\nabla_\theta \mathbb{E}_{x \sim p}[L(x, \theta)] = \mathbb{E}_{x \sim p}[\nabla_\theta L(x, \theta)]$ (mini-batch SGD).
- **Hessian-Vector Products & Hutchinson Trace Estimator:** Fast divergence estimation $\nabla \cdot v_\theta(x) = \text{tr}(J_{v_\theta}(x))$ in Continuous Normalizing Flows and Diffusion Models using `jvp`.

---

## 5. Master Formula Cheat Sheet

| Concept | Formula | Output | One-Line Meaning |
| :--- | :--- | :---: | :--- |
| **Directional derivative** | $D_u h(p) = \nabla h(p) \cdot u$ | Scalar | Instantaneous rate of change of $h$ in unit direction $u$ |
| **Gradient** | $\nabla h(p) = (\frac{\partial h}{\partial x_1}, \dots, \frac{\partial h}{\partial x_n})$ | Vector | Direction of steepest ascent & max rate of increase |
| **Log-gradient / Score** | $\nabla \log f = \frac{\nabla f}{f}$ | Vector | Relative rate of change; points toward higher probability |
| **Flux integral** | $\Phi(\Omega) = \oint_{\partial \Omega} j \cdot n\, ds$ | Scalar | Net flow leaving region $\Omega$ across closed border $\partial \Omega$ |
| **Divergence** | $\nabla \cdot j = \frac{\partial j_x}{\partial x} + \frac{\partial j_y}{\partial y}$ | Scalar | Source ($>0$) or sink ($<0$) strength at a single point |
| **Divergence Theorem** | $\oint_{\partial \Omega} j \cdot n\, ds = \int_{\Omega} \nabla \cdot j\, dA$ | Identity | Outer border flux = sum of all interior sources/sinks |
| **1st-order Taylor** | $f(t+h) = f(t) + hf'(t) + \frac{h^2}{2}f''(\xi)$ | Scalar | Linear guess + exact $O(h^2)$ curvature remainder |
| **2nd-order Taylor** | $f(t+h) = f(t) + hf'(t) + \frac{h^2}{2}f''(t) + R_2(h)$ | Scalar | Parabola guess + error bound $|R_2| \le \frac{h^3}{6}\max|f'''|$ |
| **Total derivative** | $\frac{d}{dt}T(x(t), t) = \frac{\partial T}{\partial t} + \nabla_x T \cdot \dot{x}$ | Scalar | Rate of change experienced while drifting along $x(t)$ |
| **Leibniz Rule** | $\frac{d}{dt}\int_{a(t)}^{b(t)} T\,dx = \int_a^b \frac{\partial T}{\partial t}\,dx + T(b)b' - T(a)a'$ | Scalar | Rate of change of an integral with moving boundaries |
| **JVP (Forward-mode)** | $\text{JVP}(f, x, v) = J_f(x)\, v$ | Vector | Directional derivative of a multi-output function $f: \mathbb{R}^n \to \mathbb{R}^m$ |
