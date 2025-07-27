# Constitutive Equation for Incompressible Isotropic Hyperelastic Materials

This page summarizes the general stress formulation used in **hippoelasto** when working with incompressible, isotropic hyperelastic materials. The formulation is expressed in terms of **modified (isochoric) strain invariants**, allowing separation of volumetric and deviatoric effects.


## Cauchy Stress Expression

The Cauchy stress tensor is according to [1] is given by:

```math
\boldsymbol{\sigma} =
2 J^{-1} \left[ 
  \left( \frac{\partial W}{\partial \bar{I}_1} + \bar{I}_1 \frac{\partial W}{\partial \bar{I}_2} \right) \bar{\mathbf{B}}
  - \frac{\partial W}{\partial \bar{I}_2} \bar{\mathbf{B}}^2
\right]
+
\left[
  \frac{\partial W}{\partial J}
  - \frac{2}{3J}
  \left(
    \bar{I}_1 \frac{\partial W}{\partial \bar{I}_1}
    + 2 \bar{I}_2 \frac{\partial W}{\partial \bar{I}_2}
  \right)
\right] \mathbf{I}
```

### 📖 References
Nonlinear Solid Mechanics: A Continuum Approach for Engineering by Gerhard A. Holzapfel