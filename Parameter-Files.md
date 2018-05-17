If the executable is used, a parameter file is used to provide the input to the simulator. A parameter file is already included with the executable as an example. Below is an explanation of the parameters in the file.

## Container Parameters

| Parameter                  | Explanation                                      | Value type       | Example         |
| ---------------------------|:-------------------------------------------------|:-----------------|:----------------|
| Container Type             | Geometry description                             | Box/Cylinder     | Box             |
| Container Scale            | Size in x, y, and z                              | 3D vector        | [5 5 5]         |
| Container Dynamic Friction | Dynamic friction (0: no friction)                | Scaler           | 0.6             |
| Container Static Friction  | Static friction (0: no friction)                 | Scaler           | 0.6             |
| Container Bounciness       | Coefficient of restitution (0: in elastic)       | Scaler (fraction)| 0.3             |
| Modify Scale Automatically | Resize the container based on the grain volume   | Boolean          | True            |
| Estimated Porosity         | Estimated porosity used in automatic rescaling   | Scaler (fraction)| 0.45            |
| Buffer Length              | Edge to exclude in the deposition                | Scaler (fraction)| 0.1             |

## Simulation Parameters

| Parameter                       | Explanation                                         | Value type       | Example    |
| --------------------------------|:----------------------------------------------------|:-----------------|:-----------|
| Fixed Delta Time                | Delta time for PDE solver                           | Scaler           | 0.01       |
| Solver Iteratoin Count          | Maximum number of iteration for solver              | Scaler (integer) | 20         |
| Velocity Solver Iteration Count | Maximum number of iteration for velocity solver     | Scaler           | 0.6        |
| Sleep Threshold                 | Minimum energy for a grain to be included in solver | Scaler           | 0.6        |
| Bounce Threshold                | Minimum velocity for grains to bounce of each other | Scaler           | 20         |
| Time Scale                      | Increase simulation speed (does not effect solver)  | Scaler           | 3          |
| Target Frame Rate               | Target frame rate                                   | Scaler (integer) | 30         |
| Contact Offset                  | Grains distance collision is activiated             | Scaler           | 0.01       |

## Shaking Parameters

| Parameter                       | Explanation                                         | Value type       | Example    |
| --------------------------------|:----------------------------------------------------|:-----------------|:-----------|
| Shake Transversly               | Activate/deactivate transverse shaking              | Boolean          | False      |
| Shake Rotationally              | Activate/deactivate rotational shaking              | Boolean          | False      |
| Stabilize Camera                | Stabalize camera while shaking                      | Boolean          | True       |
| Shaking Fraction                | Fraction with respect to radius (higher: more shake)| Scaler (fraction)| 0.001      |
| Shaking Roation Fraction        | Fraction with respect to Angle (higher: more shake) | Scaler (fraction)| 0.001      |

## Folders Parameters

| Parameter                       | Explanation                                         | Value type       | Example    |
| --------------------------------|:----------------------------------------------------|:-----------------|:-----------|
| Project Folder Path             | Folder path for PDFs and Output folder will be      | String           | ./         |
| PDF Folder Name                 | PDF Folder name  (inside the project folder)        | String           | PDFs       |
| Save Folder Name                | Folder name (inside the project folder)             | String           | Sim1       |
| Create New Folder Automatically | Whether to create the save folder automatically     | Boolean          | True       |
| Override Output Folder          | Whether to override the save folder if full         | Boolean          | True       |

## Particle Groups
| Parameter                       | Explanation                                         | Value type       | Example    |
| --------------------------------|:----------------------------------------------------|:-----------------|:-----------|
| Use Volume Proportion           | Whether the PDFs define # of particles or volume    | Boolean          | False      |
| Grain Count Goal                | Total number of grains in the simulation            | Integer          | 1000       |
| Number of Beds                  | Number of beds simulated                            | Integer          | 1          |

## Bed x
| Parameter                        | Explanation                                         | Value type       | Example    |
| ---------------------------------|:----------------------------------------------------|:-----------------|:-----------|
| Bed x Name                       | Name                                                | String           | Bed 1      |
| Bed x Proportion                 | Proportion of all beds                              | Scaler (fraction)| 0.5        |
| Bed x Wait After Deposition      | Wait after depostion to let grains settle           | Scaler           | 10         |
| Bed x Cement After Deposition    | Stop grains from movement after depostion           | Boolean          | False      |
| Bed x Disappear After Deposition | Grains disappear after depostion (still saved)      | Boolean          | False      |


