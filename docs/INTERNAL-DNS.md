This is a **Kubernetes internal DNS address**. It allows one application running inside your Kubernetes cluster to communicate with another application using its Service name instead of an IP address.

Let's break it down:

```
linkding.linkding.svc.cluster.local:9090
```

## **1. Understanding each part**

# **linkding**

**Service name**

The Kubernetes Service that exposes your Linkding application.

# **linkding**

**Namespace**

The namespace where the Service exists.

# **svc**

**Service DNS subdomain**

Indicates that this DNS record belongs to a Kubernetes Service.

# **cluster.local**

**Cluster DNS domain**

The default Kubernetes cluster DNS suffix. Your cluster can be configured with a different domain.

# **9090**

**Port**

The port exposed by the Linkding Kubernetes Service.

## **2. How does it actually work?**

Imagine your Linkding application has these Kubernetes resources:

**Namespace:&#x20;**`linkding`

**Service: linkding**

ClusterIP

Port: 9090

**Linkding Pod**

Running

Kubernetes Service routes traffic to the matching Pod using its labels.

When `cloudflared` tries to access:

```
linkding.linkding.svc.cluster.local:9090
```

The process is:

1. cloudflared asks Kubernetes DNS (CoreDNS) to resolve the hostname.
2. CoreDNS looks up the Service named `linkding` in namespace `linkding`.
3. DNS returns the Service's ClusterIP.
4. cloudflared connects to that IP on port `9090`.
5. Kubernetes Service forwards traffic to a healthy Linkding Pod.

This means you don't need to know the Pod IP. Even if Kubernetes replaces your Pod, the Service DNS name remains stable.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://kubernetes.io\&sz=32)

Kubernetes+1



## **3. Why not just use&#x20;**`linkding:9090`**?**

Because namespaces matter.

| Address                               | Meaning                           |
| ------------------------------------- | --------------------------------- |
| `linkding`                            | Service in the caller's namespace |
| `linkding.linkding`                   | Service in namespace `linkding`   |
| `linkding.linkding.svc.cluster.local` | Fully qualified Service DNS name  |

If cloudflared runs in the `cloudflared` namespace and Linkding runs in the `linkding` namespace, using just `linkding` won't normally resolve to the intended Service.

## **4. Try it yourself**

First, inspect your Service:

```
kubectl get svc -n linkding
```

Then test DNS from your cloudflared Pod:

```
kubectl exec -it -n cloudflared \
  deployment/cloudflared-deployment -- \
  nslookup linkding.linkding.svc.cluster.local
```

It should return the ClusterIP of your Linkding Service.

## **5. Remember this pattern**

**Kubernetes Service DNS format**

# **service.namespace.svc.cluster.local**

Add `:PORT` when connecting to a specific service port.

Once you understand this, connecting applications inside Kubernetes becomes much easier. You can communicate between services without hardcoding IP addresses.