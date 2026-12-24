# kube-cluster-s-001
Kubernetes cluster for educational purpose on s-001

2026-12-23:

After a couple of weeks of study, I have finally managed to install one app (linkding)
on the cluster. This is a huge milestone!

I have used the monorepo system of fluxcd.

At 13:06 I have been trying to add persistenstorage to linkding.
A lot of tinkering. But I am close!

Apparently flux leaves some residue code on the system.

I fixed this by kubectl delete deployment linkding, suggested by fellows from Kubecraft. Glad I am not alone in this!

Now I need to verify what works and what not.

First test: in apps/base/linkding/kustomization.yaml I changed the sequence of files called.
and now kdd linkding (I aliased kubectl delete deployment to that) 
