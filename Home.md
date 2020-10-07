Welcome to the Adapative Controller under the single Neural Mass Model! The Adaptive Controller could compsensate slow time-varying system parameters.
# Adaptive Controller Design[[1]](https://ieeexplore.ieee.org/abstract/document/7869402/)[[2]](https://www.sciencedirect.com/science/article/abs/pii/S0967066115000702?via%3Dihub)
## The mathematics model of plant
The name of the plant is neural mass model (NMM) crated by Ben H. Jansen, Vincent G. Rit[[3]](https://link.springer.com/article/10.1007/BF00199471) in 1995 (maybe earlier). Under different special parameters, the plant could generate a similar brain electroencephalograms (EEG) data signals and EEG signals of different rhythms. The expression of the plant is equation(1).

![equation 1](https://github.com/LLiang-Li/Adapative-Controller-under-the-single-Neural-Mass-Model/blob/main/image/model.PNG)    (1)

where u is input of the plant. The reference [[3]](https://link.springer.com/article/10.1007/BF00199471) in 1995 (maybe earlier) would show more detail about the plant.

## Closed-loop scheme and control law
The closed-loop structure can express:

![equation 2](https://github.com/LLiang-Li/Adapative-Controller-under-the-single-Neural-Mass-Model/blob/main/image/closeedloop.PNG)    (2)

where e equals y_d-y and delta equals x_d-x_4+x_6. The variable x_4 is auxiliary variable.

The control law can express:

![equation 3](https://github.com/LLiang-Li/Adapative-Controller-under-the-single-Neural-Mass-Model/blob/main/image/controllaw.PNG)    (3)

where k_i (i=1, 3) is controller gain and grate 0.

## Stability analysis
To guarantee the stability of the closed-loop feedback system and the tracking error e and δ will approach zero as time goes to infinity, a detailed Lyapunov candidate function,V , is defined as:

![equation 4](https://github.com/LLiang-Li/Adapative-Controller-under-the-single-Neural-Mass-Model/blob/main/image/lay.PNG)    (4)

Equations (1) and (2) are substituted into The derivative of equation (3) with respect to time and the result is simplified. The derivate of the candidate Lyapunov function becomes

![eqaution 5](https://github.com/LLiang-Li/Adapative-Controller-under-the-single-Neural-Mass-Model/blob/main/image/laydiff.PNG)    (5)

It is a conclusion from equations (4) and (5) that V is positive definite and radially unbounded while the derivate of V is negative semi-definite. As a result, all signals in NAMINO system are bounded.

Lemma 1 (the Lyapunov-like Lemma (Barbalat’s Lemma)[[4]](https://books.google.com.ua/books?hl=zh-CN&lr=&id=1HzkBwAAQBAJ&oi=fnd&pg=PA1&dq=Lyapunov-based+control+of+mechanical+systems&ots=26wMIyCeqV&sig=Zc5xgx0ysg2PgaRiiLqe34EKGDI&redir_esc=y#v=onepage&q=Lyapunov-based%20control%20of%20mechanical%20systems&f=false)

![lemma](https://github.com/LLiang-Li/Adapative-Controller-under-the-single-Neural-Mass-Model/blob/main/image/lemma.png)

In fact, eqaution satisfies the Lemma1. It can be a conclusion that the system is asymptotically stable with the designed control law.

# Simulation Introduction
The block connection diagram is show in figue 1, and the Adaptive controller subsystem is show in figure 2.

![figure 1](https://github.com/LLiang-Li/Adapative-Controller-under-the-single-Neural-Mass-Model/blob/main/image/top_model.png)    figure 1

![figure 2](https://github.com/LLiang-Li/Adapative-Controller-under-the-single-Neural-Mass-Model/blob/main/image/adaptive.png)    figure 2

In figure 1, the block `goto` of the Controller gain Pane is used to control the simulation style achieved by stateflow. The subsystems `Param` and `Show` are respectively the intermediate calculation of controller and scope of observed signals. The annotation `code generation` is a link for starting code generation. In figure 2, Blocks mainly express the equation 3. Otherwise, the additional fearture are explored by yourself.

# Simulation Result
The block connection diagram is show in figue 1, and the Adaptive controller subsystem is show in figure 2.

![figure 1](https://github.com/LLiang-Li/Adapative-Controller-under-the-single-Neural-Mass-Model/blob/main/image/top_model.png)    figure 1

![figure 2](https://github.com/LLiang-Li/Adapative-Controller-under-the-single-Neural-Mass-Model/blob/main/image/adaptive.png)    figure 2

In figure 1, the block `goto` of the Controller gain Pane is used to control the simulation style achieved by stateflow. The subsystems `Param` and `Show` are respectively the intermediate calculation of controller and scope of observed signals. The annotation `code generation` is a link for starting code generation. In figure 2, Blocks mainly express the equation 3. Otherwise, the additional fearture are explored by yourself.

# Simulation Result
The simulation result is shown in figure 3. The similation condition is that the parameter is slow time-varying. In figure 3, there are three subfigures which are estimated curves, output curve, tracking error curve and controller output (`u` in equation (1)). It could show that the tracking error is very small, the slow time-varying could be compensated quickly and the controller output is acceptive. Under the same condition, the PID can't obtain among result (You could have a try).

![figure 3](https://github.com/LLiang-Li/Adapative-Controller-under-the-single-Neural-Mass-Model/blob/main/image/simulationresult.PNG)    figure 3