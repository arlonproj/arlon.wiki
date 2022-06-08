The basic premise of GitOps is to state that the known state is that which is stored in a Git repository, and that any deviation from that state is unwanted and to restore the state to what is represented in Git. 
This ideal state requires significant organization change and may ultimately be to rigid, causing non-compliance or impacting productivity. 

To create a more flexible approach Arlon will have multiple modes for managing the how a cluster operates and what will happen when changes are made in Git, or to the clusters running state. 

### Enforcement: 
When a user creates a cluster they should be able to specify if the cluster is going to be under one of three policies, Enforced, Monitored or Unmanaged.

  Enforced: will cause any 'drift' to be automatically overwritten/restored back to the state declared in the Profile, Bundle and/or clusterSpec. An event is stored in Arlon for historic/audit capabilities and if elected a notification is send. 

  Monitored: Monitored acts as an overseer, looking for changes in Bundles, Profiles and clusterSpecs, when drift is detected an audit event is logged and if enabled, a notification send. 

  Unmanaged: No automated drift management will be active. Users can manually invoke a Diff Analysis 

### Audit
  Audit: Only Enforced and Monitored will log audit events. Event should be logged when:
    *  A change is detected and contain where the change is (GitRepo or Cluster)
    *  When ArgoCD Sync, replace, repair, prune actions are made, either manually or automated
  Audits should store a history of the Diff, at a minimum the actual Diff (which lines were not matching) 

Audit logs should be saved in Arlon and support sending the events to an external system via at a minimum web hook. 


