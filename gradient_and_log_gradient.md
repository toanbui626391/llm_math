# Gradient and Gradient of Log ($\nabla f$ and $\nabla \log f$)

A foundational guide to directional derivatives, gradients, log-probabilities, and the log-derivative identity used across machine learning and LLMs.

---

## 1. Directional Derivative

### Definition
For a scalar-valued function $h(x, y)$ at a point $p = (x_0, y_0)$ and a **unit vector** $u = (u_1, u_2)$ (where $\|u\| = 1$), the **directional derivative** of $h$ at $p$ in the direction of $u$ is:

$$D_u h(p) = \lim_{s \to 0} \frac{h(p + s u) - h(p)}{s}$$

> **How to say it:** *"The directional derivative of $h$ at $p$ in the direction of a unit vector $u$ is the instantaneous rate of change of $h$ evaluated at $p$ in the direction of $u$."*

### Meaning
- Imagine $h(x, y)$ is the **height of a hill** at map coordinates $(x, y)$.
- Standing at point $p$, $D_u h(p)$ tells you **how steep the hill is** if you start walking in direction $u$.
- **Special cases (Partial Derivatives):**
  - Moving purely along the $x$-axis, $u = (1, 0)$, gives $\frac{\partial h}{\partial x}(p)$.
  - Moving purely along the $y$-axis, $u = (0, 1)$, gives $\frac{\partial h}{\partial y}(p)$.

---

## 2. Gradient ($\nabla h$)

### Definition
For a scalar-valued function $h(x_1, x_2, \dots, x_n)$, the **gradient** of $h$ evaluated at $p$ is the **vector containing all first-order partial derivatives** of $h$ at $p$:

$$\nabla h(p) = \left(\frac{\partial h}{\partial x_1}(p),\ \frac{\partial h}{\partial x_2}(p),\ \dots,\ \frac{\partial h}{\partial x_n}(p)\right)$$

> **How to say it:** *"The gradient of $h$ at $p$ is the vector containing all the first-order partial derivatives of $h$ evaluated at $p$."*

### Meaning
- **Direction:** $\nabla h(p)$ points in the direction where $h$ **increases the fastest** (steepest uphill).
- **Magnitude:** Its length $\|\nabla h(p)\|$ is that maximum rate of increase.
- **Opposite direction:** $-\nabla h(p)$ points in the direction where $h$ **decreases the fastest** (steepest downhill).

### Fundamental Formula: Connecting Gradient and Directional Derivative
When $h$ is differentiable at $p$, the directional derivative in any unit direction $u$ equals the **dot product** of the gradient and $u$:

$$D_u h(p) = \nabla h(p) \cdot u$$

#### Step-by-Step Logical Proof (2D case; identical in $n$D)

1. **Walk along a line from $p$ in direction $u$:**
   Define a 1D function $g(s)$ representing the height of $h$ after walking distance $s$ from $p = (x_0, y_0)$ in direction $u = (u_1, u_2)$:
   $$g(s) = h(p + s u) = h\big(x(s),\ y(s)\big)$$
   where:
   $$x(s) = x_0 + u_1 s, \qquad y(s) = y_0 + u_2 s$$

2. **Connect $g'(0)$ to the directional derivative:**
   By the 1D derivative definition at $s = 0$:
   $$g'(0) = \lim_{s \to 0} \frac{g(0 + s) - g(0)}{s} = \lim_{s \to 0} \frac{h(p + s u) - h(p)}{s} = D_u h(p)$$

3. **Apply the Multivariable Chain Rule:**
   Because $h$ is differentiable, a tiny step $\Delta s$ changes $h$ by the sum of the $x$-contribution and the $y$-contribution:
   $$\Delta h \approx \frac{\partial h}{\partial x}\Delta x + \frac{\partial h}{\partial y}\Delta y$$
   Dividing by $\Delta s$ and taking $\Delta s \to 0$:
   $$g'(s) = \frac{\partial h}{\partial x}\frac{dx}{ds} + \frac{\partial h}{\partial y}\frac{dy}{ds}$$

4. **Compute $\frac{dx}{ds}$ and $\frac{dy}{ds}$:**
   These are the rates of change of your $x$ and $y$ coordinates per unit step $s$. Since $x(s) = x_0 + u_1 s$ and $y(s) = y_0 + u_2 s$:
   $$\frac{dx}{ds} = u_1, \qquad \frac{dy}{ds} = u_2$$

5. **Evaluate at $s = 0$ (where $(x(0), y(0)) = p$) and write as a dot product:**
   $$D_u h(p) = g'(0) = \frac{\partial h}{\partial x}(p)\,u_1 + \frac{\partial h}{\partial y}(p)\,u_2 = \left(\frac{\partial h}{\partial x}(p),\ \frac{\partial h}{\partial y}(p)\right) \cdot (u_1, u_2) = \nabla h(p) \cdot u$$

#### Concrete Example
Suppose at point $p$:
- Slope East is $\frac{\partial h}{\partial x}(p) = 3$, and slope North is $\frac{\partial h}{\partial y}(p) = 4$, so $\nabla h(p) = (3, 4)$.
- You walk in unit direction $u = (0.6, 0.8)$ (since $0.6^2 + 0.8^2 = 1$).
- Total rate of climb:
  $$D_u h(p) = (3 \times 0.6) + (4 \times 0.8) = 1.8 + 3.2 = 5$$

### Applications of the Gradient
- **Gradient Descent (Training Neural Networks):** To minimize a loss function $L(\theta)$, repeatedly step in the steepest downhill direction:
  $$\theta_{\text{new}} = \theta - \eta\,\nabla_\theta L(\theta)$$
- **Gradient Ascent (Maximizing Rewards / Likelihoods):** Step in the direction $+\eta\,\nabla_\theta J(\theta)$ to climb uphill.
- **Backpropagation:** Efficiently computes $\nabla_\theta L(\theta)$ across millions/billions of parameters using the Chain Rule.

---

## 3. Log-Probability and Gradient of Log ($\nabla \log f$)

### What Is Log-Probability ($\log p(x)$)?
Here $\log$ denotes the **natural logarithm ($\ln$)**. Since a probability satisfies $0 < p(x) \le 1$:
- $p(x) = 1$ (certain) $\implies \log p(x) = 0$
- $p(x) = 0.00000001 = 10^{-8}$ (very rare) $\implies \log p(x) \approx -18.4$
- $p(x) \to 0$ $\implies \log p(x) \to -\infty$

#### Intuitive Meaning: "Surprise" (Information Theory)
- **$-\log p(x)$** is called **surprisal** (or self-information): $0$ for a certain event, and a large positive number for a rare event.
- **$\log p(x)$** is **negative surprise**: higher (closer to $0$) means less surprising / more probable.
- For independent events, probabilities multiply ($p(A)p(B)$), while surprises **add** ($-\log p(A) - \log p(B)$).

### Definition and Formula: Gradient of Log
For any positive differentiable function $f(x_1, \dots, x_n) > 0$:

$$\nabla \log f = \frac{\nabla f}{f}$$

> **How to say it:** *"The gradient of the natural logarithm of $f$ equals the gradient of $f$ divided by $f$."* (Or casually: *"Grad log $f$ equals grad $f$ over $f$."*)

#### Step-by-Step Logical Proof
1. **Start with the 1D Chain Rule for $\log$:**
   $$\frac{d}{dx}\log f(x) = \frac{1}{f(x)} \cdot \frac{df}{dx}$$

2. **Apply it to every partial derivative of $f(x_1, \dots, x_n)$:**
   $$\frac{\partial}{\partial x_i}\log f = \frac{1}{f}\frac{\partial f}{\partial x_i} \qquad \text{for } i = 1, \dots, n$$

3. **Collect all partial derivatives into the gradient vector:**
   $$\nabla \log f = \left(\frac{1}{f}\frac{\partial f}{\partial x_1},\ \frac{1}{f}\frac{\partial f}{\partial x_2},\ \dots,\ \frac{1}{f}\frac{\partial f}{\partial x_n}\right)$$

4. **Factor out the common scalar $\frac{1}{f}$:**
   $$\nabla \log f = \frac{1}{f}\left(\frac{\partial f}{\partial x_1},\ \frac{\partial f}{\partial x_2},\ \dots,\ \frac{\partial f}{\partial x_n}\right) = \frac{\nabla f}{f}$$

### Meaning of $\nabla \log f$
- **Relative rate of change:** $\nabla f$ is the *absolute* rate of change; $\frac{\nabla f}{f}$ is the *relative (percentage)* rate of change.
- **Same uphill direction as $\nabla f$:** Because $f > 0$, multiplying $\nabla f$ by $\frac{1}{f} > 0$ scales its length without changing its direction. Therefore, **$\nabla \log f$ points in the exact same direction of fastest increase as $\nabla f$**.

### The Score Function
When $f$ is a probability distribution $p$, $\nabla \log p$ is called the **score function**—a compass pointing toward higher probability (lower surprise):

| Variant | Formula | Meaning |
| :--- | :--- | :--- |
| **Data score** *(Diffusion / Generative AI)* | $\nabla_x \log p(x)$ | Direction to nudge **data $x$** to make it more realistic / probable |
| **Parameter score** *(Statistics / RL)* | $\nabla_\theta \log p_\theta(x)$ | Direction to adjust **parameters $\theta$** to make observed data $x$ more likely |

### Key Applications in Machine Learning & LLMs

1. **Maximum Likelihood & Cross-Entropy Loss (LLM Pretraining):**
   - A sequence probability is a long product: $p(w_1, \dots, w_T) = \prod_{t=1}^T p(w_t \mid w_{<t})$.
   - Taking $\log$ prevents floating-point underflow ($0.1^{100} \to 0$) and turns the product into a clean sum: $\sum_{t=1}^T \log p(w_t \mid w_{<t})$.
   - Because $\nabla \log p$ shares the same uphill direction as $\nabla p$, maximizing log-probability finds the exact same optimum as maximizing probability.

2. **The Log-Derivative Trick (RL, REINFORCE, PPO, GRPO):**
   - Rearranging $\nabla \log f = \frac{\nabla f}{f}$ gives:
     $$\nabla f = f \cdot \nabla \log f$$
   - Applied to an expected reward under policy $p_\theta(x)$:
     $$\nabla_\theta \mathbb{E}_{x \sim p_\theta}[R(x)] = \sum_x \big(\nabla_\theta p_\theta(x)\big) R(x) = \sum_x p_\theta(x)\, R(x)\, \nabla_\theta \log p_\theta(x) = \mathbb{E}_{x \sim p_\theta}\!\big[R(x)\,\nabla_\theta \log p_\theta(x)\big]$$
   - This turns an intractable gradient into an expectation that can be estimated directly by **sampling** trajectories from the model.

3. **Canceling Unknown Normalizing Constants (Diffusion & Energy-Based Models):**
   - If $p(x) = \frac{\tilde{p}(x)}{Z}$ where $Z$ is an intractable normalizing constant:
     $$\nabla_x \log p(x) = \nabla_x \log \tilde{p}(x) - \underbrace{\nabla_x \log Z}_{= \, 0} = \nabla_x \log \tilde{p}(x)$$
   - Taking $\nabla \log$ completely eliminates $Z$.

---

## 4. Quick Reference Summary

| Concept | Notation | Type | One-Line Meaning |
| :--- | :---: | :---: | :--- |
| **Partial derivative** | $\frac{\partial h}{\partial x}(p)$ | Scalar | Rate of change of $h$ along one coordinate axis |
| **Directional derivative** | $D_u h(p) = \nabla h(p) \cdot u$ | Scalar | Rate of change of $h$ in any unit direction $u$ |
| **Gradient** | $\nabla h(p)$ | Vector | All first-order partial derivatives; points steepest uphill |
| **Log-probability** | $\log p(x)$ | Scalar ($\le 0$) | Negative surprise ($0$ = certain, large negative = rare) |
| **Gradient of log / Score** | $\nabla \log p = \frac{\nabla p}{p}$ | Vector | Relative rate of change; points toward higher probability / lower surprise |
