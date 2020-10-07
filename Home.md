Welcome to the Adapative Controller under the single Neural Mass Model! The Adaptive Controller could compsensate slow time-varying system parameters.
# Adaptive Controller[[1]](https://ieeexplore.ieee.org/abstract/document/7869402/)[[2]](https://www.sciencedirect.com/science/article/abs/pii/S0967066115000702?via%3Dihub)
## The mathematics model of plant
The name of the plant is neural mass model (NMM) crated by Ben H. Jansen, Vincent G. Rit[[3]](https://link.springer.com/article/10.1007/BF00199471) in 1995 (maybe earlier). Under different special parameters, the plant could generate a similar brain electroencephalograms (EEG) data signals and EEG signals of different rhythms. The expression of the plant is equation(1).

![equation 1](https://github.com/LLiang-Li/Adapative-Controller-under-the-single-Neural-Mass-Model/blob/main/image/model.PNG)    (1)

where u^n is input of the plant. The reference [[3]](https://link.springer.com/article/10.1007/BF00199471) in 1995 (maybe earlier) would show more detail about the plant.

## Closed-loop scheme and control law
The closed-loop structure can express:

![equation 2](https://github.com/LLiang-Li/Adapative-Controller-under-the-single-Neural-Mass-Model/blob/main/image/closeedloop.PNG)    (2)

where e equals y_d-y and delta equals x_d-x_4+x_6. The variable x_4 is auxiliary variable.

The control law can express:

![equation 3](https://github.com/LLiang-Li/Adapative-Controller-under-the-single-Neural-Mass-Model/blob/main/image/controllaw.PNG)

where k_i (i=1, 3) is controller gain and grate 0.



