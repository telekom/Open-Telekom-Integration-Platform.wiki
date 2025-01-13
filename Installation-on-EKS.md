# Installation on AWS EKS

This guide provides instructions for setting up a Kubernetes cluster on AWS EKS and deploying the Open Telekom
Integration Platform.  
Please note that the following instructions rely on defaults and may need to be adjusted to your specific requirements.
Especially once you consider a production setup.

## VPC Setup

1. Create a VPC with at least two subnets in different availability zones.
2. Create a NAT gateway in each subnet.
3. Associate the route tables of the subnets with the NAT gateways.

![VPC setup](img/o28m_vpc_setup.svg)

## EKS Cluster Setup

Follow the [Getting started with AWS EKS - EKS Auto Mode guide](https://docs.aws.amazon.com/eks/latest/userguide/automode-get-started-console.html)

1. We chose to use the AWS Management Console to create the EKS cluster.
2. We chose to use the Quick configuration with EKS Auto Mode.
3. We chose `o28m` as the cluster name.
4. We chose Kubernetes version 1.31.
5. We chose to create a recommended Cluster IAM role.
6. We chose to create a recommended Node IAM role.
7. We associated the VPC we created earlier with the EKS cluster.
8. We placed the EKS cluster in the private subnets.
9. Wait for the EKS cluster to be created.
10. The setup will create a `system` node group with two nodes and a scaled-down `general-purpose` node group.
11. We chose to use the default settings for the node groups.

## Cluster Configuration

Connect to the cluster by following this [guide](https://docs.aws.amazon.com/eks/latest/userguide/create-kubeconfig.html#create-kubeconfig-automatically).

### Add-ons

The following add-ons are required (all are already included out of the box if [using EKS Auto Mode](https://docs.aws.amazon.com/eks/latest/userguide/eks-add-ons.html#addon-consider-auto)):

- kube-proxy
- CoreDNS
- Amazon EBS CSI Driver
- Amazon VPC CNI

### Storage Class

Follow the [AWS EKS Auto Mode Create Storage Class guide](https://docs.aws.amazon.com/eks/latest/userguide/create-storage-class.html).

1. We chose to use the following storage class:
    ```yaml
    apiVersion: storage.k8s.io/v1
    kind: StorageClass
    metadata:
      name: auto-ebs-sc
      annotations:
        storageclass.kubernetes.io/is-default-class: "true"
    provisioner: ebs.csi.eks.amazonaws.com
    volumeBindingMode: WaitForFirstConsumer
    parameters:
      type: gp3
      encrypted: "true"
    ```

### Ingress Class

Follow the [AWS EKS Auto Mode Create Ingress Class guide](https://docs.aws.amazon.com/eks/latest/userguide/auto-configure-alb.html).

1. We chose the following `IngressClassParams`:
   ```yaml
   apiVersion: eks.amazonaws.com/v1
   kind: IngressClassParams
   metadata:
     name: alb
   spec:
     scheme: internet-facing
   ```
2. We chose the following `IngressClass`:
   ```yaml
   apiVersion: networking.k8s.io/v1
   kind: IngressClass
   metadata:
    name: alb
    annotations:
    # Use this annotation to set an IngressClass as Default
    # If an Ingress doesn't specify a class, it will use the Default
      ingressclass.kubernetes.io/is-default-class: "true"
   spec:
   # Configures the IngressClass to use EKS Auto Mode
    controller: eks.amazonaws.com/alb
    parameters:
      apiGroup: eks.amazonaws.com
      kind: IngressClassParams
      # Use the name of the IngressClassParams set in the previous step
      name: alb
   ```

3. We tagged all **public** subnets with the following tags:
   - `kubernetes.io/cluster/o28m` with the value `shared`
   - `kubernetes.io/role/elb` with the value `1`

4. To test the setup we created an `httpbin`-based deployment and example `Ingress` resource:
   ```yaml
   apiVersion: apps/v1
   kind: Deployment
   metadata:
      name: httpbin-deployment
      labels:
         app: httpbin
   spec:
      replicas: 1
      selector:
         matchLabels:
            app: httpbin
      template:
         metadata:
            labels:
               app: httpbin
         spec:
            containers:
               - name: httpbin
                 image: kennethreitz/httpbin
                 ports:
                    - containerPort: 80
   
   ---
   
   apiVersion: v1
   kind: Service
   metadata:
      name: httpbin-service
      labels:
         app: httpbin
   spec:
      selector:
         app: httpbin
      ports:
         - protocol: TCP
           port: 80
           targetPort: 80
      type: ClusterIP
   
   ---
   
   apiVersion: networking.k8s.io/v1
   kind: Ingress
   metadata:
      name: test-ingress
   spec:
      ingressClassName: alb
      rules:
         - http:
              paths:
                 - path: /*
                   pathType: ImplementationSpecific
                   backend:
                      service:
                         name: httpbin-service
                         port:
                            number: 80
   ```

5. Verify the setup by accessing the `httpbin` service using the ALB DNS name:
   ```bash
   curl -v http://<ALB-DNS-NAME>/get
   ```

### SSL Certificate Management

Install cert-manager using this [guide](https://cert-manager.io/docs/tutorials/acme/nginx-ingress/)


## Open Telekom Integration Platform Installation
Install the Open Telekom Integration Platform using the following steps.
