# Notifications
Notifications will alert users when clusters, or an object deployed into the cluster are no longer compliant. Compliance could be caused by the object changing in git, or a change made on the cluster. 

### Why are notifications important?
Some of the biggest challenges to adopting a completely automated environment that leverages declarative management are organizational barriers associated with adopting the tools and associated practices. And in some scenarios, finding the win/win that enhances existing requirements such as audit trails for regulatory compliance, with scale and agility. Simply put, installing ArgoCD or Flux and having it deploy applications or Kubernetes objects such as RBAC policies isn't going to magically change how a business runs, nor are they going to remove the barriers to adoption. 

Arlon looks to reduce the barriers to adopting a declarative management approach by enabling incremental organizational change, one significant feature that enables this are ArgoCD Notifications, now core to ArgoCD, Arlon will allow users to implement notifications for ClusterSpec, Profile and Bundles. Such that if either the sync state of the Application changes a notification will be sent out that communicates the issue.  

## How will notifications work? 

