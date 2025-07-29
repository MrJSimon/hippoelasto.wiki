# Introduction
It is assumed that nominal stress–strain data from uniaxial tension testing has been provided. To model the mechanical response of the material under such loading, a uniaxial deformation state is considered, characterized by a diagonal deformation gradient. This deformation is governed by a prescribed stretch in the loading direction, with the transverse directions defined by a Poisson-like relationship. The corresponding first Piola–Kirchhoff stress is derived from a strain energy density function, incorporating both deviatoric and volumetric contributions. To identify the optimal material parameters, an optimization problem is formulated to minimize the discrepancy between the model-predicted stress and the experimental data.

# Uniaxial tension
During deformation the material is assumed to follow a uniaxial tension state represented using the deformation gradient
```math
\mathrm{F} = 
\begin{bmatrix}
\lambda_{11} & 0      & 0 \\ 
0      & \lambda_{22} & 0 \\
0      & 0      & \lambda_{33} \\
\end{bmatrix}, \quad \lambda_{11} = \lambda_{33} = \lambda_{22}^{-\nu} = \left(1+\epsilon_{22}\right)^{-\nu} 
```
The first Piola-Kirshoff is given by
```math
\mathrm{P} = \frac{\partial W(\mathrm{F})}{\partial \mathrm{F}} = 
\begin{bmatrix}
\frac{\partial W}{\partial F_{11}} & \frac{\partial W}{\partial F_{12}} & \frac{\partial W}{\partial F_{13}} \\ 
\frac{\partial W}{\partial F_{21}} & \frac{\partial W}{\partial F_{22}} & \frac{\partial W}{\partial F_{23}} \\
\frac{\partial W}{\partial F_{31}} & \frac{\partial W}{\partial F_{32}} & \frac{\partial W}{\partial F_{33}} \\
\end{bmatrix} 
```
Inserting the deformation gradient into the Piola-Krishoff definition followed by the chainrule to attain the derivative with respect to stretch in the uniaxial tension direction yields

```math
\mathrm{P}_{22} = \frac{\partial W\left(\bar{I}_1,\bar{I}_2,J\right)}{\partial F_{22}} = 
\underbrace{\frac{\partial W}{\partial \bar{I}_1} \frac{\partial \bar{I}_1}{\partial \lambda_{22}} +
\frac{\partial W}{\partial \bar{I}_2} \frac{\partial \bar{I}_2}{\partial \lambda_{22}}}_{\mathrm{P}_{22}^{\mathrm{dev}}} +
\underbrace{\frac{\partial W}{\partial J} \frac{\partial J}{\partial \lambda_{22}}}_{\mathrm{P}_{22}^{\mathrm{vol}}}
```

With the modifed invariants given by
```math
\bar{I}_1 = J^{-\frac{2}{3}}\left(\mathrm{B}_\mathrm{11} + \mathrm{B}_\mathrm{22} + \mathrm{B}_\mathrm{33}\right)
```
```math
\bar{I}_2 = J^{-\frac{4}{3}}\frac{1}{2}\left\{\left(\mathrm{B}_\mathrm{11} + \mathrm{B}_\mathrm{22} + \mathrm{B}_\mathrm{33}\right)^2 - 
\left(
\mathrm{B}_\mathrm{11}^{2} + \mathrm{B}_\mathrm{22}^{2} + \mathrm{B}_\mathrm{33}^{2} +
+ 2\left[
\mathrm{B}_\mathrm{12} \ \mathrm{B}_\mathrm{21} + 
\mathrm{B}_\mathrm{13} \ \mathrm{B}_\mathrm{31} +
\mathrm{B}_\mathrm{23} \ \mathrm{B}_\mathrm{32}
\right]\right)\right\}
```
with the left Gauchy-Green deformation tensor given by $\mathrm{B} = \mathrm{F}\mathrm{F}^{T}$.

# The optimization problem
The objective is to minimize the difference between the nominal- and the derived first Piola Kirchhoff stress, by finding a set of
optimum material coefficients, that is

```math
O = \frac{1}{k}\sum_{j=1}^{k}\{\mathrm{Y}_{\mathrm{prediction}} - \mathrm{Y}_{\mathrm{data}}\}^2 = 
    \frac{1}{k}\sum_{j=1}^{k}\left\{
    \mathrm{P}_{22}^{\text{dev}}\left(\Gamma\right) +
    \mathrm{P}_{22}^{\text{vol}}\left(\Gamma\right) -
    \mathrm{\sigma}_{\mathrm{nominal}}
    \right\}^2
```
The material parameters $\Gamma$ are determined based on the specified strain energy density function.