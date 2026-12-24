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

Now that was interesting. I thought I broke it, because deleting the deployment meant that the deployment was gone.
So I thought flux was not working now... turned out, after waiting for reconciliation, everything was fine!

Now I found a new command that I will use to manually let flux reconcile:

flux reconcile kustomization apps 

So, the result is that I now know the sequence in the kustomization.yaml does not matter.

Next-up I finally noticed my original error. A typo in persistenVolumeClaim.

So now I'm going to revert everything back to my orininal script, with the correct spelling of persistentVolumeClaim.
