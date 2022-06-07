To build on the prototype Arlon is now working towards a more user friendly and scalable tool. The prototype has the following limitations: 
1.A user must install and configure ArgoCD, CAPI and Arlon
2.The user must manually build the CLI for their desktop OS
3.The user must install ArgoCD CLI and connect to ArgoCD 
4.The CLI leverages the users current Kubectl Context 
5.The CLI leverages the users current argoCD CLI 
6.The user needs to manually extract a secret to connect Arlon Controller to ArgoCD 
7.The user must log into ArgoCD every 24 hours otherwise Arlon fails to execute its commands 
8.


 