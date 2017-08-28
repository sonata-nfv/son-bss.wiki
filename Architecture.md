<p align="center"><img src="https://github.com/sonata-nfv/son-bss/wiki/images/sonata_logo_400px.png" /></p>

# Architecture

The BSS is a graphical user interface that is composed by four modules:
* Network Services
* Requests
* Network Services Instances
* Licence Store

All the interactions between the BSS and the SONATA platform are performed through the Gatekeeper module and, concretely, through the Gatekeeper's son-gtkapi module, a component that exposes a RESTful API which allows the communication with the entire platform.

<p align="center"><img src="https://github.com/sonata-nfv/son-bss/wiki/images/InternalArchitecture.png" />