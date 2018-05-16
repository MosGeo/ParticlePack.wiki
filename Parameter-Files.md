If the executable is used, a parameter file is used to provide the input to the simulator. A parameter file is already included with the executable as an example. Below is an explanation of the parameters in the file.

## Container Parameters

| Shortcut                   | Functionality                      | Value type     | Example         |
| ---------------------------|:-----------------------------------|:---------------|:----------------|
| Container type             | Geometry description               | Box/Cylinder   | Box             |
| Container Scale            | Size in x, y, and z                | 3D vector      | [5 5 5]         |
| Container Dynamic Friction | Dynamic friction (0: no friction)                | scaler         | 0.6             |
| Container Static Friction  | Static friction (0: no friction)                 | scaler         | 0.6             |
| Container Bounciness       | Coefficient of restitution (0: inelastic         | scaler         | 0.3             |
