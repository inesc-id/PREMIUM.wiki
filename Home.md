Welcome to the PREMIUM wiki!

**PREMIUM** stands for **P**rivate **RE**active **M**ult**I**path comm**U**nication **M**iddleware

PREMIUM provides a mechanism to split network traffic among multiple paths, and is able to react in near real-time to hijacking attacks. 
The solution uses two components: MACHETE and Darshana. 
The first is a multipath communication component that splits data, with Multipath TCP (MPTCP), among multiple physical paths on top of an overlay network, using when possible multiple Internet Service Providers (ISPs) through multihoming.
The second is a route hijacking monitor, that uses a combination of detection mechanisms to alert the user that its data traffic is likely being intercepted. The end client uses this reactive middleware so that hijack alerts can trigger path changes, to protect the communication.

Here you can find instructions for the demos:
- [[PREMIUM multi-path demonstration|PREMIUM multi-path demo]]
- [[PREMIUM monitoring demonstration|PREMIUM monitoring demo]]

For more information about PREMIUM and its components please read and cite ;) the following publications ([BibTeX file](PREMIUM.bib)):

Diogo Raposo, Miguel L. Pardal, Luis Rodrigues, Miguel Correia
_MACHETE: Multi-path Communication for Cloud Security_
IEEE International Symposium on Network Computing and Applications (NCA), 2016.

Karan H. Balu, Miguel L. Pardal, Miguel Correia
_DARSHANA: Detecting Route Hijacking For Communication Confidentiality_
IEEE International Symposium on Network Computing and Applications (NCA), 2016.

***

More about PREMIUM and the SafeCloud project at:
- https://github.com/inesc-id/PREMIUM
- http://www.safecloud-project.eu/
