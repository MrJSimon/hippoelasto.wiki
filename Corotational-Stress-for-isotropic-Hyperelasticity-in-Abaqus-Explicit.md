In Abaqus/Explicit, VUMAT subroutines require stresses to be expressed in the reference configuration. This is achieved by using the rotation tensor to convert the stress equation to its **corotational form**:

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

### 📚 Nomenclature

| Symbol                                      | Description                                                                 |
|---------------------------------------------|-----------------------------------------------------------------------------|
| $\boldsymbol{\sigma}$                      | Cauchy stress tensor                                                        |
| $\boldsymbol{\sigma}_{\mathrm{co}}$        | Corotational Cauchy stress tensor                                           |
| $\mathbf{F}$                                | Deformation gradient                                                        |
| $J$                                         | Determinant of $\mathbf{F}$; represents volume change                       |
| $\mathbf{R}$                                | Rotation tensor (from polar decomposition $\mathbf{F} = \mathbf{R}\mathbf{U}$) |
| $\mathbf{U}$                                | Right stretch tensor (symmetric, positive-definite)                         |
| $\bar{\mathbf{U}}$                          | Modified (isochoric) right stretch tensor, $\bar{\mathbf{U}} = J^{-1/3} \mathbf{U}$ |
| $\mathbf{B}$                                | Left Cauchy–Green tensor, $\mathbf{B} = \mathbf{F} \mathbf{F}^{\mathrm{T}}$ |
| $\bar{\mathbf{B}}$                          | Modified left Cauchy–Green tensor, $\bar{\mathbf{B}} = J^{-2/3} \mathbf{B}$ |
| $\mathbf{B}^{\star}$                        | Rotated left Cauchy–Green tensor, $\mathbf{B}^{\star} = \mathbf{R}^{\mathrm{T}} \mathbf{B} \mathbf{R}$ |
| $\bar{\mathbf{B}}^{\star}$                  | Modified rotated left Cauchy–Green tensor, $\bar{\mathbf{B}}^{\star} = J^{-2/3} \mathbf{B}^{\star}$ |
| $\bar{I}_1$                                 | First modified strain invariant                                             |
| $\bar{I}_2$                                 | Second modified strain invariant                                            |
| $W$                                         | Strain energy density function                                              |
| $\frac{\partial W}{\partial \bar{I}_1}$     | Partial derivative of $W$ with respect to $\bar{I}_1$                       |
| $\frac{\partial W}{\partial \bar{I}_2}$     | Partial derivative of $W$ with respect to $\bar{I}_2$                       |
| $\frac{\partial W}{\partial J}$             | Partial derivative of $W$ with respect to $J$                               |
| $\mathbf{I}$                                | Identity tensor                                                             |

## 📖 References
Nonlinear Solid Mechanics: A Continuum Approach for Engineering by Gerhard A. Holzapfel

A Constitutive Model for Both Low and High Strain Non-Linearities in Highly Filled Elastomers and Implementation with User-Defined Material Subroutines in Abaqus by HOHENBERGER et. al. 