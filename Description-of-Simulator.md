Tbh me writing this is just making sure what I have in my head makes sense.

# Description
The simulator is a quasi-static steady state simulator. What this means is that we split the track up into points, and between each point calculate the curvature. From the curvature we do fancy things, but assert the "Steady-state" bit, in which all forces are always resolved, namely in yaw and lateral balance. This makes the simulator easier to solve.

In more detail:
## Getting max possible speed given a curvature - find lateral limits with pass #1
- We have access to a centreline, so that will be placed among our tracks dataset. 
- From the centreline, split them up into points, and calculate the curvature between points
- Given a curvature, we can calculate our lateral limits of the car, to get our maximum vCar. 
- The way we calculate the lateral limits is for curvature `K=1/R`, the centripetal requirement `m v^2/R` must not exceed tire lateral grip.
- Practically, we call a function findVehicleStateAtPoint(curvature, vehicle)

## Forward-acceleration pass - find where the accel limits are with pass #2
- Using data like engine torque-rpm curve, gear ratios, wheel radius that gives you a gLong limit
- Propagate speed forward till those gLong limits are found, and now we have a forward vCar limit
- if we take the min of the 2 current passes, at low speed we are limited by powertrain & grip, at high speeds we are limited by corner radii

## Backward-braking pass - find braking limits with pass #3
- Based on some sort of decel values, start from the end of the track and go back, enforcing entry speed must not exceed what the car can decelerate in that segment

## Combined lat-long force restriction pass - find the limits of the grip with pass #4
- A tyre cannot achieve the limits of full braking and full cornering simultaneously, at it stands the sim can still do this
- We verify the current min vCar of all the above 3 passes should not violate this G-G limit 

With these 4 passes, we effectively have a point mass model, you could think of it as 1 tyre being stuck on the ground. From this point, iterations to include aero maps, a bicycle model, and more can be included to quantify things like normal load on a specific axle.

Common Terms:
gLong - Longitudinal Acceleration
gLat - Lateral Acceleration
vCar - Velocity of car
G-G - lat and long G (comes from G-G Diagram)