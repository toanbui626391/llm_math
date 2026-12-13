# First-Order Taylor's Theorem (with Lagrange Remainder)

A beginner-friendly guide to linear approximation, exact error bounds, why the formula is true, and why it matters in machine learning and ODEs.

---

## 1. The Formula & How to Read It Out Loud

$$f(t + h) = f(t) + h f'(t) + R_1(h), \qquad R_1(h) = \frac{h^2}{2} f''(\xi), \quad \xi \in [t,\ t + h]$$

> **How to pronounce it:**
> *"f of t plus h equals f of t, plus h times f prime of t, plus the remainder R one of h — where R one of h equals h squared over two times f double-prime of xi, for some xi in the interval from t to t plus h."*

- **$\xi$** is the Greek letter **"xi"** *(pronounced "ksee" or "sigh")*.
- **$\xi \in [t,\ t + h]$** means *"$\xi$ is some number located somewhere between $t$ and $t + h$"*.

---

## 2. The Big Idea (Car-Driving Intuition)

Imagine **$f(t)$** is your **car's position** at time $t$, and you want to predict your position a small time $h$ later: **$f(t + h)$**.

1. **$f(t)$** — where you are **right now**.
2. **$h\, f'(t)$** — your **straight-line guess** ($\text{time} \times \text{current speed}$). If your speed never changed, this guess would be 100% exact.
3. **$R_1(h) = \frac{h^2}{2} f''(\xi)$** — the **exact error** caused by curving / accelerating during the step!
   - Notice $\frac{1}{2} h^2 f''(\xi)$ is literally the classic physics formula **$\frac{1}{2} a t^2$** for extra distance covered while accelerating.
   - Because your acceleration $f''$ might change slightly between $t$ and $t + h$, the theorem guarantees there is **at least one exact moment $\xi$** in $[t, t + h]$ whose acceleration $f''(\xi)$ makes the formula **exact** (not just an approximation).

---

## 3. Every Symbol Explained

| Symbol | Meaning |
| :---: | :--- |
| **$t$** | Starting point (e.g., current time) |
| **$h$** | Step size (how far forward we move from $t$) |
| **$f(t)$** | Current value of the function at $t$ |
| **$f'(t)$** | First derivative (slope / speed) at $t$ |
| **$f(t) + h f'(t)$** | **1st-order Taylor approximation** (straight tangent-line guess) |
| **$R_1(h)$** | **1st-order Remainder** (exact difference between the true value $f(t+h)$ and the straight-line guess) |
| **$f''(\xi)$** | Second derivative (curvature / acceleration) evaluated at some point $\xi$ between $t$ and $t + h$ |

---

## 4. Why Is This Formula True? (Step-by-Step Proof)

### Warm-Up: Check a Simple Quadratic (Constant Acceleration)
Suppose $f(t) = a t^2$ (so $f'(t) = 2at$ and $f''(t) = 2a$ is constant everywhere). Expand $f(t + h)$ using algebra:

$$f(t + h) = a(t + h)^2 = a t^2 + 2 a t h + a h^2 = \underbrace{f(t)}_{a t^2} + \underbrace{h f'(t)}_{h(2at)} + \underbrace{\frac{h^2}{2} f''(t)}_{\frac{h^2}{2}(2a)}$$

The $\frac{h^2}{2}$ appears naturally because the derivative of $h^2$ brings down a factor of $2$!

---

### Full Proof (Using Rolle's Theorem)
Assume $f$ is twice differentiable on $[t,\ t + h]$.

**Key tool (Rolle's Theorem):** If a smooth curve starts at height $0$ and ends at height $0$ (i.e., $g(t) = 0$ and $g(t+h) = 0$), then somewhere in between it must turn around and have a flat slope ($g'(\xi) = 0$).

1. **Name the unknown number we want to find:**
   Let $M$ be the exact constant that makes the equation true:
   $$f(t + h) = f(t) + h f'(t) + \frac{h^2}{2} M$$
   Our goal is to prove that **$M = f''(\xi)$** for some $\xi \in (t,\ t + h)$.

2. **Build a helper function $g(x)$ that equals $0$ at both ends:**
   Replace the starting point $t$ with a variable $x$ (so the remaining step size is $t + h - x$):
   $$g(x) = f(t + h) - f(x) - (t + h - x) f'(x) - \frac{(t + h - x)^2}{2} M$$
   Check the two endpoints:
   - At $x = t + h$: $g(t + h) = f(t + h) - f(t + h) - 0 - 0 = 0$.
   - At $x = t$: $g(t) = f(t + h) - f(t) - h f'(t) - \frac{h^2}{2} M = 0$ *(by Step 1!)*.

3. **Apply Rolle's Theorem:**
   Because $g(t) = 0$ and $g(t + h) = 0$, there must be some point $\xi \in (t,\ t + h)$ where **$g'(\xi) = 0$**.

4. **Differentiate $g(x)$ with respect to $x$** *(watch the middle terms cancel!)*:
   - Derivative of $f(t+h)$ (a constant) is $0$.
   - Derivative of $-f(x)$ is $-f'(x)$.
   - Derivative of $-(t+h-x)f'(x)$ (Product Rule) is $+f'(x) - (t+h-x)f''(x)$.
   - Derivative of $-\frac{(t+h-x)^2}{2} M$ (Chain Rule) is $+(t+h-x)M$.

   Add them up:
   $$g'(x) = \cancel{-f'(x)} + \cancel{f'(x)} - (t + h - x)f''(x) + (t + h - x)M = (t + h - x)\big(M - f''(x)\big)$$

5. **Plug in $x = \xi$ where $g'(\xi) = 0$:**
   $$(t + h - \xi)\big(M - f''(\xi)\big) = 0$$
   Since $\xi$ is strictly less than $t + h$, $(t + h - \xi) \neq 0$. Therefore:
   $$M - f''(\xi) = 0 \implies M = f''(\xi)$$

6. **Substitute $M = f''(\xi)$ back into Step 1:**
   $$\boxed{f(t + h) = f(t) + h f'(t) + \frac{h^2}{2} f''(\xi), \qquad \xi \in [t,\ t + h]}$$

---

## 5. Concrete Numerical Example

Let $f(t) = e^t$, starting at $t = 0$ with a small step $h = 0.1$:
- $f(0) = e^0 = 1$
- $f'(0) = e^0 = 1$
- **Straight-line guess:** $f(0) + h f'(0) = 1 + 0.1(1) = \mathbf{1.10000}$
- **True value:** $e^{0.1} \approx \mathbf{1.10517}$
- **Actual error:** $1.10517 - 1.10000 = \mathbf{0.00517}$

Now check the **Lagrange Remainder** formula!
Since $f''(x) = e^x$, for $\xi \in [0,\ 0.1]$ we know $1 \le e^\xi \le e^{0.1} \approx 1.105$, so:
$$R_1(0.1) = \frac{(0.1)^2}{2} e^\xi = 0.005 \cdot e^\xi \in [0.00500,\ 0.00553]$$

Sure enough, the actual error **$0.00517$** sits right inside $[0.00500,\ 0.00553]$!

---

## 6. Why We Care in Machine Learning, LLMs & ODEs

1. **Error shrinks as $h^2$ (Big-$O$ notation: $R_1(h) = O(h^2)$):**
   If you cut the step size $h$ in half, the error drops by **$4\times$**! If $h = 0.01$, then $h^2 = 0.0001$ ($100\times$ smaller than $h$).
2. **Gradient Descent & Learning Rates ($L$-Smoothness):**
   When optimizing a loss function $L(\theta)$, a single gradient descent step $\theta - \eta \nabla L(\theta)$ uses this exact formula (in multivariable form). If the curvature ($f''$, or Hessian) is bounded by $M$, the quadratic remainder $\frac{M}{2}\eta^2$ tells you the **maximum safe learning rate $\eta$** before training diverges!
3. **Euler's Method for ODEs (Diffusion Models & Flow Matching):**
   Sampling from an ODE takes small steps $x(t + h) \approx x(t) + h\, v(x(t), t)$. This formula proves that each Euler step has a local truncation error of $\frac{h^2}{2} x''(\xi) = O(h^2)$.

---

## 7. Quick Cheat Sheet

$$\underbrace{f(t + h)}_{\text{true next value}} = \underbrace{f(t)}_{\text{current value}} + \underbrace{h f'(t)}_{\text{straight-line step}} + \underbrace{\frac{h^2}{2} f''(\xi)}_{\text{curvature error } R_1(h)}$$

- **If $|f''(x)| \le M$ on $[t, t+h]$**, then you immediately get a guaranteed error bound:
  $$|R_1(h)| \le \frac{M}{2} h^2$$
