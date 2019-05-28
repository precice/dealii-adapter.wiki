Since deal.II is a library and you are free to implement your own stuff, this section provides details about the implemented solver analogous to the commented tutorial programs in deal.II. In case you want to modify this solver or use it for your own project, the mathematical aspects should help you start. In case you want to know more about capability of the implemented model, have a look in the section below. 

## Mathematical Aspects
This program was built on the [step-8 tutorial program](https://www.dealii.org/9.0.0/doxygen/deal.II/step_8.html) of the deal.II library, which deals with linear elastostatics. A lot of aspects are already explained there. However, this program deals with linear elastodynamics. 

![Field equation](https://user-images.githubusercontent.com/33414590/58467455-fbdb0800-813b-11e9-8dfa-26d6a4c7fc95.png)

![BC](https://user-images.githubusercontent.com/33414590/58467535-2e850080-813c-11e9-8f1a-2f58a6f8f6cb.png)

![IC](https://user-images.githubusercontent.com/33414590/58467860-b834ce00-813c-11e9-9fe2-aea5d0497a25.png)


### Discretization
![StateSpace](https://user-images.githubusercontent.com/33414590/58467978-f205d480-813c-11e9-8dc3-4bad72247502.png)
![Theta](https://user-images.githubusercontent.com/33414590/58468052-195ca180-813d-11e9-808b-39c66ddc994c.png)
![Solver](https://user-images.githubusercontent.com/33414590/58468128-45782280-813d-11e9-9c46-6d56e91b6be6.png)


## Capability 