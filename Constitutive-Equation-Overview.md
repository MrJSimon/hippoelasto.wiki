# Constitutive Equation for Isotropic Hyperelastic Materials

This page summarizes the general stress formulation used in **hippoelasto** when working with incompressible, isotropic hyperelastic materials. 
The formulation is expressed in terms of **modified (isochoric) strain invariants**, allowing separation of volumetric and deviatoric effects.


## Cauchy Stress Expression

The Cauchy stress tensor is according to [1] is given by:

```math
\boldsymbol{\sigma} = 
\underbrace{
\frac{2}{J} \left[  \frac{\partial W}{\partial \bar{I}_1} + \bar{I}_1 \frac{\partial W}{\partial \bar{I}_2} \right] \bar{B}
- \frac{2}{J}\frac{\partial W}{\partial \bar{I}_2}\bar{B}^2
}_{\text{deviatoric part}}
+
\underbrace{
\left[\frac{\partial W}{\partial J}
- \frac{2\bar{I}_1}{3J}\frac{\partial W}{\partial \bar{I}_1}
- \frac{4\bar{I}_2}{3J} \frac{\partial W}{\partial \bar{I}_2}\right]\mathbf{I}
}_{\text{volumetric part}}
```
### 📚 Nomenclature
| Symbol                                     | Description                                                              |
|--------------------------------------------|--------------------------------------------------------------------------|
| $\boldsymbol{\sigma}$                      | Cauchy stress tensor                                                     |
| $J$                                        | Determinant of the deformation gradient $\mathbf{F}$                     |
| $W$                                        | Strain energy density function                                           |
| $\bar{I}_1$                                | First modified invariant of the right Cauchy–Green tensor                |
| $\bar{I}_2$                                | Second modified invariant of the right Cauchy–Green tensor               |
| $\bar{\mathbf{B}}$                         | Modified left Cauchy–Green tensor                                        |
| $\mathbf{I}$                               | Identity tensor                                                          |
| $\frac{\partial W}{\partial \bar{I}_1}$    | Partial derivative of $W$ with respect to $\bar{I}_1$                    |
| $\frac{\partial W}{\partial \bar{I}_2}$    | Partial derivative of $W$  with respect to $\bar{I}_2$                   |
| $\frac{\partial W}{\partial J}$            | Partial derivative of $W$ with respect to $J$                            |

## 📖 References
Nonlinear Solid Mechanics: A Continuum Approach for Engineering by Gerhard A. Holzapfel