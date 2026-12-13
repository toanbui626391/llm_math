# A Drifting Thermometer: Total Derivatives, Integral Differentiation, and JVPs

A research-friendly, intuition-first guide to three foundational tools in applied math and machine learning—connected through one physical story.

---

## 0. The Unifying Story: One Thermometer, Three Questions

Imagine an ocean whose temperature $T(x, t)$ varies across **space** ($x$) and **time** ($t$). You drop a **drifting thermometer** into the water, and currents carry it along a path $x(t)$ with velocity $v(t) = \dot{x}(t) = \frac{dx}{dt}$.

This single setup naturally leads to **three core calculus tools** you will see constantly in ML, physics, and ODE/diffusion papers:

1. **Total Derivative:** How fast does the thermometer's reading change as it drifts?
2. **Integral Differentiation (Leibniz Rule):** If you track a **moving patch of water**, how fast does the *total heat inside the patch* change?
3. **Jacobian-Vector Product (JVP):** If the drifting sensor measures **many quantities at once** (temperature, pressure, salinity), how fast does the entire measurement vector change—and how do JAX/PyTorch compute it without building giant matrices?

---

## 1. Total Derivatives (The Material Derivative)

### The Question
At time $t$, the thermometer sits at position $x(t)$ and reads $g(t) = T\big(x(t),\ t\big)$.
**How fast is the number on the thermometer's screen changing right now?**

### The Formula

$$\frac{d}{dt} T\big(x(t),\ t\big) = \underbrace{\frac{\partial T}{\partial t}}_{\substack{\text{local change}\\\text{(water warming in place)}}} + \underbrace{\nabla_x T \cdot \dot{x}(t)}_{\substack{\text{drift change}\\\text{(moving into warmer water)}}}$$

> **How to read it:** *"The total time derivative of $T(x(t), t)$ equals the partial derivative of $T$ with respect to $t$, plus the spatial gradient of $T$ dot the velocity $\dot{x}(t)$."*

*(In physics and fluid dynamics, this is called the **material derivative**, often written $\frac{DT}{Dt}$.)*

### Why Is It True? (Step-by-Step)
Take a tiny time step $\Delta t$:
1. Time advances by $\Delta t$, so the water at your current spot warms by $\approx \frac{\partial T}{\partial t}\,\Delta t$.
2. Meanwhile, the thermometer drifts by $\Delta x \approx \dot{x}(t)\,\Delta t$. Moving by $\Delta x$ changes the temperature by $\approx \nabla_x T \cdot \Delta x$ *(just like a directional derivative!)*.
3. Add both effects together:
   $$\Delta T \approx \frac{\partial T}{\partial t}\,\Delta t + \nabla_x T \cdot \big(\dot{x}(t)\,\Delta t\big)$$
4. Divide by $\Delta t$ and let $\Delta t \to 0$:
   $$\frac{dT}{dt} = \frac{\partial T}{\partial t} + \nabla_x T \cdot \dot{x}(t)$$

### Crucial Distinction: $\frac{\partial T}{\partial t}$ vs. $\frac{dT}{dt}$
- **Partial derivative ($\frac{\partial T}{\partial t}$):** Stand **completely still** at a fixed spot $x$ and watch the temperature change.
- **Total derivative ($\frac{dT}{dt}$):** **Ride along** with the drifting thermometer as both $t$ and $x(t)$ change together.

### Concrete Example
Suppose $T(x, t) = 2t + 3x$ (the ocean warms by $2^\circ$/sec everywhere, and gets $3^\circ$ warmer per meter East), and the thermometer drifts East at $v = \dot{x}(t) = 4\text{ m/s}$:
- Standing still: $\frac{\partial T}{\partial t} = 2^\circ\text{/s}$
- Drifting into warmer water: $\nabla_x T \cdot v = 3 \times 4 = 12^\circ\text{/s}$
- **Total rate on the thermometer's screen:** $\frac{dT}{dt} = 2 + 12 = \mathbf{14^\circ\text{/s}}$.

### Where PhD Students See This
- **ODEs & Continuous Normalizing Flows / Flow Matching:** Tracking how a quantity $f(x(t), t)$ (like log-probability $\log p(x(t), t)$ or energy) evolves along a learned trajectory $\dot{x} = v_\theta(x, t)$.
- **Optimization:** Viewing gradient flow $\dot{\theta}(t) = -\nabla L(\theta)$:
  $$\frac{d}{dt} L\big(\theta(t)\big) = \nabla L \cdot \dot{\theta} = -\|\nabla L\|^2 \le 0$$
  *(A one-line proof that gradient flow never increases the loss!)*

---

## 2. Integral Differentiation (Leibniz Integral Rule)

### The Question
Now suppose instead of one thermometer, you track a **1D moving window** of water from $x = a(t)$ to $x = b(t)$, and compute the **total heat** inside that window:

$$I(t) = \int_{a(t)}^{b(t)} T(x, t)\, dx$$

**How fast is the total heat $I(t)$ changing?**

### The Formula (Leibniz Integral Rule)

$$\frac{d}{dt} \int_{a(t)}^{b(t)} T(x, t)\, dx = \underbrace{\int_{a(t)}^{b(t)} \frac{\partial T}{\partial t}(x, t)\, dx}_{\text{water heating up inside the window}} + \underbrace{T\big(b(t), t\big)\, b'(t)}_{\text{right edge sweeping in new water}} - \underbrace{T\big(a(t), t\big)\, a'(t)}_{\text{left edge leaving water behind}}$$

### Why Is It True? (Intuition + Chain Rule)
Over a tiny time $\Delta t$, the total heat inside $[a(t), b(t)]$ changes for **three separate reasons**:
1. **Inside the window:** Every slice $dx$ warms up by $\frac{\partial T}{\partial t}\Delta t$, adding $\left(\int_a^b \frac{\partial T}{\partial t}\,dx\right)\Delta t$.
2. **At the right edge $b(t)$:** The right boundary moves by $\Delta b \approx b'(t)\Delta t$, sweeping in a thin strip of height $T(b(t), t)$ and width $b'(t)\Delta t$ → adds $+T(b(t), t)\,b'(t)\Delta t$.
3. **At the left edge $a(t)$:** The left boundary moves by $\Delta a \approx a'(t)\Delta t$, leaving behind a thin strip of height $T(a(t), t)$ and width $a'(t)\Delta t$ → subtracts $-T(a(t), t)\,a'(t)\Delta t$.

Divide by $\Delta t$ and let $\Delta t \to 0$ to get Leibniz's Rule!

### Two Special Cases You Use Constantly

#### Case A: Fixed Boundaries ($a, b$ don't depend on $t$)
When $a'(t) = 0$ and $b'(t) = 0$, the two boundary terms vanish and you can **push the derivative straight inside the integral**:

$$\frac{d}{dt} \int_a^b T(x, t)\, dx = \int_a^b \frac{\partial T}{\partial t}(x, t)\, dx$$

*(Technically requires $T$ and $\frac{\partial T}{\partial t}$ to be well-behaved/dominated—in practice, smooth bounded functions always satisfy this.)*

#### Case B: Moving Region in 2D / 3D (Reynolds Transport Theorem)
If a whole 2D/3D cloud of water $\Omega(t)$ drifts with velocity field $v$, the exact higher-dimensional version of Leibniz's Rule is:

$$\frac{d}{dt} \int_{\Omega(t)} T(x, t)\, dV = \int_{\Omega(t)} \frac{\partial T}{\partial t}\, dV + \oint_{\partial \Omega(t)} T\,(v \cdot n)\, ds$$

Notice how this connects directly to the **Flux Integral** and **Divergence Theorem**: the boundary term is literally the flux of $T$ swept across the moving border $\partial \Omega(t)$!

### Where PhD Students See This
- **Differentiating Expectations in ML:**
  An expectation is just an integral: $\mathbb{E}_{x \sim p}[L(x, \theta)] = \int p(x)\, L(x, \theta)\, dx$.
  - When $p(x)$ **does not depend on $\theta$**, push $\nabla_\theta$ straight inside:
    $$\nabla_\theta \mathbb{E}_{x \sim p}[L(x, \theta)] = \mathbb{E}_{x \sim p}[\nabla_\theta L(x, \theta)]$$
    *(This is why mini-batch SGD works!)*
  - When $p_\theta(x)$ **does depend on $\theta$** (as in RL / VAEs), you apply the product rule / log-derivative trick ($\nabla p_\theta = p_\theta \nabla \log p_\theta$) or the reparameterization trick.
- **Deriving the Continuity Equation in Diffusion & Flow Matching:** Applying $\frac{d}{dt}\int_\Omega p(x, t)\,dV = \int_\Omega \frac{\partial p}{\partial t}\,dV$ and equating it to $-\oint_{\partial \Omega} (p v)\cdot n\,ds$ gives $\frac{\partial p}{\partial t} = -\nabla \cdot (p v)$.

---

## 3. Jacobian-Vector Products (JVPs)

### The Question
Now upgrade your drifting thermometer to a **multi-sensor probe** that measures **$m$ numbers at once**—say temperature, pressure, and salinity—at an $n$-dimensional position $x \in \mathbb{R}^n$:

$$f(x) = \begin{bmatrix} f_1(x) \\ f_2(x) \\ \vdots \\ f_m(x) \end{bmatrix} \in \mathbb{R}^m$$

If the probe moves from $x$ with velocity $v = \dot{x}(t) \in \mathbb{R}^n$, **how fast does the entire $m$-dimensional measurement vector $f(x(t))$ change?**

### The Jacobian Matrix $J_f(x)$
For a 1-output function $h: \mathbb{R}^n \to \mathbb{R}$, all first derivatives form a **gradient vector** $\nabla h(x) \in \mathbb{R}^n$.

For an $m$-output function $f: \mathbb{R}^n \to \mathbb{R}^m$, stacking the gradients of all $m$ outputs as rows forms the **$m \times n$ Jacobian matrix**:

$$J_f(x) = \begin{bmatrix} \nabla f_1(x)^\top \\ \nabla f_2(x)^\top \\ \vdots \\ \nabla f_m(x)^\top \end{bmatrix} = \begin{bmatrix} \frac{\partial f_1}{\partial x_1} & \cdots & \frac{\partial f_1}{\partial x_n} \\ \vdots & \ddots & \vdots \\ \frac{\partial f_m}{\partial x_1} & \cdots & \frac{\partial f_m}{\partial x_n} \end{bmatrix} \in \mathbb{R}^{m \times n}$$

### The JVP Formula
Apply the Total Derivative (Chain Rule) to every component $f_i(x(t))$ at once:

$$\frac{d}{dt} f\big(x(t)\big) = \begin{bmatrix} \nabla f_1(x) \cdot v \\ \nabla f_2(x) \cdot v \\ \vdots \\ \nabla f_m(x) \cdot v \end{bmatrix} = J_f(x)\, v \in \mathbb{R}^m$$

This product **$J_f(x)\, v$** is called a **Jacobian-Vector Product (JVP)**!

Equivalently, it is simply the **directional derivative of a vector-valued function** in direction $v$:

$$\text{JVP}(f, x, v) = J_f(x)\, v = \lim_{s \to 0} \frac{f(x + s v) - f(x)}{s}$$

### The Autodiff Superpower: You Never Build the Matrix $J_f(x)$!
Suppose $f$ is a neural network mapping $n = 1{,}000{,}000$ parameters to $m = 1{,}000{,}000$ outputs.
- Explicitly forming $J_f(x)$ would require **$10^{12}$ numbers** (terabytes of memory—impossible!).
- Yet computing the **JVP** $J_f(x)\, v$ for a single direction $v$ costs only **~1–2× a single forward pass** of $f(x)$!

**How? Forward-Mode Autodiff (Dual Numbers):**
Carry each value together with its tiny drift (tangent) as a pair $(x,\ v)$, thinking of it as $x + \epsilon v$ where $\epsilon^2 = 0$:
- Addition: $(a + \epsilon \dot{a}) + (b + \epsilon \dot{b}) = (a + b) + \epsilon(\dot{a} + \dot{b})$
- Multiplication: $(a + \epsilon \dot{a})(b + \epsilon \dot{b}) = ab + \epsilon(a\dot{b} + \dot{a}b)$ *(Product Rule!)*
- Any function $\phi$: $\phi(a + \epsilon \dot{a}) = \phi(a) + \epsilon\,\phi'(a)\dot{a}$ *(Chain Rule!)*

At the end of a single forward pass through the network, the real part is **$f(x)$** and the $\epsilon$-part is the **exact JVP $J_f(x)\, v$**—with zero matrix construction and zero extra memory for saving activations!

### JVP vs. VJP (Forward-Mode vs. Reverse-Mode / Backprop)

| Property | **JVP** (Forward-Mode Autodiff) | **VJP** (Reverse-Mode / Backprop) |
| :--- | :--- | :--- |
| **Computes** | $J_f(x)\, v \in \mathbb{R}^m$ | $u^\top J_f(x) \in \mathbb{R}^n$ |
| **Question answered** | *"If I nudge input $x$ in direction $v$, how do **all $m$ outputs** change?"* | *"To increase a weighted output $u^\top f(x)$, how should I nudge **all $n$ inputs**?"* |
| **Best when** | Few inputs, many outputs ($n \ll m$), or 1 specific direction $v$ | Many inputs, 1 scalar loss ($n \gg m$, e.g., LLM training!) |
| **Memory** | Low (no need to store intermediate activations) | Higher (must store activations for backward pass) |
| **In JAX / PyTorch** | `jax.jvp(f, (x,), (v,))` / `torch.func.jvp` | `jax.vjp(f, x)` / `loss.backward()` |

### Concrete Example
Let $f(x_1, x_2) = \begin{bmatrix} x_1 x_2 \\ x_1^2 + 3 x_2 \end{bmatrix}$ at $x = (2, 1)$, drifting with velocity $v = (1, -1)$:
- Jacobian:
  $$J_f(x) = \begin{bmatrix} x_2 & x_1 \\ 2x_1 & 3 \end{bmatrix} \implies J_f(2, 1) = \begin{bmatrix} 1 & 2 \\ 4 & 3 \end{bmatrix}$$
- JVP:
  $$J_f(2, 1)\, v = \begin{bmatrix} 1 & 2 \\ 4 & 3 \end{bmatrix} \begin{bmatrix} 1 \\ -1 \end{bmatrix} = \begin{bmatrix} 1 - 2 \\ 4 - 3 \end{bmatrix} = \begin{bmatrix} -1 \\ +1 \end{bmatrix}$$
- **Meaning:** At $(2, 1)$, moving in direction $(1, -1)$ makes output $f_1$ decrease at rate $-1$ and output $f_2$ increase at rate $+1$.

### Where PhD Students See JVPs
- **Hessian-Vector Products (HVPs):** Applying a JVP to the gradient function $\nabla L(\theta)$ computes $H(\theta)\, v$ in $O(1)$ passes without ever building the $n \times n$ Hessian!
- **Hutchinson's Trace Estimator (Diffusion / Continuous Normalizing Flows):** Estimating divergence $\nabla \cdot v_\theta(x) = \text{tr}(J_{v_\theta}(x)) = \mathbb{E}_{\epsilon}[\epsilon^\top J_{v_\theta}(x)\,\epsilon]$ using fast JVPs!
- **Sensitivity Analysis & Physics-Informed Neural Networks (PINNs):** Computing directional/time derivatives along trajectories directly with `jvp`.

---

## 4. Putting All Three Together: Quick Reference

| Tool | Thermometer Picture | Core Formula | Output Type |
| :--- | :--- | :--- | :---: |
| **Total Derivative** | 1 drifting thermometer reading $T(x(t), t)$ | $\frac{dT}{dt} = \frac{\partial T}{\partial t} + \nabla_x T \cdot \dot{x}$ | Scalar |
| **Leibniz Integral Rule** | Total heat inside a moving window $[a(t), b(t)]$ | $\frac{d}{dt}\int_{a(t)}^{b(t)} T\,dx = \int_{a(t)}^{b(t)} \frac{\partial T}{\partial t}\,dx + T(b)b' - T(a)a'$ | Scalar |
| **JVP** | Drifting multi-sensor probe $f(x(t)) \in \mathbb{R}^m$ | $\frac{d}{dt} f(x(t)) = J_f(x)\,\dot{x} = \lim_{s\to 0}\frac{f(x+s\dot{x})-f(x)}{s}$ | Vector ($\mathbb{R}^m$) |

**One unifying principle:** Every single one of these formulas is just the **Chain Rule**—tracking how a quantity changes when both **time** and **position (or boundaries)** move together!
