# Integration Methods

Consider an object with a specific mass moving thanks to a known force. Using Newton's second law, we have the following expression:

<a href="https://www.codecogs.com/eqnedit.php?latex=\LARGE&space;F&space;=&space;m\mathbf{a}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\LARGE&space;F&space;=&space;m\mathbf{a}" title="\LARGE F = m\mathbf{a}" /></a>

We can then isolate the acceleration to obtain:

<a href="https://www.codecogs.com/eqnedit.php?latex=\LARGE&space;\mathbf{a}&space;=&space;\frac{F}{m}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\LARGE&space;\mathbf{a}&space;=&space;\frac{F}{m}" title="\LARGE \mathbf{a} = \frac{F}{m}" /></a>

Now, acceleration can be understood as the second derivative of position. Integrating twice we obtain the following two expressions (which you will recognize as the standard equations of motion):

<a href="https://www.codecogs.com/eqnedit.php?latex=\LARGE&space;\mathbf{v}&space;=&space;F/m&space;\cdot&space;t&space;&plus;&space;v_0&space;\\&space;\\&space;\mathbf{p}&space;=&space;0.5&space;\cdot&space;F/m&space;\cdot&space;t^2&space;&plus;&space;v_0t&space;&plus;&space;p_0" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\LARGE&space;\mathbf{v}&space;=&space;F/m&space;\cdot&space;t&space;&plus;&space;v_0&space;\\&space;\\&space;\mathbf{p}&space;=&space;0.5&space;\cdot&space;F/m&space;\cdot&space;t^2&space;&plus;&space;v_0t&space;&plus;&space;p_0" title="\LARGE \mathbf{v} = F/m \cdot t + v_0 \\ \\ \mathbf{p} = 0.5 \cdot F/m \cdot t^2 + v_0t + p_0" /></a>

Unfortunately, these equations are derived using integrals and continuous math, which cannot be done in a computer that uses discrete operations. Furthermore, while in this case the equations were simple enough that we could derive the integrals by hand, in general this is not the case. As a result, we need a way of approximating the *values* of these integrals. We will cover the 3 basic integration methods, along with an analysis of the accuracy of each.

## Euler Integration
Euler integration is defined with the following formula:

<a href="https://www.codecogs.com/eqnedit.php?latex=\LARGE&space;f(t)&space;=&space;f(t)&space;&plus;&space;\Delta&space;t&space;f'(t)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\LARGE&space;f(t)&space;=&space;f(t)&space;&plus;&space;\Delta&space;t&space;f'(t)" title="\LARGE f(t) = f(t) + \Delta t f'(t)" /></a>

We can substitute the according functions for our example from classical mechanics to obtain the following expressions:

<a href="https://www.codecogs.com/eqnedit.php?latex=\LARGE&space;\mathbf{p}(t)&space;=&space;\mathbf{p}(t)&space;&plus;&space;\Delta&space;t&space;\mathbf{v}(t)&space;\\&space;\\&space;\mathbf{v}(t)&space;=&space;\mathbf{v}(t)&space;&plus;&space;\Delta&space;t&space;\mathbf{a}(t)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\LARGE&space;\mathbf{p}(t)&space;=&space;\mathbf{p}(t)&space;&plus;&space;\Delta&space;t&space;\mathbf{v}(t)&space;\\&space;\\&space;\mathbf{v}(t)&space;=&space;\mathbf{v}(t)&space;&plus;&space;\Delta&space;t&space;\mathbf{a}(t)" title="\LARGE \mathbf{p}(t) = \mathbf{p}(t) + \Delta t \mathbf{v}(t) \\ \\ \mathbf{v}(t) = \mathbf{v}(t) + \Delta t \mathbf{a}(t)" /></a>

Where the acceleration function is the one we derived above. Look at the `GolfBall` class and using the provided member variables: `mApproxPosition` and `mApprox Velocity`, write the implementation for `eulerIntegrator`. When you run the code you'll notice that there are two spheres. The copper sphere represents the motion as expressed by the formulas that we integrated directly, while the blue sphere uses the specified integration method. Choose different frame rates and observe what happens to the two spheres. Where does the blue one stop? Is it ahead or behind?

## Implicit Euler Integration
We can use the same formulas as before and derive implicit Euler from them. In essence, we change the order in which we update the position and velocity. Euler integration (also referred as *explicit* Euler) updates: position -> velocity. Implicit Euler on the other hand updates: velocity -> position. Fill in the details for `implicitEulerIntegrator` and do the same analysis as before. What is the difference between implicit and explicit Euler? Can you explain why there is a difference>

## Verlet Integration
The final integration method that we will use is called Verlet integration. The formula is as follows:

<a href="https://www.codecogs.com/eqnedit.php?latex=\LARGE&space;\mathbf{p}(t_2)&space;=&space;2\mathbf{p}(t_1)&space;-&space;\mathbf{p}(t_0)&space;&plus;&space;\Delta&space;t^2&space;\mathbf{a}(t)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\LARGE&space;\mathbf{p}(t_2)&space;=&space;2\mathbf{p}(t_1)&space;-&space;\mathbf{p}(t_0)&space;&plus;&space;\Delta&space;t^2&space;\mathbf{a}(t)" title="\LARGE \mathbf{p}(t_2) = 2\mathbf{p}(t_1) - \mathbf{p}(t_0) + \Delta t^2 \mathbf{a}(t)" /></a>

In short, Verlet integrates the position directly by using the current position and subtracting the previously computed position. The remaining block takes care of adding the acceleration and time. Fill in the details for `verletIntegrator` using the provided member variable `mApproxOldPosition` and do the same analysis as before.

## But wait... there's more!
There is another integrator, which is left as an exercise to the interested reader. It is fairly noticeable that both Euler methods and Verlet have serious accuracy problems, especially when either the time delta is too small or if the forces are too large. That said, these are the simplest integration techniques and require relatively few computations to work. In contrast, the Runge-Kutta 4 method is significantly more accurate at the cost of computational complexity. You can read about RK4 [here](http://mathworld.wolfram.com/Runge-KuttaMethod.html). It is recommended for the assignment to first use the previous integrators and once things are working *then* try for better accuracy.