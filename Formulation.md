# Rigorous coupled wave analysis formulation

> This is a documentation to provide reference to important formula definition, and help people understand the implementation in the code. Some variable will have (`Variable Name`) to denote the short-form variable naming convention.

Rigorous coupled wave analysis (RCWA) is a method that solves [diffraction problem](#problem-definition) in periodic structure, such that we can leverage [Fourier decomposition](#fourier-decomposition) to help us formuate the problem into semi-analytical [matrix equation](#matrix-equation).

Using the [boundary condition](#boundary-condition), we can solve the equation and find the [diffraction efficiency](#diffraction-efficiency) of the device we are interested in.

# Problem Definition

RCWA aims to solve diffraction efficiency problem inside periodic structure, by finding eigen electric-magnetic field modes exisiting in the structure that obeys [Maxwell Equation](#maxwell-equation) under the assumption of [linear material](#linear-material-assumption), [source-free](#source-free-assumption), and [monochromatic](#monochromatic-assumption).

## Maxwell Equation

$$\nabla\cdot\vec D=\rho$$

$$\nabla\cdot\vec B=0$$

$$\nabla\times\vec E=-{\partial\vec B\over\partial t}$$

$$\nabla\times\vec H=\vec J+{\partial\vec D\over\partial t}$$

- $\vec D$ : Electric displacement
- $\vec B$ : Magnetic flux density
- $\vec H$ : Magnetic field vector (`H`)
- $\vec E$ : Electric field vector (`E`)
- $\rho$ : Charge density
- $J$ : Current density
- $t$ : time (`t`)

### Linear material assumption 
$$\vec D=\varepsilon\vec E$$

$$\vec B=\mu\vec H$$

- $\varepsilon$ : Permittivity
- $\mu$ : Permeability

###  Source-free assumption
$$\rho=0$$

$$J=0$$

### Monochromatic assumption
$$\vec E\propto e^{-i\omega t}$$

$$\vec H\propto e^{-i\omega t}$$
- $\omega$ : Angular frequency

### Normalization of magnetic field
$$\tilde{\vec H}=i\sqrt{\mu_0\over\varepsilon_0}\vec H$$

- $\varepsilon_0$ Free-space permittivity
- $\mu_0$ : Free-space permeability

$$\nabla\times\vec E=k_0\mu_r\tilde{\vec H}$$

$$\nabla\times\tilde{\vec H}=k_0\varepsilon_r\vec E$$

- $k_0$ : Free-space wave number $2\pi\over\lambda_0$
    - $\lambda_0$ : Free-space wavelength (`wl`)
- $\varepsilon_r$ : Relative permittivity $\varepsilon\over\varepsilon_0$ (`er`)
- $\mu_r$ : Relative permeability $\mu\over\mu_0$ (`ur`)

[How does this normalization determined?](Derivation#magnetic-field-normalization)

# Fourier decomposition

## Decomposition

### Plane-wave decomposition
$$\vec E(x,y;z)=\sum_{mn}\vec E(m,n;z)e^{i(k_x(m,n)x+k_y(m,n)y)}$$

$$\tilde{\vec H}(x,y;z)=\sum_{mn}\vec H(m,n;z)e^{i(k_x(m,n)x+k_y(m,n)y)}$$

- $\vec E(m,n;z)$ : Electric field coefficients
- $\vec H(m,n;z)$ : Magnetic field coefficients
- $k_x(m,n), k_y(m,n)$ : x, y component of the wave vector
- $m,n$ : Mode number, integer

### Fourier expension of the material
$$\varepsilon_r(x, y)=\sum_{mn}\varepsilon_r(m,n)e^{i(mG_xx+nG_yy)}$$

$$\mu_r(x,y)=\sum_{mn}\mu_r(m,n)e^{i(G_x(m, n)x+G_y(m, n)y)}$$

- $\varepsilon_r(m,n)$ : Permittivity coefficients
- $\mu_r(m,n)$ : Permeability coefficients
- $G_x, G_y$ : x, y component of the grating lattice vector

### Wave and grating lattice vector
$$k_x(m,n)=k_{0x}+G_x(m, n)$$

$$k_y(m,n)=k_{0y}+G_y(m, n)$$

For rectangular lattice:

$$G_x(m, n) = mG_{0x}$$

$$G_y(m, n) = nG_{0y}$$

- $k_{0x}, k_{0y}$ : x, y component of the incidence wave vector
- $G_{0x}, G_{0y}$ : x, y component of the grating lattice vector

## Convolution
For any field $U$ (ex. $E$ or $H$) interact with material coefficient $u$ (ex. $\varepsilon_r$ or $\mu_r$):

$$U(x,y;z)=\sum_{mn}U(m,n;z)e^{i(k_x(m,n)x+k_y(m,n)y)}$$

$$u(x, y)=\sum_{mn}u(m,n)e^{i(G_x(m, n)x+G_y(m, n)y)}$$

The effect of $u$ acts on $U$ is:

$$u(x,y;z)\cdot U(x,y;z)$$

$$=\sum_{mn}U(m,n;z)e^{i(k_x(m,n)x+k_y(m,n)y)}\cdot\sum_{mn}u(m,n)e^{i(G_x(m, n)x+G_y(m, n)y)}$$

$$=\sum_{m_1n_1m_2n_2}U(m_1,n_1;z)e^{i(k_x(m_1,n_1)x+k_y(m_1,n_1)y)}\cdot u(m_2,n_2)e^{i(G_x(m_2, n_2)x+G_y(m_2, n_2)y)}$$

$$=\sum_{m_1n_1m_2n_2}U(m_1,n_1;z)u(m_2,n_2)\cdot e^{i(k_x(m_1,n_1)x+k_y(m_1,n_1)y+G_x(m_2, n_2)x+G_y(m_2, n_2)y)}$$

$$=\sum_{m_1n_1m_2n_2}U(m_1,n_1;z)u(m_2,n_2)\cdot e^{i(k_x(m_1+m_2,n_1+n_2)x+k_y(m_1+m_2,n_1+n_2)y)}$$


# Matrix equation

(WIP)

# Boundary condition

(WIP)

## Scatter Matrix

(WIP)

# Diffraction Efficiency