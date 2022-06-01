# Cloned Mode - ClusterSpec & Profile 

Cloned Mode enables clusters to be built from a ClusterSpec, and/or a Profile and operate from a git repository structure that is 100% independent of the base clusterSpec, Profile, and the Profiles referenced Bundles. 

### Why Clone?
* Cloning allows for rapid experimentation of new clusterSpec changes, Profile changes and Bundles without impacting other clusters 
* Cloning allows for snowflakes that still comply with declarative management 
* Cloning enables users to have their own cluster and administrators can maintain control of the clusters configuration. Resulting in less "well it works on my cluster" syndrome 
*Cloning enables troubleshooting on identical clusters without the worry or impacting the production configuration 

### How does Cloned Mode work? 
When a cluster is created using cloned mode the clusterSpec and the Profile are duplicated/cloned in Git. Arlon maintains the Profile as an object that no other cluster can use, all the bundles in the profile are cloned. Lastly, the clusterSpec is also cloned. In Git a user can expect to see the following

|-- /myGit/myClusters/  
&nbsp;  |---> ClonedCluster1/  
&nbsp;&nbsp;    |----> ClusterSpec/  
&nbsp;&nbsp;&nbsp;&nbsp;      ------> myClonedSpec  
&nbsp;&nbsp;    |----> Profile/  
&nbsp;&nbsp;&nbsp;&nbsp;      ------> myClonedProfile  
&nbsp;&nbsp;    |----> clonedBundles/  
&nbsp;&nbsp;&nbsp;&nbsp;      ------> App1  
&nbsp;&nbsp;&nbsp;&nbsp;      ------> App2  
&nbsp;&nbsp;&nbsp;&nbsp;      ------> RBAC  
&nbsp;&nbsp;&nbsp;&nbsp;      ------> Network Policy  


![Screen Shot 2022-06-01 at 1 09 53 PM](https://user-images.githubusercontent.com/51425288/171492664-6cd85192-8a44-47b8-a33c-c8a9a40785eb.png)

