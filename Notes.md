kubelet & kube-proxy need to be able to contact the apiserver.

This probably can't be done using the internal service IP, as kube-proxy needs to set that up...

Anycast seems like the easiest option, as the plan is for layer 3 routing for all pods and so on.
Possibly setting the apiservers list to be localhost & the anycast address, to cover bootstrapping.


Question: publically routable address for this anycast, or keep it cluster local (using reserved address space)