# Installation on AWS EKS

This guide provides instructions for setting up a Kubernetes cluster on AWS EKS and deploying the Open Telekom Integration Platform.  
Please note that the following instruction relie on defaults and may need to be adjusted to your specific requirements. Especially once you consider a production setup.

## EKS Cluster Setup

1. Follow the [Getting started with AWS EKS guide](https://docs.aws.amazon.com/eks/latest/userguide/getting-started-console.html)

    1.1 We chose to use the AWS Management Console to create the EKS cluster.

    1.2 We chose Kubernetes version 1.29.

    1.3 We chose to create managed nodes (i.e., EC2 instances).

    1.4 We chose to use the default settings for the managed nodes except for the maximum number of nodes which we set to 6.

2. Add Amazon EBS CSI Driver to the EKS cluster if there is no default storage class available which uses the EBS CSI driver.

    2.1 Follow the [Amazon EBS CSI Driver guide](https://docs.aws.amazon.com/eks/latest/userguide/ebs-csi.html)

    2.2 Set up a storage class for the EBS CSI driver.

    ```yaml
    apiVersion: storage.k8s.io/v1
    kind: StorageClass
    metadata:
      name: ebs-sc
    provisioner: ebs.csi.aws.com
    volumeBindingMode: WaitForFirstConsumer
    parameters:
      csi.storage.k8s.io/fstype: xfs
      type: io1
      iopsPerGB: "50"
      encrypted: "true"
    ```

3. Install nginx ingress controller using this [guide](https://kubernetes.github.io/ingress-nginx/deploy/#aws)

4. Install cert-manager using this [guide](https://cert-manager.io/docs/tutorials/acme/nginx-ingress/)

5. Install the Open Telekom Integration Platform using the following steps.
