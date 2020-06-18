# Introduction

OpenGeode is able to create state machine diagrams using part of SDL-92 and SDL-2000 language definitions. OpenGeode has been selected as the tool for managing the state machines on all modelling levels, so the behaviour of the different	models is represented as SDL state machines[1]. 


# EFSM: Extended Finite State Machine [2]

An Extended Finite State machine $E$ \cite{cheng1993automatic} is defined as the 7-tuple ($S, I, O, D, F, U, T$), where

* $S$ is a set of \emph{symbolic} states
* $I$ is a set of input symbols
* $O$ is a set of output symbols
* $D$ is an n-dimensional space $D_1 \times \ldots \times D_n$
* $F$ is a set of \emph{enabling} functions $f_i$ such as $f_i: D \to \{0, 1\}$
* $U$ is a set of \emph{update} transformation $u_i$ such that $u_i: D \to D$, and 
* $T$ is a transition relation such that $T: S \times F \times I \to S \times U \times O$


# References

[1] Pereira, André Filipe Gonçalves. "On-board Software Reference Architecture (OSRA) Development Analysis." (2016).
[2] Cheng, Kwang-Ting, and Avinash S. Krishnakumar. "Automatic functional test generation using the extended finite state machine model." 30th ACM/IEEE Design Automation Conference. IEEE, 1993.