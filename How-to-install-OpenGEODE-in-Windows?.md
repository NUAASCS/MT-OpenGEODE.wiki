# Suggestion

The best way to install OpenGEODE in windows is to download the TASTE environment, because the former is a part of the latter. Please go to the [TASTE WEB](https://taste.tools/) or [Here 64-bit](https://download.tuxfamily.org/taste/TASTE-VM-9.1-beta2-64bit.ova) to download the latest version of the TASTE tool. 

You only need to open the TASTE virtual machine and then open the terminal, input the command 'opengeode' to get the GUI of OpenGEODE, or use the command 'opengeode --help' to find all features!

The windows version is very old and lacks maintenance， if you really need a windows version, just follow below steps.

# Preparation

1. download the windows version of OpenGEODE from [TASTE wiki](http://download.tuxfamily.org/taste/opengeode_windows.zip)
2. download the release version (source code) of ASN.1 compiler from [ASN.1 Github](https://github.com/ttsiodras/asn1scc/releases)
3. download the latest version of Virtual Studio from [VS](https://visualstudio.microsoft.com/) in order to build the ASN.1 compiler on your computer. (I select Microsoft Visual Studio Community 2019 Version 16.6.2.)

# Installation

1. The _opengeode_windows.zip_ must be unzipped to the path _C:\temp\_
2. To compile the ASN.1 project, we need some necessary components during the installation of VS: **F#** and **.NETFramework4.5**
![necessary components of VS](https://github.com/NUAASCS/MT-OpenGEODE/blob/master/Image/vs.png)

3. Open _Asn1.sln_ and build the Asn1f4 project (right-click/build)
![build asn1f4 project](https://github.com/NUAASCS/MT-OpenGEODE/blob/master/Image/vsp.png)

4. The path of the generated asn.1 compiler should be added to the system path. My asn.1 compiler is _C:\temp\asn1scc\Asn1f4\bin\Debug\Asn1f4.exe_

# Usage

1. Open the OPenGEODE located in _C:\temp\opengeode_windows\opengeode.exe_
2. Use the asn.1 compiler on command like _asn1f4.exe --help_ or _asn1f4.exe -Ada yourfile.asn_