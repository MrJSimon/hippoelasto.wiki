Abaqus explicit for each iteration provides the right stretch tensor **U**. The fully written components required for implementation are therefore

```math
\mathrm{B}_{\mathrm{ij}}^{\star} = \sum_{\mathrm{k}=1}^{3} \mathrm{U}_\mathrm{ik} \mathrm{U}_\mathrm{jk}  = 
\mathrm{U}_{\mathrm{i1}} \mathrm{U}_{\mathrm{j1}} + 
\mathrm{U}_{\mathrm{i2}} \mathrm{U}_{\mathrm{j2}} +
\mathrm{U}_{\mathrm{i3}} \mathrm{U}_{\mathrm{j3}}
```
```math
\mathrm{B}^{\star}_{11} = \mathrm{U}_{11}  \mathrm{U}_{11} + \mathrm{U}_{12} \mathrm{U}_{12} + \mathrm{U}_{13} \mathrm{U}_{13} 
```
```math
\mathrm{B}^{\star}_{22} = \mathrm{U}_{21}  \mathrm{U}_{21} + \mathrm{U}_{22} \mathrm{U}_{22} + \mathrm{U}_{23} \mathrm{U}_{23} 
```
```math
\mathrm{B}^{\star}_{33} = \mathrm{U}_{31}  \mathrm{U}_{31} + \mathrm{U}_{32} \mathrm{U}_{32} + \mathrm{U}_{33} \mathrm{U}_{33} 
```
```math
\mathrm{B}^{\star}_{12} = \mathrm{U}_{11}  \mathrm{U}_{21} + \mathrm{U}_{12} \mathrm{U}_{22} + \mathrm{U}_{13} \mathrm{U}_{23} 
```
```math
\mathrm{B}^{\star}_{13} = \mathrm{U}_{11}  \mathrm{U}_{31} + \mathrm{U}_{12} \mathrm{U}_{32} + \mathrm{U}_{13} \mathrm{U}_{33} 
```
```math
\mathrm{B}^{\star}_{23} = \mathrm{U}_{21}  \mathrm{U}_{31} + \mathrm{U}_{22} \mathrm{U}_{32} + \mathrm{U}_{23} \mathrm{U}_{33} 
```

```math
J = \mathrm{det}\mathrm{U}  = 
\sum_{\mathrm{i=1}}^3 \sum_{\mathrm{j=1}}^3 \sum_{\mathrm{k=1}}^3 \gamma_\mathrm{ijk}\mathrm{U}_\mathrm{1i}\mathrm{U}_\mathrm{2j}\mathrm{U}_\mathrm{3k}
```

```math
J = 
\mathrm{U}_{11} \left(\mathrm{U}_{22} \mathrm{U}_{33} - \mathrm{U}_{23} \mathrm{U}_{23}\right) + 
\mathrm{U}_{12} \left(\mathrm{U}_{23} \mathrm{U}_{31} - \mathrm{U}_{33} \mathrm{U}_{12}\right) + 
\mathrm{U}_{31} \left(\mathrm{U}_{12} \mathrm{U}_{12} - \mathrm{U}_{22} \mathrm{U}_{31}\right)
```

```math
\bar{\mathrm{B}}_\mathrm{ij}^{\star} = J^{-2/3} \mathrm{B}_\mathrm{ij}^{\star}
```
```math
\bar{\mathrm{B}}_\mathrm{11}^{\star} = J^{-2/3} \mathrm{B}_\mathrm{11}^{\star}
```
```math
\bar{\mathrm{B}}_\mathrm{22}^{\star} = J^{-2/3} \mathrm{B}_\mathrm{22}^{\star}
```
```math
\bar{\mathrm{B}}_\mathrm{33}^{\star} = J^{-2/3} \mathrm{B}_\mathrm{33}^{\star}
```
```math
\bar{\mathrm{B}}_\mathrm{12}^{\star} = J^{-2/3} \mathrm{B}_\mathrm{12}^{\star}
```
```math
\bar{\mathrm{B}}_\mathrm{13}^{\star} = J^{-2/3} \mathrm{B}_\mathrm{13}^{\star}
```
```math
\bar{\mathrm{B}}_\mathrm{23}^{\star} = J^{-2/3} \mathrm{B}_\mathrm{23}^{\star}
```

```math
\bar{I}_1 = \bar{\mathrm{B}}_\mathrm{11}^{\star} + \bar{\mathrm{B}}_\mathrm{22}^{\star} + \bar{\mathrm{B}}_\mathrm{33}^{\star}
```
```math
\bar{I}_2 = \frac{1}{2}\left\{
\left(\bar{\mathrm{B}}_\mathrm{11}^{\star} + \bar{\mathrm{B}}_\mathrm{22}^{\star} + \bar{\mathrm{B}}_\mathrm{33}^{\star}\right)^2 - 
\left(
\bar{\mathrm{B}}_\mathrm{11}^{\star2} + \bar{\mathrm{B}}_\mathrm{22}^{\star2} + \bar{\mathrm{B}}_\mathrm{33}^{\star2} +
2\left[\bar{\mathrm{B}}_\mathrm{12}^{\star} \ \bar{\mathrm{B}}_\mathrm{21}^{\star} +
\bar{\mathrm{B}}_\mathrm{13}^{\star} \ \bar{\mathrm{B}}_\mathrm{31}^{\star} +
\bar{\mathrm{B}}_\mathrm{23}^{\star} \ \bar{\mathrm{B}}_\mathrm{32}^{\star}\right]
\right)\right\}
```

```math
\sigma_\mathrm{ij}^\mathrm{co} = \frac{2}{J}\left[\frac{\partial W}{\partial\bar{I}_1} + \frac{\partial W}{\partial\bar{I}_2} \bar{I}_1 \right] \bar{\mathrm{B}}_\mathrm{ij}^{\star} - 
\frac{2}{J} \frac{\partial W}{\partial\bar{I}_2} \sum_{\mathrm{k}=1}^3 \bar{\mathrm{B}}_\mathrm{ik}^{\star} \bar{\mathrm{B}}_\mathrm{kj}^{\star} +
\left[ \frac{\partial W}{\partial J}  - 
\frac{2 \bar{I}_1}{3J}\frac{\partial W}{\partial \bar{I}_1} - 
\frac{4 \bar{I}_2}{3J}\frac{\partial W}{\partial \bar{I}_2}\right] \delta_\mathrm{ij}
```

```math
\sigma_\mathrm{11}^\mathrm{co} = \frac{2}{J}\left[\frac{\partial W}{\partial\bar{I}_1} + \frac{\partial W}{\partial\bar{I}_2} \bar{I}_1 \right] \bar{\mathrm{B}}_\mathrm{11}^{\star} - 
\frac{2}{J} \frac{\partial W}{\partial\bar{I}_2}
\left(
\bar{\mathrm{B}}_\mathrm{11}^{\star} \ \bar{\mathrm{B}}_\mathrm{11}^{\star} +
\bar{\mathrm{B}}_\mathrm{12}^{\star} \ \bar{\mathrm{B}}_\mathrm{21}^{\star} +
\bar{\mathrm{B}}_\mathrm{13}^{\star} \ \bar{\mathrm{B}}_\mathrm{31}^{\star}
\right) +
\left[ \frac{\partial W}{\partial J}  - 
\frac{2 \bar{I}_1}{3J}\frac{\partial W}{\partial \bar{I}_1} - 
\frac{4 \bar{I}_2}{3J}\frac{\partial W}{\partial \bar{I}_2}\right]
```
```math
\sigma_\mathrm{22}^\mathrm{co} = \frac{2}{J}\left[\frac{\partial W}{\partial\bar{I}_1} + \frac{\partial W}{\partial\bar{I}_2} \bar{I}_1 \right] \bar{\mathrm{B}}_\mathrm{22}^{\star} - 
\frac{2}{J} \frac{\partial W}{\partial\bar{I}_2}
\left(
\bar{\mathrm{B}}_\mathrm{21}^{\star} \ \bar{\mathrm{B}}_\mathrm{12}^{\star} +
\bar{\mathrm{B}}_\mathrm{22}^{\star} \ \bar{\mathrm{B}}_\mathrm{22}^{\star} +
\bar{\mathrm{B}}_\mathrm{23}^{\star} \ \bar{\mathrm{B}}_\mathrm{32}^{\star}
\right) +
\left[ \frac{\partial W}{\partial J}  - 
\frac{2 \bar{I}_1}{3J}\frac{\partial W}{\partial \bar{I}_1} - 
\frac{4 \bar{I}_2}{3J}\frac{\partial W}{\partial \bar{I}_2}\right]
```
```math
\sigma_\mathrm{33}^\mathrm{co} = \frac{2}{J}\left[\frac{\partial W}{\partial\bar{I}_1} + \frac{\partial W}{\partial\bar{I}_2} \bar{I}_1 \right] \bar{\mathrm{B}}_\mathrm{33}^{\star} - 
\frac{2}{J} \frac{\partial W}{\partial\bar{I}_2}
\left(
\bar{\mathrm{B}}_\mathrm{31}^{\star} \ \bar{\mathrm{B}}_\mathrm{13}^{\star} +
\bar{\mathrm{B}}_\mathrm{32}^{\star} \ \bar{\mathrm{B}}_\mathrm{23}^{\star} +
\bar{\mathrm{B}}_\mathrm{33}^{\star} \ \bar{\mathrm{B}}_\mathrm{33}^{\star}
\right) +
\left[ \frac{\partial W}{\partial J}  - 
\frac{2 \bar{I}_1}{3J}\frac{\partial W}{\partial \bar{I}_1} - 
\frac{4 \bar{I}_2}{3J}\frac{\partial W}{\partial \bar{I}_2}\right]
```
```math
\sigma_\mathrm{12}^\mathrm{co} = \frac{2}{J}\left[\frac{\partial W}{\partial\bar{I}_1} + \frac{\partial W}{\partial\bar{I}_2} \bar{I}_1 \right] \bar{\mathrm{B}}_\mathrm{12}^{\star} - 
\frac{2}{J} \frac{\partial W}{\partial\bar{I}_2}
\left(
\bar{\mathrm{B}}_\mathrm{11}^{\star} \ \bar{\mathrm{B}}_\mathrm{12}^{\star} +
\bar{\mathrm{B}}_\mathrm{12}^{\star} \ \bar{\mathrm{B}}_\mathrm{22}^{\star} +
\bar{\mathrm{B}}_\mathrm{13}^{\star} \ \bar{\mathrm{B}}_\mathrm{32}^{\star}
\right)
```
```math
\sigma_\mathrm{13}^\mathrm{co} = \frac{2}{J}\left[\frac{\partial W}{\partial\bar{I}_1} + \frac{\partial W}{\partial\bar{I}_2} \bar{I}_1 \right] \bar{\mathrm{B}}_\mathrm{13}^{\star} - 
\frac{2}{J} \frac{\partial W}{\partial\bar{I}_2}
\left(
\bar{\mathrm{B}}_\mathrm{11}^{\star} \ \bar{\mathrm{B}}_\mathrm{13}^{\star} +
\bar{\mathrm{B}}_\mathrm{12}^{\star} \ \bar{\mathrm{B}}_\mathrm{23}^{\star} +
\bar{\mathrm{B}}_\mathrm{13}^{\star} \ \bar{\mathrm{B}}_\mathrm{33}^{\star}
\right)
```
```math
\sigma_\mathrm{23}^\mathrm{co} = \frac{2}{J}\left[\frac{\partial W}{\partial\bar{I}_1} + \frac{\partial W}{\partial\bar{I}_2} \bar{I}_1 \right] \bar{\mathrm{B}}_\mathrm{23}^{\star} - 
\frac{2}{J} \frac{\partial W}{\partial\bar{I}_2}
\left(
\bar{\mathrm{B}}_\mathrm{21}^{\star} \ \bar{\mathrm{B}}_\mathrm{13}^{\star} +
\bar{\mathrm{B}}_\mathrm{22}^{\star} \ \bar{\mathrm{B}}_\mathrm{23}^{\star} +
\bar{\mathrm{B}}_\mathrm{23}^{\star} \ \bar{\mathrm{B}}_\mathrm{33}^{\star}
\right)
```



