

Pre-Flight: Many users that have existing clusters need to understand the potential impact of applying a profile/bundle to an their clusters. This can be achieved by comparing the current state of the cluster to the future state stored in Git. 

The pre-flight check is similar to the existing Impact Analysis in PMK today, where the current state of a cluster is compared to the Profile stored in the SaaS Management Plane. The Impact analysis collects all RBAC policies that match the RBAC policies in the profile and then compares them to expose the impact of what will change when the Profile is applied to the cluster, the Diff between the Profile and the Cluster is granular down to the verb level. 


The Arlon Pre-flight Check will be a text based diff that works similar to kubediff. 

Users should be able to select a cluster, select a bundle or profile and then run the pre-flight check. This process will collect all the related objects from the cluster, and then compare them to the bundle or profile, creating a text diff between all objects on an object by object basis. 





The Diff MVP could leverage the existing ArgoCD Diff engine that https://github.com/argoproj/gitops-engine/blob/master/pkg/diff/diff.go, however, the ArgoCD DIff relies on the object being under management already (Its comparing an ArgoCD App to the source in Git), 

The Argo integrated Diff compares apps, https://argo-cd.readthedocs.io/en/stable/user-guide/commands/argocd_app_diff/ 

As the cluster may not be running an existing ArgoCD App the Diff will need to work outside of the argocd platform.

