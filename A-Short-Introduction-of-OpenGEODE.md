# Introduction

OpenGeode is able to create state machine diagrams using part of SDL-92 and SDL-2000 language definitions. OpenGeode has been selected as the tool for managing the state machines on all modelling levels, so the behaviour of the different	models is represented as SDL state machines[1]. 


# EFSM: Extended Finite State Machine [2]

An Extended Finite State machine _E_ is defined as the 7-tuple (_S, I, O, D, F, U, T_), where

* _S_ is a set of _symbolic_ states
* _I_ is a set of input symbols
* _O_ is a set of output symbols
* _D_ is an n-dimensional space ![](https://latex.codecogs.com/svg.latex?D_1%20\times%20\ldots%20\times%20D_n)
* _F_ is a set of _enabling_ functions ![](https://latex.codecogs.com/svg.latex?f_i$%20such%20as%20$f_i:%20D%20\to%20\{0,%201\})
* _U_ is a set of _update_ transformation ![](https://latex.codecogs.com/svg.latex?u_i$%20such%20that%20$u_i:%20D%20\to%20D), and 
* _T_ is a transition relation such that ![](https://latex.codecogs.com/svg.latex?T:%20S%20\times%20F%20\times%20I%20\to%20S%20\times%20U%20\times%20O)


# References

[1] Pereira, André Filipe Gonçalves. "On-board Software Reference Architecture (OSRA) Development Analysis." (2016).

[2] Cheng, Kwang-Ting, and Avinash S. Krishnakumar. "Automatic functional test generation using the extended finite state machine model." 30th ACM/IEEE Design Automation Conference. IEEE, 1993.