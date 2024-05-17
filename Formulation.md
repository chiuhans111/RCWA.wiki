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

[How does this normalization determined?](wiki/Derivation.md#magnetic-field-normalization)

# Fourier decomposition
$$\vec E(x,y;z)=\sum_{mn}\vec E(m,n;z)e^{i(k_x(m,n)x+k_y(m,n)y)}$$

$$\tilde{\vec H}(x,y;z)=\sum_{mn}\vec H(m,n;z)e^{i(k_x(m,n)x+k_y(m,n)y)}$$

- $\vec E(m,n;z)$ : Electric field coefficients
- $\vec H(m,n;z)$ : Magnetic field coefficients
- $m,n$ : Mode number, integer

$$\varepsilon_r(x, y)=\sum_{mn}\varepsilon_r(m,n)e^{i(mG_xx+nG_yy)}$$

$$\mu_r(x,y)=\sum_{mn}\mu_r(m,n)e^{i(mG_xx+nG_yy)}$$

- $\varepsilon_r(m,n)$ : Permittivity coefficients
- $\mu_r(m,n)$ : Permeability coefficients

# Matrix equation

(WIP)

# Boundary condition

(WIP)

## Scatter Matrix

(WIP)

# Diffraction Efficiency