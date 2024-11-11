This calculation models the effective reaction force applied on a tire's axle when engine torque is applied, considering the effects of lateral and longitudinal forces. It accounts for wheelspin due to traction limits being exceeded in either direction, simulating wheelspin and drift. Below are the key components involved:

### 1. **Maximum Traction Force**
The maximum traction force represents the limit beyond which the tire starts to slip. It is calculated based on the tire's effective grip and the vertical load applied on the wheel.

$$
F_{\text{max traction}} = \text{effective grip} \times \left( \text{vertical load magnitude} \right)^{0.6}
$$

where the ${\text{vertical load magnitude}}$ is the magnitude of the vertical force on the wheel.

### 2. **Engine Force with Tire Deformation**
The engine torque is converted into force, and this force is reduced by a factor related to the tire's deformation. The tire deformation is influenced by its stiffness and radius.

$$
\text{deformation absorption} = 1 - \frac{\text{tire deformation factor} \times r_{\text{tire}}}{k_{\text{tire}}}
$$

$$
F_{\text{engine}} = -\frac{T_{\text{engine}}}{r_{\text{tire}}} \times \text{deformation absorption}
$$

where $\( T_{\text{engine}} \)$ is the applied engine torque, and $\( r_{\text{tire}} \)$ is the tire radius.

### 3. **Lateral Inertial Force**
The lateral inertial force is calculated by projecting the inertial force onto the tire's right direction (and reducing for `tire deformation`). This is represented by the dot product:

$$
F_{\text{lateral inertial}} = \left( \vec{F_{\text{inertial}}} \cdot \vec{d_{\text{tire right}}} \right) \times \vec{d_{\text{tire right}}} \times \text{deformation absorption}
$$

where $\( \vec{F_{\text{inertial}}} \)$ is the inertial force vector and $\( \vec{d_{\text{tire right}}} \)$ is the tire's right direction vector.

This lateral force is normalized by the **lateral friction multiplier** because the tire's effective grip is typically stronger in the lateral direction than the longitudinal direction. To account for this, the lateral force is scaled down by the friction multiplier:

$$
F_{\text{normalized lateral inertial}} = \frac{F_{\text{lateral inertial}}}{\text{lateral friction multiplier}}
$$

This adjusted lateral force is then combined with the engine force to calculate the total force acting on the tire:

$$
F_{\text{total}} = F_{\text{engine}} + F_{\text{normalized lateral inertial}}
$$

### 4. **Total Force and Traction Check**
The total force on the tire is the sum of the engine force and the lateral inertial force. The magnitude of this total force is compared against the maximum allowed traction force.

$$
F_{\text{total}} = F_{\text{engine}} + F_{\text{normalized lateral inertial}}
$$

If the magnitude of $\( F_{\text{total}} \)$ is less than or equal to the maximum traction force, the tire does not slip. The reaction force is aligned with the tire's forward direction, absorbing deformation.

$$
F_{\text{reaction}} = \text{tire forward direction} \times |F_{\text{engine}}| \times \text{deformation absorption}
$$

### 5. **Wheelspin and Reaction Force Under Slip**
If the total force exceeds the maximum traction force, wheelspin occurs. The reaction torque is adjusted to account for wheelspin, and a reduced reaction force is computed.

$$
T_{\text{reaction}} = T_{\text{engine}} \times \left( 1 - 0.01 \times (F_{\text{total}} - F_{\text{max traction}})^2 \right)
$$

The reaction force under wheelspin is:

$$
F_{\text{reaction}} = \text{tire forward direction} \times \frac{T_{\text{reaction}}}{r_{\text{tire}}} \times \text{deformation absorption}
$$


---

### Other Aspects of Tire Modeling

- [[Tire Friction Calculation]]