# Two-Wheels-Inverted-Pendulum
## From the Cart-Pole to a Self-Balancing Two-Wheeled Robot

The inverted pendulum on a cart is a foundational benchmark for underactuated mechanical systems. A single horizontal force moves the cart, yet the controller must regulate both the cart position and the pendulum angle around an unstable upright equilibrium.

A self-balancing two-wheeled robot is a natural extension of this benchmark to a practical problem in mobile robotics. As the chassis begins to tip, the motors drive the wheels under its center of mass to recover balance. The same wheel motion also changes the robot's position. In this Digital Control Systems project at Sapienza University of Rome, we study that coupling through mathematical modeling, simulation, and experiments on a physical prototype.

**Foto here**
![Self-balancing two-wheeled prototype on the laboratory bench](hold.png)

## Modeling and control

We derived the nonlinear cart-pole equations using the Euler–Lagrange method and linearized them around the upright equilibrium. The digital controller combines a PD loop for the pendulum angle with a PID loop for cart position. The position integral compensates for steady offsets under constant disturbances. We obtained the five gains from a linear quadratic integral (LQI) design in MATLAB and compared the closed-loop responses of the linearized and nonlinear models in Simulink.

For the robot, we modeled straight-line motion with equal motor torques and rolling without slip. This leaves two degrees of freedom, axle position and chassis pitch. The model accounts for the rotational inertia of both wheels and the reaction torque that the motors exert on the chassis.

## Hardware implementation

The prototype uses a GWS PG-03 gyroscope for angular-rate feedback. A PIC18F4520 microcontroller commands two DC motors through an L298N dual H-bridge. The diagram shows the sensor, controller, motor driver, and power connections.

![Circuit diagram of the gyroscope, PIC18F4520, L298N driver, and two DC motors](circuit_schema.png)

## Experimental results

The prototype maintained its upright equilibrium in undisturbed tests. After an external push, it lost balance and the motor command reached saturation. These tests exposed a limitation in disturbance recovery that was not apparent from upright operation alone.

![Two-wheeled prototype on the floor during the disturbance-rejection test](two-wheeled%20robot.png)

Proposed improvements include calibrating the gyroscope bias at startup, combining gyroscope and accelerometer measurements with a Kalman filter to limit pitch-estimation drift, and adding integral anti-windup for operation at the motor limits. Further work includes tuning the gains on the prototype and investigating nonlinear control to enlarge the region of attraction around the upright equilibrium.
