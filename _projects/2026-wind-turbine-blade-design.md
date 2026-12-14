---
layout: project
title: Wind Turbine Blade Design – MAE 4272
description: Designed, 3D-printed, and wind-tunnel tested a three-blade rotor optimized for a target wind distribution using Schmitz rotor theory and blade element momentum modeling.
technologies: [Fusion 360, Python, Blade Element Momentum Theory, XFOIL, 3D Printing, Wind Tunnel Testing, Aerodynamics]
image: /assets/images/blade-design-cad.png
imagealt: Fusion 360 CAD model of the twisted, tapered wind turbine blade
permalink: /projects/2026-wind-turbine-blade-design/
---

### Project Overview
In MAE 4272 (Fluids and Heat Transfer Lab), my four-person team was asked to design a wind turbine blade that would extract as much power as possible from a small three-blade rotor tested in Cornell's wind tunnel. The rotor had to perform well across a realistic range of wind speeds, modeled as a Weibull distribution (k = 5, c = 5 m/s), while staying inside strict hardware limits: a 6-inch blade length, 2 inches of axial clearance, a 0.035 N·m brake torque limit, and a 3,500 rpm safety limit. Using these limits and the wind distribution, we chose a design point of 5 m/s wind at 1,276 rpm (tip speed ratio λ = 4.75).

### Design Process
We picked a cambered **NACA 4412** airfoil because it generates more lift than a symmetric airfoil at the same angle of attack, and we targeted a 10° angle of attack based on how the airfoil's lift-to-drag peak shifts at low Reynolds numbers. A Python script used **Schmitz optimum-rotor theory** to size the blade, giving a twist from 27° at the root to −2.1° at the tip and a chord tapering from 35 mm to 12.5 mm. The same script then ran a **blade element momentum (BEM)** model with XFOIL airfoil data to predict performance: a peak of 1.11 W and a power coefficient (C<sub>P</sub>) of 0.146. A worst-case structural check (10 m/s wind, cantilever beam model) predicted a root stress of about 2 MPa, a safety factor of about 28 for the printed Accura 25 resin. The final blade was modeled in Fusion 360 and 3D-printed in three copies.

### Testing Summary
We tested the rotor at 4, 4.5, and 5 m/s. At each speed, we started the rotor spinning freely and raised the magnetic brake torque in small steps until the rotor stalled, recording torque, rotation rate, and wind speed after the readings settled at each step. From this data we calculated power, tip speed ratio, and power coefficient. The rotor met every safety and geometry constraint and produced a peak of **0.42 W at 5 m/s** (about 1,800 rpm), with C<sub>P</sub> peaking at 0.07 near λ ≈ 7. That peak was lower than our model predicted and sat at a higher tip speed ratio than our design point. From this we concluded that our 10° design angle of attack was too high for the low-Reynolds-number flow over the blade (the measured optimum corresponds to about 7°) and that XFOIL's predictions were optimistic in this regime. For a second iteration, we would use experimental low-Reynolds-number airfoil data, adjust the blade pitch toward 7°, and add tip and hub loss corrections.

![Predicted vs measured power coefficient]({{ "/assets/images/blade-design-cp-comparison.png" | relative_url }}){: style="width: 110%"}
*Left: power coefficient predicted by our BEM model. Right: power coefficient measured in the wind tunnel. The measured peak shifted to a higher tip speed ratio, which points to the design angle of attack being too high.*

![Measured power vs rotation rate]({{ "/assets/images/blade-design-measured-power.png" | relative_url }}){: style="width: 90%"}
*Measured power vs rotation rate at 4, 4.5, and 5 m/s. The broad, flat peaks show the rotor's output changes little with small changes in RPM.*

### My Contribution
I created the blade's 3D CAD model in **Fusion 360**, turning the twist and chord distribution from our design script into a printable geometry that fit the hub attachment and stayed within the length and clearance limits. I also helped run the **wind tunnel tests**, stepping the brake load at each wind speed and recording the torque, RPM, and wind speed data that we used to evaluate the rotor's performance.
