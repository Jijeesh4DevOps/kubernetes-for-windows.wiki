---
title: Kubernetes Master From Scratch
author: jijeesh

description: Creating a Kubernetes cluster master from scratch.
keywords: kubernetes, 1.9, master, linux
---

# Kubernetes Master  From Scratch #
This page will walk through a manual deployment of a Kubernetes master from start to finish.

A recently-updated, Centos-like Linux machine is required to follow along. Windows does not come into the picture at all; binaries are cross-compiled from Linux.


> [!Warning]  
> Because of the volatility of Kubernetes from version to version, this guide may make assumptions that are not true in the future.


## Preparing the Master ##
First, install all of the pre-requisites:

play #2 (all-centos): Install kubernetes on centos nodes	
    tasks:
      centos/common : Update all packages to the latest version	
```
sudo yum -y update
```
      centos/common : Update sysctl	TAGS: []
      centos/common : Get old hostname	TAGS: [init, join]
      centos/common : Change hostname	TAGS: [init, join]
      centos/common : Update /etc/hosts	TAGS: [init, join]
      centos/common : Restart host	TAGS: [init, join]
      centos/common : Wait for host to restart	TAGS: [init, join]
      centos/docker : Install Epel	TAGS: []
      centos/docker : Install packages	TAGS: []
      centos/docker : Start docker service	TAGS: []
      centos/docker : Add users to the docker group	TAGS: []
      centos/docker : Ensure systemd directory for docker service exists	TAGS: []
      centos/docker : Set proxy settings for docker engine	TAGS: []
      centos/cni : Ensure that CNI installation directory exists	TAGS: []
      centos/cni : Download CNI plugins to installation directory	TAGS: []
      copy	TAGS: []
      centos/kubernetes-node : import gpg key	TAGS: []
      centos/kubernetes-node : Make cache	TAGS: []
      centos/kubernetes-node : Install kubernetes packages	TAGS: []
      centos/kubernetes-node : Override cluster DNS IP for kubectl	TAGS: [init, join]
      centos/kubernetes-node : Reload systemd	TAGS: [init, join]
