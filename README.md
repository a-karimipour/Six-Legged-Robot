# Neural-network control of a six-legged robot

My BSc final project (K. N. Toosi University of Technology, 2011): A six-legged robot with 24 degrees of freedom is designed in MATLAB/SimMechanics. To extract the robot's dynamic equations, the Denavit-Hartenberg representation and the Lagrange approach are used. Also, SimMechanics is employed to validate the model.

To control the robot to follow a designed path, an end-to-end neural network that gets the desired polynomial path and returns the desired motor outputs was trained. The controller performance is validated and compared with the PID controller by introducing new paths to the network. 

Paths are generated using 5-degree polynomials.

Published as: A. Karimi Pour, M. Malekdoost, S. H. Sadati. *Control of a six-legged robot with neural network* (in Persian). 21st Annual International Conference on Mechanical Engineering (ISME), 2013.

Dynamic equations, path planning, and the SimMechanics model are provided.

## How to run
1. Run `main.m`. It computes the leg trajectories and the lookup tables for the controller (needs the Symbolic Math Toolbox).
2. Open `SimmechanicsModel.mdl` and press Run.

Made with an older MATLAB release (first-generation SimMechanics); newer releases may ask to update the model.

![My Image](https://github.com/a-karimipour/Six-Legged-Robot/blob/main/SimmechanicsModelling.png)
![My Image](https://github.com/a-karimipour/Six-Legged-Robot/blob/main/SimmechanicsModel.png)




