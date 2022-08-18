Welcome to the arlon wiki!

This wiki captures key facts about Arlon, feature specifications and discussions on new/potential features. 

Use the links below to navigate around the wiki. 

[About Arlon](https://github.com/arlonproj/arlon/wiki/Arlon-Home)


## Arlon core features
🚧 [Linked Mode](https://github.com/arlonproj/arlon/wiki/%5BFeature%5D-Linked-Mode)  
⛔ [Cloned Mode](https://github.com/arlonproj/arlon/wiki/%5BFeature%5D-Cloned-Mode)  
⛔ [Notifications](https://github.com/arlonproj/arlon/wiki/%5BFeature%5D-Notifications)  
⛔ [Diff and Pre-flight Checks](https://github.com/arlonproj/arlon/wiki/%5BFeature%5D-Diff-&-Pre-Flight-Checks)  
⛔ [Enforcement Modes](https://github.com/arlonproj/arlon/wiki/%5BFeature%5D-Enforcement-&-Audit-Trails)

### Issue Sizing and Time Estimates 

Name | Effort estimate in man weeks
-- | --
XS | 0.5
S | 1
M | 2
L | 3
XL | 4
XXL | 6

</google-sheets-html-origin>



# Arlon Stages/Lifecycle 

## Active
- [ ] 0.9.0 - > 🏗️ 
> https://github.com/arlonproj/arlon/milestone/1
> The current focus of Arlon is on adapting design decisions made in the PoC to be more gitOps compliant, support ClusterAPI CRs directly and enhance the CLI with context management. 
> Feature Goals: Bootstrap and the full ClusterAPI for AWS.

### Future
Each future release is planned out to an 8 week cycle. Releases may be rescoped in length based on effort estimates. 
- [ ] 0.10.0 - > ⏳
> https://github.com/arlonproj/arlon/milestone/5 
- [ ] 0.11.0 - > 🗓️
> https://github.com/arlonproj/arlon/milestone/7
- [ ] 0.12.0 - > 🗓️
> https://github.com/arlonproj/arlon/milestone/8
- [ ] 0.13.0 - > 🗓️
> https://github.com/arlonproj/arlon/milestone/9


### Closed 

✅ `2022/04/01` -> Arlon Proof of Concept 

* [Arlon PoC](https://github.com/arlonproj/arlon/wiki/Arlon-PoC) is available for testing. 
> The Arlon PoC is a prototype client tool that works with ClusterAPI, argoCD and a cluster-side controller that will build clusters in EKS based on three base objects leveraging git as the declared source of truth. The objects include: clusterSpec (ClusterAPI or CrossPlane - Cloud, K8s version, nodes, SSH Keys), Bundles (Applications or K8s Objects) and Profiles (list of bundles).  

<img width="971" alt="image-20220114-031452" src="https://user-images.githubusercontent.com/51425288/171508441-d630ebb9-60f6-4d52-83b2-99e7c25d55a2.png">

