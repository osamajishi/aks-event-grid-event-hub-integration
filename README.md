# Routing AKS Lifecycle Events to Event Hubs with Event Grid

## Objective

Deploy an Azure Kubernetes Service cluster, create an Event Hubs namespace and event hub, and route AKS cluster and node pool lifecycle events to the event hub through an Event Grid system topic subscription.

## Resources Created

- AKS cluster `myAKScluster` in East US, Kubernetes 1.36, Free tier, system-assigned managed identity
- Node pool `nodepool1` with 1 node, Standard_D2s_v3, VirtualMachineScaleSets, Ubuntu
- Event Hubs namespace `MyNamespaceosa`, Basic tier, 1 throughput unit
- Event hub `eventhub1`, 1 partition, 1 day retention
- Event Grid system topic for the AKS cluster
- Event subscription `MyEventGridSubscription` with an Event Hub endpoint

![Resource group resources](images/01-resource-group-resources.png)

## Implementation

### 1. Create the AKS cluster

Created `myAKScluster` with the Azure CLI using a single-node Linux agent pool, Standard_D2s_v3 node size, Kubernetes 1.36.4, and the Azure CNI network plugin.

![Create AKS cluster](images/02-create-aks-cluster.png)

### 2. Connect to the cluster and verify the node

Merged the cluster credentials into the local kubeconfig and checked the node with `kubectl get nodes`. Node `aks-nodepool1-25675839-vmss000000` reported Ready on Kubernetes v1.36.4.

![Connect to AKS cluster](images/03-connect-to-aks-cluster.png)

![Verify Kubernetes nodes](images/04-verify-kubernetes-nodes.png)

### 3. Create the Event Hubs namespace

Created the Basic tier namespace `MyNamespaceosa` in East US as the destination for AKS events.

![Create Event Hubs namespace](images/05-create-event-hubs-namespace.png)

### 4. Create the Event Grid subscription

Created `MyEventGridSubscription` from the AKS cluster to `eventhub1`, including the `NewKubernetesVersionAvailable`, `ClusterSupportEnded`, `ClusterSupportEnding`, `NodePoolRollingStarted`, `NodePoolRollingSucceeded`, and `NodePoolRollingFailed` event types.

![Create Event Grid subscription](images/06-create-event-grid-subscription.png)

### 5. Verify the event subscription

Queried the subscription with the Azure CLI and confirmed the provisioning state was Succeeded, with 30 maximum delivery attempts and a 1440 minute event time to live.

![Verify event subscription](images/07-verify-event-subscription.png)

## Validation

Opened the `MyNamespaceosa` overview in the Azure Portal and confirmed the namespace status was Succeeded with `eventhub1` registered and messaging metrics available.

![Validate Event Hubs namespace](images/08-validate-event-hubs-namespace.png)

## Key Learnings

- Creating an AKS cluster with the Azure CLI
- Connecting to AKS with kubeconfig and kubectl
- Event Grid system topics for AKS lifecycle events
- Routing events to an Event Hubs endpoint
- Filtering event types on an event subscription
