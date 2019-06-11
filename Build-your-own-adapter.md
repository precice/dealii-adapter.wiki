The dealii-adapter provides a minimal example of a deal.II code, which has been coupled using preCICE. Since most of the users will probably have their own code for a preCICE coupling, this section should give an explanation and overview for the preCICE related code changes. A more general adapter example with a step-by-step tutorial for own adapter buildings is also available in the [preCICE wiki](https://github.com/precice/precice/wiki/Adapter-Example).

[Contact us](https://www.precice.org/resources/#contact) if you have any questions. Even if you don't have any questions, please [let us know about your experience when your adapter is ready!](https://precice.typeform.com/to/IeiyKF)

### Which information is needed by preCICE?
preCICE uses a black-box coupling approach, which means the solver only need to provide a minimal set of information. In the most simple case, this includes configuration information e.g. name of the participant and the coordinates of the data you want to exchange e.g. the mesh vertices. If you want to use a nearest-projection mapping, you need to specify additionally mesh connectivity between the coordinates, which is currently not included in this adapter example.

### About fluid-structure coupling
For every multi-physical coupling, proper coupling data needs to be exchanged between all participants. In our example case, the `Fluid` participant calculates forces (per cell face), which are passed to the `Solid` participant. Using the forces for the structural calculations, the `Solid` participant calculates displacements, which are then passed back to the `Fluid` participant. As outlined above, preCICE needs coordinates of the data points you want to exchange. Since the forces live on the cell faces and the displacements live on the cell vertices, we define two coupling meshes in this example: A face based mesh for the forces: Fluid -> Solid and a vertex based mesh for the displacements: Solid -> Fluid. This is not necessarily the case and depends on your spatial discretization method and the coupling data. If both data sets live on the same mesh element, defining one mesh would be sufficient.

# Step-by-step guidance
This guideline can be used to couple your own code using preCICE.
## Step 1: Prepare your solver
As a first preparation step, you need to include the preCICE library headers, which is simply the SolverInterface.hpp

```
#include "precice/SolverInterface.hpp"
```
The preCICE API is explained in the source code.[source code](https://github.com/precice/precice/blob/develop/src/precice/SolverInterface.hpp)

## Step 2: Set up API
The API is located in `precice::SolverInterface`, and its constructor requires the participant's name, and the rank and size of the current thread. Since it is typically for deal.II, to create a class for each code and call the `run()` function so start the simulation, the `precice::SolverInterface` object is generated in the constructor of the `CoupledElastoDynamics` class. Once the basic preCICE interface is set up, we can steer the behaviour of preCICE.

## Step 3: Initialize preCICE
If you look at the structure of the `run()` function, it looks quite similar to familiar deal.II code. The first obvious difference is the `initialize_precice()` function, which initializes all preCICE related things.

## Step 4: Modify time loop
Coupled problems are usually time dependent. We set up a separate `Time` class, which handles all time related tasks. 