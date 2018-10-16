# Kubernetes and CSI

# Sidecar Containers
Sidecar containders extend and enhance the `main` container. They exist in the same pod as the `main` container sharing storage and network with it.

# Kubernetes External Component
This is completely implemented and maintained by the Kubernetes team. These extend kubernetes actions outside of kubernetes.

- Driver registrar, is a sidecar container that registers the CSI driver with kubelet, and adds the drivers custom NodeId to a label on the Kubernetes Node API Object. It does this by communicating with the Identity service on the CSI driver and also calling the 