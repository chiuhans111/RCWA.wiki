# Derivation

This page documents the important derivation to help people better understand the relationship between formulas and variables.

## Magnetic Field Normalization
we can observe if we apply linear, source-free, monochromatic assumption, we get the following equation:

$$\nabla\times\vec E=i\omega\mu\vec H$$

$$\nabla\times\vec H=-i\omega\varepsilon\vec E$$

Where the value of $\mu$ and $\varepsilon$ in free-space is:

- $\varepsilon_0 = 8.8541878128(13)×10^{−12}$ F⋅m−1
- $\mu_0 = 1.25663706212(19)×10^{−6}$ N⋅A−2

And the angular frequency of the visible light is typically $2.7×10^{15}$ rad/s to $4.7×10^{15}rad/s$, which is hard to compute.

If we introduce a normalization term as $\tilde{\vec H}=\alpha\vec H$, the equation becomes:

$$\nabla\times\vec E=({i\omega\mu\over\alpha})\tilde{\vec H}$$

$$\nabla\times\tilde{\vec H}=(-i\omega\varepsilon\alpha)\vec E$$

We can balance the coefficient in free-space condition as:

$${i\omega\mu_0\over\alpha}=-i\omega\varepsilon_0\alpha$$

Result in:

$$\alpha^2=-{\mu_0\over\varepsilon_0}$$

$$\alpha=i\sqrt{\mu_0\over\varepsilon_0}$$