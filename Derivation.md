# Derivation

This page documents the important derivation to help people better understand the relationship between formulas and variables.

## Magnetic Field Normalization
If we apply linear, source-free, monochromatic assumptions to the [maxwell equation](Formulation#maxwell-equation), we get the following equation:

$$\nabla\times\vec E=i\omega\mu\vec H$$

$$\nabla\times\vec H=-i\omega\varepsilon\vec E$$

Where the value of $\mu$ and $\varepsilon$ in free-space is:

- $\varepsilon_0 = 8.8541878128(13)×10^{−12}$ F⋅m<sup>−1</sup>
- $\mu_0 = 1.25663706212(19)×10^{−6}$ N⋅A<sup>−2</sup>

The angular frequency of the visible light is typically $2.7×10^{15}$ rad/s to $4.7×10^{15}$ rad/s, which is hard to compute, and leads to larger numerical error.

If we introduce a normalization term as $\tilde{\vec H}=\alpha\vec H$, the equation becomes:

$$\nabla\times\vec E=({i\omega\mu\over\alpha})\tilde{\vec H}$$

$$\nabla\times\tilde{\vec H}=(-i\omega\varepsilon\alpha)\vec E$$

We can balance the coefficient in free-space condition as:

$${i\omega\mu_0\over\alpha}=-i\omega\varepsilon_0\alpha$$

Result in:

$$\alpha^2=-{\mu_0\over\varepsilon_0}$$

$$\alpha=i\sqrt{\mu_0\over\varepsilon_0}$$

Therefore, the coefficient becomes:

$${i\omega\mu\over\alpha}=\omega\mu_r\mu_0\sqrt{\varepsilon_0\over\mu_0}=\omega\mu_r\sqrt{\mu_0\varepsilon_0}={\omega\over c}\mu_r=k_0\mu_r$$

$$-i\omega\varepsilon\alpha=\omega\varepsilon_r\varepsilon_0\sqrt{\mu_0\over\varepsilon_0}=\omega\varepsilon_r\sqrt{\mu_0\varepsilon_0}={\omega\over c}\varepsilon_r=k_0\varepsilon_r$$

- $c$ : Speed of light in free-space ${1\over\sqrt{\mu_0\varepsilon_0}}={\omega\over k_0}$
- $k_0$ : Wave number in free-space $2\pi\over\lambda_0$
- $\lambda_0$ : Free-space wavelength

## Fourier Convolution
For any field $U$ (ex. $E$ or $H$) interact with material coefficient $u$ (ex. $\varepsilon_r$ or $\mu_r$):

$$U(x,y;z)=\sum_{mn}U(m,n;z)e^{i(k_x(m,n)x+k_y(m,n)y)}$$

$$u(x, y)=\sum_{mn}u(m,n)e^{i(G_x(m, n)x+G_y(m, n)y)}$$

The effect of $u$ acts on $U$ is:

$$u(x,y;z)\cdot U(x,y;z)$$

$$=\sum_{mn}u(m,n)e^{i(G_x(m, n)x+G_y(m, n)y)}\cdot\sum_{mn}U(m,n;z)e^{i(k_x(m,n)x+k_y(m,n)y)}$$

$$=\sum_{m_1n_1m_2n_2} u(m_2,n_2)e^{i(G_x(m_2, n_2)x+G_y(m_2, n_2)y)}\cdot U(m_1,n_1;z)e^{i(k_x(m_1,n_1)x+k_y(m_1,n_1)y)}$$

$$=\sum_{m_1n_1m_2n_2}u(m_2,n_2)U(m_1,n_1;z)\cdot e^{i(G_x(m_2, n_2)x+G_y(m_2, n_2)y+k_x(m_1,n_1)x+k_y(m_1,n_1)y)}$$

$$=\sum_{m_1n_1m_2n_2}u(m_2,n_2)U(m_1,n_1;z)\cdot e^{i(k_x(m_1+m_2,n_1+n_2)x+k_y(m_1+m_2,n_1+n_2)y)}$$

$$=\sum_{mn}\sum_{m_1n_1}u(m-m_1,n-n_1)U(m_1,n_1;z)\cdot e^{i(k_x(m,n)x+k_y(m,n)y)}$$

Therefore if we only focus on the coefficient:

$$u(x,y;z)\cdot U(x,y;z) = U'(x,y;z)$$

$$U'(x,y;z)=\sum_{mn}U'(m,n;z)e^{i(k_x(m,n)x+k_y(m,n)y)}$$

$$U'(m,n;z)=\sum_{m_1n_1}U(m_1,n_1;z)u(m-m_1,n-n_1)$$