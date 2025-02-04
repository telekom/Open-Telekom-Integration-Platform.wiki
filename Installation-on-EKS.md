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

### Access

#### CloudShell

Connect to the cluster by following this [guide](https://docs.aws.amazon.com/eks/latest/userguide/create-kubeconfig.html#create-kubeconfig-automatically).

#### Local Shell
1. Create an IAM user with the necessary permission policy. This is an example policy for simplicity. Adjust this according to your **productive** requirements:
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
      {
        "Effect": "Allow",
        "Action": "eks:*",
        "Resource": "*"
      }
     ]
   }
   ```
2. Generate an access key and secret key for the user.
3. Add this user to the EKS IAM access entry in the AWS Management Console. We chose to use the type `Standard`.
4. Add an access policy to the EKS IAM access entry. For simplicity, we chose to use the `AmazonEKSClusterAdminPolicy` policy. Adjust this according to your **productive** requirements.
5. Install the AWS CLI and configure it with the access key and secret key.
6. Follow this [guide](https://docs.aws.amazon.com/eks/latest/userguide/create-kubeconfig.html#create-kubeconfig-automatically) to configure `kubectl` to access the EKS cluster.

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


1. Request a certificate from ACM for the domain you want to use. We chose a wildcard certificate to use at `IngressClass`-level.

2. We chose the following `IngressClassParams`:
   ```yaml
   apiVersion: eks.amazonaws.com/v1
   kind: IngressClassParams
   metadata:
     name: alb
   spec:
     scheme: internet-facing
     sslPolicy: ELBSecurityPolicy-TLS13-1-2-Res-2021-06
     certificateArn: arn:aws:acm:{Region}:{Account}:certificate/{Certificate}
   ```

3. We chose the following `IngressClass`:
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

4. We tagged all **public** subnets with the following tags:
   - `kubernetes.io/cluster/o28m` with the value `shared`
   - `kubernetes.io/role/elb` with the value `1`

5. We created a Network Load Balancer (NLB) with the following settings:
   - Scheme: internet-facing
   - VPC: the VPC we created earlier
   - Subnets: the **public** subnets
   - Security groups: a new one allowing for external traffic on port 443

6. We created a Security Group for the ingress ALBs with the following settings:
   - Inbound rules:
     - Type: HTTPS
     - Source: the previously created NLB's security group
     - Port: 443


#### Verify the setup

1. To test the setup we created an `httpbin`-based deployment and example `Ingress` resource:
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
     namespace: default
     annotations:
       alb.ingress.kubernetes.io/load-balancer-name: public-services
       alb.ingress.kubernetes.io/group.name: public-services
       alb.ingress.kubernetes.io/listen-ports: '[{"HTTPS":443}]'
       alb.ingress.kubernetes.io/security-groups: sg-{ALBSecurityGroup}, sg-{ClusterSecurityGroup}
   spec:
     ingressClassName: alb
     rules:
     - host: httpbin.your-hostname
       http:
         paths:
         - path: /
           pathType: ImplementationSpecific
           backend:
             service:
               name: httpbin-service
               port:
                 number: 80
     ```
2. Your setup should look like this:
    ![NLB_ALB setup](img/o28m_nlb_alb_setup.svg)

3. Register the Ingress DNS name in Route 53 with a CNAME record pointing to the NLB DNS name.

4. Register the ALB within the target group of the NLB.

5. Verify the setup by accessing the `httpbin` service using the Ingress DNS name:
   ```bash
   curl -v https://httpbin.<your-hostname>/get
   ```


## Open Telekom Integration Platform Installation
Install the Open Telekom Integration Platform using the following steps.
