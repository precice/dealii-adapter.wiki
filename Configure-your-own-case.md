If you like to setup your own FSI simulation using the provided dealii-adapter, this section should help you to configure the source code file `coupled_elasto_dynamics.cc` and the parameter file `parameters.prm`. Before you start, have a look in the [capability section of our wiki](https://github.com/precice/dealii-adapter/wiki/Solver-Details#capability) to make sure the implemented physics are suitable for your FSI simulation.

In order to change your geometry and set appropriate boundary conditions, you need to modify the `coupled_elasto_dynamics.cc` file. The file `parameters.prm` is used to set certain properties e.g. material properties, numerical properties or precice related properties.

## Source code file
### Grid generation
Similar to the deal.II tutorial cases, the grid is generated in a function called `make_grid()`, which is called in the beginning of the `run()` function. There are a bunch of options to construct the mesh inside this function, which are extensively described in the deal.II documentation: If your geometry is rather simple e.g. a shell or a sphere, have a look at the [GridGenerator class](https://www.dealii.org/9.0.0/doxygen/deal.II/namespaceGridGenerator.html) in the documentation. If you have complex geometries, you might want to create your mesh with external software and load the geometry file in the source code file. In this case, have a look at the [GridIn class](https://www.dealii.org/9.0.0/doxygen/deal.II/classGridIn.html). The documentation also provides a list of supported mesh file formats. 

In our case, we configured the source code file for two [tutorial cases](https://github.com/precice/precice/wiki/Tutorial-for-FSI-with-deal.II-and-OpenFOAM). Hence, there is additionally an `if` condition in the `make_grid()` function, which asks for the chosen tutorial case. Since both cases have a rectangular grid, we generate our mesh by using the `subdivided_hyper_rectangle()` function. Moreover, the [deal.II tutorial programs](https://www.dealii.org/9.0.0/doxygen/deal.II/Tutorial.html) provide various examples for the grid generation.

### Boundary conditions
Boundary conditions are applied to specific mesh regions via boundary IDs. We need to distinguish three mesh regions: 

1. Dirichlet boundaries, where a constant zero displacement is prescribed 

2. Neumann boundaries, where traction acts on the surface. This is solely the coupling interface in our case

3. Boundaries without a specified condition (strictly speaking zero traction)   

 
## Parameter file