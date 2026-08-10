---
layout: post
title: "When ExternalName is not enough: Kubernetes-native discovery for external workloads"
date: 2026-08-11
lang: en
image: /assets/img/external-service-discovery-operator.png
description: "Why I built External Service Discovery Operator: a lightweight Kubernetes controller that turns external DNS names and static IPs into native Services and EndpointSlices, without introducing a proxy, sidecar, or service mesh."
excerpt: "Kubernetes can already point a Service at an external hostname with ExternalName. But what if you want the actual external backends to exist as Kubernetes EndpointSlice endpoints and stay synchronized when their addresses change?"
---

Kubernetes does not always contain all of your workloads.

A platform may run most applications inside Kubernetes while still depending on:

* legacy applications running on virtual machines
* application servers that cannot yet be migrated
* databases hosted outside the cluster
* internal appliances
* workloads running on bare metal
* services living in another infrastructure environment

The networking problem is usually not difficult.

If the cluster can route to an external IP, Kubernetes workloads can reach it.

The operational problem appears later:

```text
Who keeps Kubernetes synchronized
when those external endpoints change?
```

That is the problem I wanted to solve with **[External Service Discovery Operator](https://github.com/pierinho13/external-service-discovery-operator)**.

It is a small Kubernetes controller that discovers external workloads and projects them into native:

```text
Service
+
EndpointSlice
```

resources.

No proxy.

No sidecar.

No data plane.

No service mesh.

Just discovery translated into Kubernetes-native networking resources.

---

## The obvious question: why not ExternalName?

Kubernetes already has:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: legacy-api
spec:
  type: ExternalName
  externalName: legacy-api.internal.example.com
```

For many workloads, this is exactly the right solution.

An `ExternalName` Service effectively provides:

```text
legacy-api.default.svc.cluster.local
                ↓
legacy-api.internal.example.com
                ↓
DNS resolution
```

If all you need is a Kubernetes DNS name that aliases an external DNS name, there is little reason to install an operator.

But `ExternalName` and External Service Discovery Operator solve slightly different problems.

With `ExternalName`, DNS resolution remains part of the consumer path.

The resolved addresses are not materialized by this operator as Kubernetes EndpointSlice endpoints.

External Service Discovery Operator instead performs:

```text
DNS name
   ↓
resolve
   ↓
10.140.0.11
10.140.0.12
10.140.0.13
   ↓
EndpointSlice
   ↓
selectorless Service
```

The distinction is subtle but important.

The external machines become concrete Kubernetes endpoints.

This matters especially when the external backend is replicated.

An `ExternalName` can point to a hostname that returns several addresses, but Kubernetes does not turn those addresses into individually visible backends. DNS resolution and any balancing behavior remain the responsibility of each client.

If the same Tomcat application runs on three external machines, the operator can instead represent all three replicas explicitly:

```text
tomcat.internal.example.com
        ↓
10.140.0.11:8080
10.140.0.12:8080
10.140.0.13:8080
        ↓
EndpointSlice
        ↓
Kubernetes-aware proxy or consumer
        ↓
traffic balanced across the replicas
```

The operator does not proxy or balance traffic itself. It supplies the native endpoint set so that a compatible ingress controller, Gateway API implementation, proxy, or other Kubernetes consumer can perform that balancing.

---

## Why would I want concrete EndpointSlices?

Suppose a legacy application still runs on three virtual machines:

```text
tomcat-01.internal.example.com → 10.140.0.11
tomcat-02.internal.example.com → 10.140.0.12
tomcat-03.internal.example.com → 10.140.0.13
```

Inside Kubernetes, I want consumers to see:

```text
Service/tomcat
       ↓
EndpointSlice
       ├── 10.140.0.11:8080
       ├── 10.140.0.12:8080
       └── 10.140.0.13:8080
```

Instead of maintaining those endpoints manually, I can declare:

```yaml
apiVersion: discovery.k8sready.com/v1alpha1
kind: DiscoveredService
metadata:
  name: tomcat
  namespace: default
spec:
  discovery:
    dns:
      names:
        - tomcat-01.internal.example.com
        - tomcat-02.internal.example.com
        - tomcat-03.internal.example.com

  ports:
    - name: http
      port: 8080
      protocol: TCP
```

The operator resolves the names and creates:

```text
Service/tomcat
EndpointSlice/tomcat
```

The Service has no selector because the workloads are not Kubernetes Pods.

The EndpointSlice contains the external addresses.

Kubernetes consumers can then reference a normal Service.

This is the key difference for replicated external backends: consumers see three endpoints behind one Service, rather than only a DNS alias whose resolution and balancing semantics vary by client.

---

## The original use case

This project came from a very concrete infrastructure problem.

The architecture looked roughly like:

```text
Internet
   ↓
Traefik
running in Kubernetes
   ↓
Service
   ↓
external Tomcat VMs
```

Tomcat was not running inside Kubernetes.

The original configuration therefore required manually maintaining something similar to:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: tomcat-erp-external
spec:
  ports:
    - name: http
      port: 8080

---

apiVersion: v1
kind: Endpoints
metadata:
  name: tomcat-erp-external
subsets:
  - addresses:
      - ip: 10.140.0.11
    ports:
      - name: http
        port: 8080
```

It works.

But now the infrastructure repository contains the VM's current IP address.

If the VM is recreated and becomes:

```text
10.140.0.11
      ↓
10.140.0.57
```

someone must update Git.

That means the Git repository is storing an implementation detail that DNS already knows.

I wanted instead:

```text
Git
 |
 | stable
 v
tomcat-01.internal.example.com
 |
 | DNS changes
 v
10.140.0.57
 |
 v
EndpointSlice updated automatically
```

The desired configuration stays stable while discovery handles the runtime address.

---

## DNS discovery

A `DiscoveredService` can reference one or several DNS names:

```yaml
apiVersion: discovery.k8sready.com/v1alpha1
kind: DiscoveredService
metadata:
  name: legacy-backend
spec:
  discovery:
    dns:
      names:
        - backend.internal.example.com

  ports:
    - name: http
      port: 8080
```

A single DNS name may also expose multiple A records:

```text
backend.internal.example.com

10.140.0.11
10.140.0.12
10.140.0.13
```

The operator normalizes that into:

```text
EndpointSlice

10.140.0.11
10.140.0.12
10.140.0.13
```

DNS discovery is periodically refreshed.

If the result changes:

```text
before

10.140.0.11
10.140.0.12

after

10.140.0.11
10.140.0.57
```

the EndpointSlice is reconciled accordingly.

No Git change is required.

---

## Failure should not mean deleting working endpoints

DNS can fail temporarily.

A resolver may be unavailable.

An internal DNS zone may experience an issue.

A hostname may temporarily fail resolution.

In that situation, replacing a healthy EndpointSlice with an empty one would usually make the outage worse.

The operator therefore follows a last-known-good model.

If discovery succeeds:

```text
DNS
 ↓
10.140.0.11
10.140.0.12

Ready=True
Endpoints=2
```

and the next discovery fails:

```text
DNS
 ↓
error

Ready=False
Reason=DiscoveryFailed
```

the previously materialized EndpointSlice remains untouched.

The operator reports the failure through Kubernetes status without destroying the last successfully discovered state.

---

## Static discovery

DNS is not always available.

Some external systems simply have fixed addresses.

For those cases:

```yaml
apiVersion: discovery.k8sready.com/v1alpha1
kind: DiscoveredService
metadata:
  name: network-appliance
spec:
  discovery:
    static:
      addresses:
        - 10.20.0.10
        - 10.20.0.11

  ports:
    - name: https
      port: 443
```

This produces the same Kubernetes abstraction:

```text
DiscoveredService
       ↓
Service
+
EndpointSlice
```

but without periodic DNS discovery.

Static discovery is useful for:

* network appliances
* stable legacy machines
* migration environments
* systems without internal DNS

If stable DNS names exist and IP addresses may change, DNS discovery is usually the more useful model.

---

## Why EndpointSlice instead of Endpoints?

The original manual setup used the legacy Kubernetes `Endpoints` resource.

The operator deliberately uses:

```text
discovery.k8s.io/v1
EndpointSlice
```

instead.

EndpointSlice is the modern Kubernetes API used to represent Service backends.

The relationship looks like:

```text
Service
   |
   | kubernetes.io/service-name
   ↓
EndpointSlice
   |
   ├── backend 1
   ├── backend 2
   └── backend 3
```

This is particularly useful for selectorless Services.

Normally Kubernetes discovers Service endpoints from Pods matching a selector.

External workloads do not have Kubernetes labels.

The operator therefore becomes the controller responsible for maintaining the EndpointSlice.

---

## Infrastructure-provider independent by design

An interesting property of DNS discovery is that the controller does not need to know where a machine runs.

The same configuration model can represent workloads in:

```text
Google Cloud
AWS
Azure
VMware
OpenStack
bare metal
on-premises infrastructure
```

The operator does not ask:

```text
Which cloud provider owns this machine?
```

It asks:

```text
What addresses does this name currently resolve to?
```

The contract remains:

```text
DNS
 ↓
addresses
 ↓
EndpointSlice
```

There is no cloud SDK in that path.

No cloud credentials are required.

The Kubernetes cluster only needs:

1. DNS visibility to the configured names
2. network connectivity to the resulting addresses

The operator does not create that connectivity.

---

## What the operator deliberately does not do

Keeping the project small is intentional.

External Service Discovery Operator is currently not:

* a load balancer
* a proxy
* a service mesh
* a health checker
* a cloud inventory system
* an ingress controller
* a Gateway API controller
* a DNS server

It does not create Traefik `IngressRoute` resources.

It does not proxy application traffic.

It does not inject sidecars.

It does not actively probe whether an external application is healthy.

Its responsibility ends here:

```text
discover
   ↓
normalize
   ↓
Service + EndpointSlice
```

The consumer decides what to do with those endpoints.

---

## When ExternalName is still the better choice

This operator is not intended to replace `ExternalName`.

If your requirement is simply:

```text
Kubernetes name
      ↓
external DNS name
```

use `ExternalName`.

For example:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: database
spec:
  type: ExternalName
  externalName: database.internal.example.com
```

That is simpler.

No controller is required.

No CRD is required.

No additional component needs to run.

External Service Discovery Operator becomes interesting when the requirement changes to:

```text
I want the external targets themselves
represented as Kubernetes endpoints.
```

A useful rule is:

```text
Need only DNS aliasing?
        ↓
ExternalName

Need concrete external targets as EndpointSlices?
        ↓
DiscoveredService
```

---

## A useful migration bridge

One of the scenarios I find most interesting is gradual Kubernetes adoption.

Real migrations rarely look like:

```text
VM infrastructure
      ↓
one migration event
      ↓
everything Kubernetes
```

They usually look more like:

```text
Kubernetes
├── new services
├── APIs
├── workers
└── ingress

VMs
├── legacy application
├── ERP
├── application server
└── systems waiting for migration
```

Those two environments may coexist for years.

A small discovery controller provides a bridge:

```text
external workloads
       ↓
DNS
       ↓
DiscoveredService
       ↓
Service + EndpointSlice
       ↓
Kubernetes-native consumers
```

The external application does not need to know Kubernetes exists.

The Kubernetes consumer does not need to know how the external workload was provisioned.

---

## Architecture

At a high level:

```text
External workloads
        |
        v
DiscoveredService
        |
        v
Discovery Provider
        |
        v
External Service Discovery Operator
        |
        +--> Service
        |
        +--> EndpointSlice
        |
        v
Kubernetes consumers
Traefik / Gateway API / applications / controllers
```

<figure>
  <img
    src="/assets/img/external-service-discovery-operator.png"
    alt="External Service Discovery Operator architecture showing external workloads discovered through DNS and projected into Kubernetes Services and EndpointSlices"
    loading="lazy"
  />
  <figcaption>
    External Service Discovery Operator turns external DNS names or static addresses into Kubernetes-native Service and EndpointSlice resources.
  </figcaption>
</figure>

---

## Installation

Version `0.1.1` is available as an OCI Helm chart.

```bash
helm upgrade --install external-service-discovery-operator \
  oci://ghcr.io/pierinho13/charts/external-service-discovery-operator \
  --version 0.1.1 \
  --namespace external-service-discovery-operator-system \
  --create-namespace
```

The controller image is also published through GitHub Container Registry.

---

## Final thoughts

The interesting part of this project is not resolving DNS.

DNS resolution is easy.

Creating a Service is easy.

Creating an EndpointSlice is easy.

The useful part is connecting those pieces through a continuously reconciled Kubernetes API:

```text
stable desired state
        ↓
external discovery
        ↓
changing runtime addresses
        ↓
Kubernetes-native endpoints
```

Sometimes `ExternalName` is exactly what you need.

Sometimes putting an external hostname directly in application configuration is even simpler.

But when Kubernetes consumers need external workloads to behave like native Service endpoints, there is a small gap between DNS and EndpointSlice management.

That is the gap this project is designed to fill.

The project is open source:

<a href="https://github.com/pierinho13/external-service-discovery-operator" target="_blank" rel="noopener noreferrer">
  https://github.com/pierinho13/external-service-discovery-operator
</a>

The current release supports DNS and static discovery, IPv4 EndpointSlices, periodic DNS refresh, deterministic reconciliation, and last-known-good behavior during discovery failures.

If you are running hybrid Kubernetes/VM environments, migrating legacy workloads, or maintaining selectorless Services manually, I would be especially interested in feedback about the use case.
