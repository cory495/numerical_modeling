# Numerical Modeling

In this project, two multi-variable physical systems are modeled.

## Overview of the Systems

### Coupled Dampened Springs with Thermal Expansion

This is a system overviewing dampened springs and thermal expansion.

Below is the mechanical part of this program. It has a temperature-dependent spring rest length $L_0(T)$ and a temperature-dependent stiffness $k(T)$:
```math
m\ddot{x} + c\dot{x} + k(T) (x - L_0(T)) = F_{ext}(t)
```
Below is the thermal part of this program. It has a lumped heat capacity $C_{th}$ with heat generation from the damper (viscous dissipation $P = c \dot{x}^2$) and convective cooling:
```math
C_{th} \dot{T} = c \dot{x}^2 - hA (T - T_{\infty})
```
Temperature relations:
```math
L_0(T) =
L_{0,\text{ref}}
[1 + \alpha (T - T_{\text{ref}})]
```
```math
k(T) = 
k_0
[1 + \beta (T - T_{\text{ref}})]
```

### Joule Heating Simulation

This is a system where electricity in a conductor heats said conductor.

The following equations are used to model the system.

Current Through a Conductor:
```math
Q = I^2 R
```

Temperature-Dependent Resistance:
```math
R(T) = R_0 \, \big( 1 + \alpha (T - T_0) \big)
```

Heat Equation:
```math
\rho c \frac{\partial T}{\partial t} = k \frac{\partial^2 T}{\partial x^2} + Q
```

Finite Difference Approximation (using Euler):
```math
\frac{\partial^2 T}{\partial x^2} \approx \frac{T_{i+1} - 2 T_i + T_{i-1}}{\Delta x^2}
```
```math
T_i^{n+1} = T_i^n + \Delta t \left( \frac{k}{\rho c} \frac{T_{i+1}^n - 2 T_i^n + T_{i-1}^n}{\Delta x^2} + \frac{Q_i^n}{\rho c} \right)
```

Temperature Gradient:
```math
\frac{dT}{dx} \approx \frac{T_{i+1} - T_{i-1}}{2 \Delta x}
```

Heat Flux:
```math
q = - k \frac{dT}{dx}
```

Maximum Temperature:
```math
T_{\text{max}}(t) = \max_i T_i(t)
```

Midpoint Temperature
```math
T_{\text{mid}}(t) = T_{i=N/2}(t)
```

