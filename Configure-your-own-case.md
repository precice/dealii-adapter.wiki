If you like to setup your own FSI simulation using the provided dealii-adapter, this section should help you to configure the source code file `coupled_elasto_dynamics.cc` and the parameter file `parameters.prm`. Before you start, have a look in the [capability section of our wiki](https://github.com/precice/dealii-adapter/wiki/Solver-Details#capability) to make sure the implemented physics are suitable for your FSI simulation.

In order to change your geometry and set appropriate boundary conditions, you need to modify the `coupled_elasto_dynamics.cc` file. The file `parameters.prm` is used to set certain properties e.g. material properties, numerical properties or precice related properties.

## Source code file
### Grid generation
Similar to the deal.II tutorial cases, the grid is generated in a function called `make_grid()`, which is called in the beginning of the `run()` function. There a various options to construct the mesh inside this function, which are extensively described in the deal.II documentation: If your geometry is rather simple e.g. a shell or a sphere have a look at the [GridGenerator class](https://www.dealii.org/9.0.0/doxygen/deal.II/namespaceGridGenerator.html) in the documentation. Apart from this, deal.II supports reading various geometry file formats. Therefore, you need to apply the [GridIn class](https://www.dealii.org/9.0.0/doxygen/deal.II/classGridIn.html). The tutorial programs may additionally provide examples for the usage.

### Boundary conditions
 
## Parameter file