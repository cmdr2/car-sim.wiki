# Tire Friction Calculation

The effective friction for a tire in this model is determined by various physical and environmental factors. These factors are combined to create a friction multiplier that is applied to the vertical load to calculate the tire's total grip. Below are the key aspects considered when determining the tire friction, with simple explanations and formulas where needed.

### 1. **Tire Material and Road Surface**
The basic friction between the tire and the surface depends on both the tire material and the type of road. Different surfaces like asphalt, gravel, and ice provide varying base friction levels. This base value is adjusted by the tire's material coefficient and the road condition (from 0 for slippery to 1 for ideal).

**Formula**:
\[
\text{friction coefficient} = \mu_s \times \text{road friction} \times \text{tread effect}
\]
where \( \mu_s \) is the tire material coefficient and the tread effect adjusts based on the road type and condition.

### 2. **Tread Effect**
The amount of tire tread affects how the tire interacts with the road. Slick tires (low tread) perform better on dry, smooth surfaces but worse on wet or loose surfaces. The tread factor is dynamically adjusted depending on road types like asphalt, gravel, or ice.

### 3. **Tire Hardness**
Softer tires typically offer more grip, while harder tires are less grippy but more durable. This effect is modelled as a square root function where softer tires have a larger multiplier for grip.

**Formula**:
\[
\text{hardness effect} = \sqrt{1 - \text{tire hardness factor}}
\]

### 4. **Tire Pressure**
Tire pressure affects the contact patch size. Lower pressure generally increases grip by allowing more tire to contact the road, but there are diminishing returns. The model reduces grip as the pressure rises above the optimal level.

**Formula**:
\[
\text{pressure effect} = \left(\frac{\text{optimal pressure}}{\text{tire pressure}}\right)^{0.7}
\]

### 5. **Tire Width**
Wider tires increase the surface area in contact with the road, providing more grip. However, this effect has diminishing returns as the tire width increases beyond a certain point.

**Formula**:
\[
\text{width effect} = 1 + \frac{\text{tire width} - \text{reference width}}{2 \times \text{reference width}}
\]

### 6. **Camber Angle**
Camber, the angle of the tire relative to the road, affects how well the tire maintains contact with the surface. The model uses an exponential decay to reduce grip as the camber angle moves away from an optimal value.

**Formula**:
\[
\text{camber effect} = e^{-\frac{|\text{camber} - \text{optimal camber}|}{5}}
\]

### 7. **Tire Temperature**
Tire temperature plays a significant role in grip. Below or above the optimal temperature range, grip decreases. The model interpolates tire hardness and temperature data to adjust the friction accordingly.

### 8. **Tire Wear**
As the tire wears out, its ability to provide grip diminishes. The model uses a lookup curve to map the tire wear level to a corresponding reduction in friction.

---

### Placeholder: Other Aspects of Tire Modeling

- [Torque and Slip Conditions](#)
- [Load Sensitivity](#)
- [Suspension and Load Transfer](#)
