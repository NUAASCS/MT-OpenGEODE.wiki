# Abstract [1]

TASTE addresses the modelling and deployment of distributed systems containing heterogeneous software and hardware components.
		
It relies on two complementary languages, AADL and ASN.1, that allow creating embedded systems which functional parts are made of C, Ada, SDL, SCADE, Simulink and/or VHDL code.

# TASTE Introduction [1] [2]

![TASTE overview](https://github.com/NUAASCS/MT-OpenGEODE/blob/master/Image/TheTASTEToolset.jpg)


**The philosophy is to let the user only focus on his functional code, letting him write it in the language of his choice,** may it be a modelling language or a low-level implementation language.
	
To achieve this, TASTE relies on two simple modelling languages: AADL and ASN.1. AADL is used to capture the system logical and physical architecture, while ASN.1 is used to express formally all the messages exchanged by the various system interfaces.
	
To design distributed system architecture in AADL, TASTE uses a portable and light-weight middleware called PolyORB-HI, which provides the portability abstraction across a wide range of target operating systems such as Windows, Linux,	Xenomai (real-time Linux) and RTEMS.

# TASTE Development Process [3]

The TASTE development process consists of the following steps:

* describe the system logical architecture and interfaces (**ASN.1, AADL**)
* describe the system behavior (**SDL**)
* describe the deployment of the functionality on the avionics hardware (**PolyORB-HI**)
* verify the models (i.e. schedulability, fault resilience) (**Cheddar, MAST**)
* generate code, build the system and download on simulator or target (**Ocarina + ASNSCC + OpenGEODE**)
* monitor and interact with the system at run-time

# TASTE Multi-Core [4, 5]

The purpose is to provide some multi-core extensions to TASTE.

(to be continued...)

Some other available presentations and papers are listed as follows [6] [7] [8] [9].

# Reference

[1] Perrotin, Maxime, et al. "TASTE: a real-time software engineering tool-chain overview, status, and future." International SDL Forum. Springer, Berlin, Heidelberg, 2011.

[2] Fabbri, T., et al. "Towards integration of Overture into TASTE." The 14th Overture Workshop: Towards Analytical Tool Chains. 2016.

[3] Verhoef, Marcel, and Maxime Perrotin. "TASTE for Overture to keep SLIM." Proceedings of the 13th Overture Workshop. 2015.

[4] Hugues, Jérôme, Christophe Honvault, and Claire Pagetti. "Model-based design, analysis and synthesis for multi-core and TSP avionics targets." (2018): 1-9.

[5] Honvault, Christophe, Jérôme Hugues, and Claire Pagetti. "Model-Based Design, Analysis and Synthesis for TSP Multi-Core Space systems." 2018.

[6] Perrotin, Maxime, et al. "TASTE in action." 2016.

[7] Perrotin, Maxime, et al. "TASTE: An open-source tool-chain for embedded system and software development." 2012.

[8] Perrotin, A., et al. "The TASTE Toolset: turning human designed heterogeneous systems into computer built homogeneous software." 2010.

[9] Presentation: What is taste. https://download.tuxfamily.org/taste/misc/what_is_taste.pdf