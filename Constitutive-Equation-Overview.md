# Constitutive Equation for Isotropic Hyperelastic Materials

This page summarizes the general stress formulation used in **hippoelasto** when working with incompressible, isotropic hyperelastic materials. The formulation is expressed in terms of **modified (isochoric) strain invariants**, allowing separation of volumetric and deviatoric effects.


## Cauchy Stress Expression

The Cauchy stress tensor is according to [1] is given by:

```math
\hspace{15mm} \boldsymbol{\sigma} =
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
```math
\boldsymbol{\sigma} = \frac{2}{J} \left[  \frac{\partial W}{\partial \bar{I}_1} + \bar{I}_1 \frac{\partial W}{\partial \bar{I}_2} \right] \bar{B} - \frac{2}{J}\frac{\partial W}{\partial \bar{I}_2}\bar{B}^2 + \left[\frac{\partial W}{\partial J} - \frac{2\bar{I}_1}{3J}\frac{\partial W}{\partial \bar{I}_1} - \frac{4\bar{I}_2}{3J} \frac{\partial W}{\partial \bar{I}_2}\right]\mathbf{I}
```

We will use the second formulation in the following derivation.

## Corotational Stress for Incompressible Hyperelasticity in Abaqus/Explicit

In Abaqus/Explicit, VUMAT subroutines require stresses to be expressed in the reference configuration. This is achieved by using the rotation tensor to convert the stress equation to its **corotational form** [4]:

```math
\sigma_{\mathrm{co}} = R^T \sigma R
```

Let's start by stating some tensor definitions

```math
B = F F^{\mathrm{T}} = R U^2 R^{\mathrm{T}}, \quad \quad \bar{B} = J^{-2/3} B, \quad \quad \bar{U} = J^{-1/3} U
```

The modified left Cauchy-Green strain tensor can therefore be expressed as
```math
\bar{B} = J^{2/3} R U^2 R^{\mathrm{T}} = J^{2/3} R \left(J^{1/3} \bar{U}\right)^2 R^\mathrm{T} = J^{-2/3} J^{2/3} R \bar{U}^2 R^{\mathrm{T}} = R \bar{U}^2 R^\mathrm{T}
```
Inserting the new term for $\bar{B}$ in the Cauchy stress tensor

```math
\boldsymbol{\sigma} = \frac{2}{J} \left[  \frac{\partial W}{\partial \bar{I}_1} + \bar{I}_1 \frac{\partial W}{\partial \bar{I}_2} \right] \left(R \bar{U}^2 R^\mathrm{T}\right) - \frac{2}{J}\frac{\partial W}{\partial \bar{I}_2}\left(R \bar{U}^2 R^\mathrm{T}\right)^2 + \left[\frac{\partial W}{\partial J} - \frac{2\bar{I}_1}{3J}\frac{\partial W}{\partial \bar{I}_1} - \frac{4\bar{I}_2}{3J} \frac{\partial W}{\partial \bar{I}_2}\right]\mathbf{I}
```

Inserting the newly formed Gauchy stress into the corotational form yields

```math
\boldsymbol{\sigma}_{\mathrm{co}} = R^\mathrm{T}\left\{\frac{2}{J} \left[  \frac{\partial W}{\partial \bar{I}_1} + \bar{I}_1 \frac{\partial W}{\partial \bar{I}_2} \right] \left(R \bar{U}^2 R^\mathrm{T}\right) - \frac{2}{J}\frac{\partial W}{\partial \bar{I}_2}\left(R \bar{U}^2 R^\mathrm{T}\right)^2 + \left[\frac{\partial W}{\partial J} - \frac{2\bar{I}_1}{3J}\frac{\partial W}{\partial \bar{I}_1} - \frac{4\bar{I}_2}{3J} \frac{\partial W}{\partial \bar{I}_2}\right]\mathbf{I}\right\}R
```

Applying the identity $\mathbf{R}^\mathrm{T} R = R \mathbf{R}^\mathrm{T} $

```math
 \bar{U}^2 = R^\mathrm{T} R \bar{U}^2 R^\mathrm{T} , \quad \bar{U}^4 = \left(R^\mathrm{T} R \bar{U}^2\right)
```

The corotational stress becomes

```math
\boldsymbol{\sigma}_{\mathrm{co}} = \frac{2}{J} \left[  \frac{\partial W}{\partial \bar{I}_1} + \bar{I}_1 \frac{\partial W}{\partial \bar{I}_2} \right] \bar{U}^2 - \frac{2}{J}\frac{\partial W}{\partial \bar{I}_2}\bar{U}^4 + \left[\frac{\partial W}{\partial J} - \frac{2\bar{I}_1}{3J}\frac{\partial W}{\partial \bar{I}_1} - \frac{4\bar{I}_2}{3J} \frac{\partial W}{\partial \bar{I}_2}\right]\mathbf{I}
```

To ease the implementation, define the rotated Cauchy–Green tensor

```math
B = R U^2 R^\mathrm{T} ↔ B^{★} = R^\mathrm{T} B R = U^2
```

Given $U = J^{1/3} \bar{U}$ yields
```math
B^{★} = U^2 = \left(J^{1/3} \bar{U}\right)^2 \leftrightarrow \bar{U}^2 = J^{-2/3} B^{★}
```

Equivalent to the modified rotated Gauchy-Green tensor
```math
\bar{B}^{★} = J^{-2/3} B^{★} = \bar{U}^2
```

Inserting the definition of $\bar{B}^{★}$ into the corotational term finally gives:
```math
\boldsymbol{\sigma}_{\mathrm{co}} = \frac{2}{J} \left[  \frac{\partial W}{\partial \bar{I}_1} + \bar{I}_1 \frac{\partial W}{\partial \bar{I}_2} \right] \bar{B}^{★} - \frac{2}{J}\frac{\partial W}{\partial \bar{I}_2}\left(\bar{B}^{★}\right)^2 + \left[\frac{\partial W}{\partial J} - \frac{2\bar{I}_1}{3J}\frac{\partial W}{\partial \bar{I}_1} - \frac{4\bar{I}_2}{3J} \frac{\partial W}{\partial \bar{I}_2}\right]\mathbf{I}
```

### 📖 References
Nonlinear Solid Mechanics: A Continuum Approach for Engineering by Gerhard A. Holzapfel