Welcome to the dealii-adapter wiki! Here you can find information specific to coupling deal.II with preCICE. If you are looking for general information about deal.II or preCICE, have a look at the bottom of this page.

_The dealii-adapter including this wiki is new, please [give us your feedback!](https://www.precice.org/resources/#contact)_

## Overview

1. [Build the deal.II adapter](https://github.com/precice/dealii-adapter/wiki/Building)
2. Run a tutorial:
   * [Tutorial for FSI with deal.II and OpenFOAM](https://github.com/precice/precice/wiki/Tutorial-for-FSI-with-deal.II-and-OpenFOAM): Flow in a channel with an elastic flap, either perpendicular, or parallel to the flow and attached to a cylinder.

3. [What this program does](https://github.com/precice/dealii-adapter/wiki/Solver-Details)

4. [Build your own adapter](https://github.com/precice/dealii-adapter/wiki/Build-your-own-adapter)

5. [Configure this adapter for your own case](https://github.com/precice/dealii-adapter/wiki/Configure-your-own-case)

## General Information

#### What is deal.II ?
From their documentation: _deal.II is a C++ program library targeted at the computational solution_
_of partial differential equations using adaptive finite elements. It uses_
_state-of-the-art programming techniques to offer you a modern interface_
_to the complex data structures and algorithms required._ A more extensive answer can be found at the [deal.II webpage](https://www.dealii.org/).

#### What is preCICE ?
preCICE is a coupling library for partitioned multi-physics simulations on massively parallel systems. This includes several features like data mapping methods, parallel peer-to-peer communication, sophisticated coupling algorithms and many more. Comprehensive information are available on the [preCICE webpage](https://www.precice.org) and the [preCICE wiki](https://github.com/precice/precice/wiki).

#### Aim of this adapter

This adapter has two use cases: On the one hand, it provides a coupled structural solver, which could be used for FSI simulations steered by preCICE. Since the implemented theory is based on a purely linear approach, it is not suited for large displacements. Have a look in the [implemented solver details](https://github.com/precice/dealii-adapter/wiki/Solver-Details) for more information. On the other hand, it serves as an example of how to couple your own deal.II project with other solvers using preCICE. Have a look in the 'build your own adapter' section for more details.