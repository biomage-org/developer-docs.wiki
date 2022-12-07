# Prerequisites

- [Flux CLI](https://fluxcd.io/flux/cmd/)
- Access to cluster

# Steps

1. Make sure that you are connected to the right Kubernetes cluster. Run `kubectl config current-context` to show the current context you are using.
2. If you are not in the correct context, run `kubectl config use-context <context name>` to switch to the correct cluster. Confirm you are using the correct context by running `kubectl config current-context` again.
3. Run `flux uninstall --namespace flux-system` to uninstall Flux.
4. Confirm Flux v2 has been deleted from the cluster by going to Pods in Lens and filtering for the `flux-system` namespace. If the namespace is not there or no pods are available, Flux v2 has been uninstalled from the cluster.

Take note that any pods that are not inside the `flux-system` namespace is not deleted after the uninstall. These pods will still be available. If you want to delete these pods, you can remove them by deleting their namespaces manually in Namespace.