# Description
The simulator is a quasi-static steady state simulator. What this means is that we split the track up into points, and between each point calculate the curvature. From the curvature we do fancy things, but assert the "Steady-state" bit, in which all forces are always resolved, namely in yaw and lateral balance. This makes the simulator easier to solve.

In more detail:
## Getting max possible speed given a curvature - find lateral limits with pass #1
- We have access to a centreline, so that will be placed among our tracks dataset. 
- From the centreline, split them up into points, and calculate the curvature between points
- Given a curvature, we can calculate our lateral limits of the car, to get our maximum vCar. 
- The way we calculate the lateral limits is for curvature `K=1/R`, the centripetal requirement `m v^2/R` must not exceed tire lateral grip.

The main vehicle solver then tries to solve for the highest vCar possible for the following constraints

**Yaw moment equilibrium:**
|m_z| <= 50 Nm
(vehicle must be dynamically stable in yaw)

**Speed cannot exceed theoretical maximum for given lateral acceleration and curvature:**
[v_car <= v_car_max](vscode-file://vscode-app/c:/Users/brans/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html),
where [v_car_max = sqrt(a_lat / curvature)](vscode-file://vscode-app/c:/Users/brans/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)

**Lateral acceleration limit:**
|g_lat| <= 4 * 9.81 m/s²
(no more than 4Gs)


## Forward-acceleration pass - find where the accel limits are with pass #2
- Using data like engine torque-rpm curve, gear ratios, wheel radius that gives you a gLong limit
- Propagate speed forward till those gLong limits are found, and now we have a forward vCar limit
- if we take the min of the 2 current passes, at low speed we are limited by powertrain & grip, at high speeds we are limited by corner radii

## Backward-braking pass - find braking limits with pass #3
- Based on decel values that originate from the peak longitudinal force that can be generated from the tyres, start from the end of the track and go back, enforcing entry speed must not exceed what the car can decelerate in that segment

With these 3 passes, we effectively have a point mass model, you could think of it as 1 tyre being stuck on the ground. From this point, iterations to include aero maps, transient lateral load transfer effects, a more realistic "driver", and more can be included to quantify things like normal load on a specific axle.

Common Terms:
gLong - Longitudinal Acceleration
gLat - Lateral Acceleration
vCar - Velocity of car
G-G - lat and long G (comes from G-G Diagram, which is a friction circle from the book Race Car Vehicle Dynamics)