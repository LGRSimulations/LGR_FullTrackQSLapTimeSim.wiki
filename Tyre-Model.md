# Tyre Model Overview
## Description
Our tyre model is based on the Pacejka 1994 "Magic Formula," a widely used semi-empirical model for simulating tyre forces. The model uses a base peak friction coefficient (base_mu) that represents the reference grip level for the tyre under standard conditions.

### Formula
Magic Formula: `F = D * sin(C * arctan(B * x - E * (B * x - arctan(B * x))))`

F: Output force (lateral Fy or longitudinal Fx)

x: Input variable slip angle in radians for lateral, slip ratio for longitudinal

B: Stiffness factor (controls the slope at the origin)

C: Shape factor (influences the "roundness" of the curve)

D: Peak factor (sets the peak value of the force curve)

E: Curvature factor (adjusts the curve near the peak)

### How we input this in code
The actual peak grip for a given normal load is determined by multiplying this base coefficient by a value from a look-up table (LUT), which provides normalized multipliers (Dx.lut for longitudinal and Dy.lut for lateral) as a function of vertical load. The formula is:

`Actual Mu = Base Mu × LUT Value`

This approach allows the tyre's peak grip to vary realistically with load, and the base mu can be further scaled to account for environmental factors such as temperature, pressure, or surface conditions. The LUTs themselves do not represent the final friction, but act as scaling functions for the base mu.

In the simulation, the peak force calculated from the LUT and base mu is used as the "D" parameter in the Pacejka formula, which sets the maximum attainable force for a given slip angle (lateral) or slip ratio (longitudinal). The other Pacejka parameters are tuned to match the shape of the force curves observed in physical tyre testing.

This structure provides a flexible and physically meaningful tyre model, where:

Slip Angle, Slip Ratio, Fy (lateral force), Fx (longitudinal force), and Fz (normal load) are all explicit variables.
The base mu can be adjusted to reflect changing conditions, acting as a global scaling factor for tyre grip.
Tyre Model Validation

### How it works
So effectively, how our tyre model works is
1. Take a base mu, descriptive of conditions (of tyre properties and ambient temp at the time)
2. Multiply by a lookup table giving us the peak force attainable for a given normal load (precalculated)
3. We plug in that peak force into the pacejka 89' D variable, which is the peak factor because it directly sets the maximum value (the "peak") that the force curve can reach
4. We tune the pacejka curves to make it descriptive of the TTC test data
5. We now have a tyre model where we know the variables Slip Angle, Slip Ratio, Fy, Fx, Fz
6. We also have room to sweep our base mu up and down to describe conditions, almost like a scaling factor

## Validation
The file `./validationScripts/compareTyreModel.py` validates the tyre model by comparing its output to real-world test data from the TTC (Tyre Test Consortium) dataset for our specific tyre.

The validation process includes:

* Loading the TTC test data for both lateral (Fy vs. slip angle) and longitudinal (Fx vs. slip ratio) forces at various normal loads.
* Plotting both the test data and the model predictions across a range of slip angles and slip ratios for each tested normal load.
* Interpolating the test data to the representative normal load of our vehicle, and comparing the model's predictions at this load.
* Performing "zero-zero" tests to ensure the model returns zero force at zero slip and/or zero normal load, confirming correct baseline behavior.
* This comprehensive comparison ensures that the tyre model accurately reproduces the measured force curves under relevant loading conditions, and that its scaling with load matches physical test results.
