# Criando o Cluster IPFS utilizando EKS

## Comando para criação do cluster EKS a partir do Bastion Host

```
eksctl create cluster --name ipfs-cluster --region us-east-1 --version 1.28 --vpc-public-subnets [subnet1-id],[subnet2-id],[subnet3-id] --node-type t3.medium --nodegroup-name workers --nodes 2 --nodes-min 1 --nodes-max 3 --managed

```
Após a criação das duas stacks no CloudFormation a partir do comando acima, adicione via IAM na ROLE eksctl-ipfs-cluster-nodegroup-work a POLICY AmazonElasticFileSystemFullAccess.

### Habilita a conexão do cluster para o gerenciamento via console
```
aws eks update-kubeconfig --name ipfs-cluster --region us-east-1
```

### Instalando o Helm
- Link: https://docs.aws.amazon.com/eks/latest/userguide/helm.html
```
curl https://raw.githubusercontent.com/helm/helm/master/scripts/get-helm-3 > get_helm.sh && \
chmod 700 get_helm.sh && \
./get_helm.sh
```

### Verifica os status de: nodes, serviço, deployment e pods, respectivamente:
```
kubectl get node -o wide
kubectl get service
kubectl get deployment
kubectl get pod
```

### Verificação de logs dos pods
```
kubectl logs [nome_pod]
```

### Instalando o Load Balancer
Link: https://docs.aws.amazon.com/eks/latest/userguide/aws-load-balancer-controller.html

```
CLUSTER=ipfs-cluster && \
ACCOUNT_ID=$(aws sts get-caller-identity --query "Account" --output text) && \
REGION=$(aws configure get region) && \
curl -O https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.5.4/docs/install/iam_policy.json && \
aws iam create-policy \
--policy-name AWSLoadBalancerControllerIAMPolicy \
--policy-document file://iam_policy.json && \
eksctl utils associate-iam-oidc-provider --region=$REGION --cluster=$CLUSTER --approve && \
eksctl create iamserviceaccount \
--cluster=$CLUSTER \
--namespace=kube-system \
--name=aws-load-balancer-controller \
--role-name "AmazonEKSLoadBalancerControllerRole" \
--attach-policy-arn=arn:aws:iam::$ACCOUNT_ID:policy/AWSLoadBalancerControllerIAMPolicy \
--override-existing-serviceaccounts \
--approve && \
helm repo add eks https://aws.github.io/eks-charts && \
helm repo update && \
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
-n kube-system \
--set clusterName=$CLUSTER \
--set serviceAccount.create=false \
--set serviceAccount.name=aws-load-balancer-controller
```

### Instalando o Amazon EFS Driver 
Link: https://docs.aws.amazon.com/eks/latest/userguide/efs-csi.html

```
ACCOUNT_ID=$(aws sts get-caller-identity --query "Account" --output text) && \
REGION=$(aws configure get region) && \
curl -O https://raw.githubusercontent.com/kubernetes-sigs/aws-efs-csi-driver/master/docs/iam-policy-example.json && \
aws iam create-policy \
--policy-name AmazonEKS_EFS_CSI_Driver_Policy \
--policy-document file://iam-policy-example.json && \
eksctl create iamserviceaccount \
--cluster ipfs-cluster \
--namespace kube-system \
--name efs-csi-controller-sa \
--attach-policy-arn arn:aws:iam::$ACCOUNT_ID:policy/AmazonEKS_EFS_CSI_Driver_Policy \
--approve \
--region $REGION && \
helm repo add aws-efs-csi-driver https://kubernetes-sigs.github.io/aws-efs-csi-driver/ && \
helm repo update && \
helm upgrade -i aws-efs-csi-driver aws-efs-csi-driver/aws-efs-csi-driver \
--namespace kube-system \
--set image.repository=602401143452.dkr.ecr.$REGION.amazonaws.com/eks/aws-efs-csi-driver \
--set controller.serviceAccount.create=false \
--set controller.serviceAccount.name=efs-csi-controller-sa
```

#### Checando se foi inicializado
```
kubectl get pod -n kube-system -l "app.kubernetes.io/name=aws-efs-csi-driver,app.kubernetes.io/instance=aws-efs-csi-driver"
```

### Criando o EFS Filesystem
```
Description: Elastic File System (EFS) of IPFS Cluster

Resources:
  EFSSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      VpcId: !ImportValue VpcId
      GroupDescription: EFS Security Group
      SecurityGroupIngress:
        # Allow access from anywhere
        - CidrIp: 0.0.0.0/0
          IpProtocol: tcp
          FromPort: 0
          ToPort: 65535
        - CidrIp: 0.0.0.0/0
          IpProtocol: udp
          FromPort: 0
          ToPort: 65535  
      Tags:
        - Key: Name
          Value: EFSSecurityGroup
  
  #EFS 1 IPFS
  EFS1IPFS:
    Type: AWS::EFS::FileSystem
    Properties:
      BackupPolicy:
        Status: ENABLED
      PerformanceMode: generalPurpose #maxIO
      Encrypted: true
      LifecyclePolicies:
        - TransitionToIA: AFTER_30_DAYS      
      FileSystemTags:
      - Key: Name
        Value: EFS1IPFS

  EFS1MountTargetAZ1:
    Type: AWS::EFS::MountTarget
    Properties:
      FileSystemId:
        Ref: EFS1IPFS
      SubnetId: !ImportValue PrivSN1Id
      SecurityGroups:
      - Ref: EFSSecurityGroup

  EFS1MountTargetAZ2:
    Type: AWS::EFS::MountTarget
    Properties:
      FileSystemId:
        Ref: EFS1IPFS
      SubnetId: !ImportValue PrivSN2Id
      SecurityGroups:
      - Ref: EFSSecurityGroup

  EFS1MountTargetAZ3:
    Type: AWS::EFS::MountTarget
    Properties:
      FileSystemId:
        Ref: EFS1IPFS
      SubnetId: !ImportValue PrivSN3Id
      SecurityGroups:
      - Ref: EFSSecurityGroup

  #EFS 2 IPFS
  EFS2IPFS:
    Type: AWS::EFS::FileSystem
    Properties:
      BackupPolicy:
        Status: ENABLED
      PerformanceMode: generalPurpose
      Encrypted: true
      LifecyclePolicies:
        - TransitionToIA: AFTER_30_DAYS      
      FileSystemTags:
      - Key: Name
        Value: EFS2IPFS

  EFS2MountTargetAZ1:
    Type: AWS::EFS::MountTarget
    Properties:
      FileSystemId:
        Ref: EFS2IPFS
      SubnetId: !ImportValue PrivSN1Id
      SecurityGroups:
      - Ref: EFSSecurityGroup

  EFS2MountTargetAZ2:
    Type: AWS::EFS::MountTarget
    Properties:
      FileSystemId:
        Ref: EFS2IPFS
      SubnetId: !ImportValue PrivSN2Id
      SecurityGroups:
      - Ref: EFSSecurityGroup

  EFS2MountTargetAZ3:
    Type: AWS::EFS::MountTarget
    Properties:
      FileSystemId:
        Ref: EFS2IPFS
      SubnetId: !ImportValue PrivSN3Id
      SecurityGroups:
      - Ref: EFSSecurityGroup

  #EFS 3 IPFS
  EFS3IPFS:
    Type: AWS::EFS::FileSystem
    Properties:
      BackupPolicy:
        Status: ENABLED
      PerformanceMode: generalPurpose #maxIO
      Encrypted: true
      LifecyclePolicies:
        - TransitionToIA: AFTER_30_DAYS      
      FileSystemTags:
      - Key: Name
        Value: EFS3IPFS

  EFS3MountTargetAZ1:
    Type: AWS::EFS::MountTarget
    Properties:
      FileSystemId:
        Ref: EFS3IPFS
      SubnetId: !ImportValue PrivSN1Id
      SecurityGroups:
      - Ref: EFSSecurityGroup

  EFS3MountTargetAZ2:
    Type: AWS::EFS::MountTarget
    Properties:
      FileSystemId:
        Ref: EFS3IPFS
      SubnetId: !ImportValue PrivSN2Id
      SecurityGroups:
      - Ref: EFSSecurityGroup

  EFS3MountTargetAZ3:
    Type: AWS::EFS::MountTarget
    Properties:
      FileSystemId:
        Ref: EFS3IPFS
      SubnetId: !ImportValue PrivSN3Id
      SecurityGroups:
      - Ref: EFSSecurityGroup

Outputs:
  # EFS 1
  EFS1IPFS:
    Description: Elastic file system 1 IPFS
    Value:
      Ref: EFS1IPFS
    Export:
      Name: EFS1IPFS

  EFS1MountTargetAZ1Id:
    Description: EFS1 mount target Id in availability zone 1.
    Value:
      Ref: EFS1MountTargetAZ1
    Export:
      Name: EFS1MountTargetAZ1Id 

  EFS1MountTargetAZ2Id:
    Description: EFS1 mount target Id in availability zone 2.
    Value:
      Ref: EFS1MountTargetAZ2
    Export:
      Name: EFS1MountTargetAZ2Id  
  
  EFS1MountTargetAZ3Id:
    Description: EFS1 mount target Id in availability zone 3.
    Value:
      Ref: EFS1MountTargetAZ3
    Export:
      Name: EFS1MountTargetAZ3Id
  
  # EFS 2
  EFS2IPFS:
    Description: Elastic file system 2 IPFS
    Value:
      Ref: EFS2IPFS
    Export:
      Name: EFS2IPFS

  EFS2MountTargetAZ1Id:
    Description: EFS2 mount target Id in availability zone 1.
    Value:
      Ref: EFS2MountTargetAZ1
    Export:
      Name: EFS2MountTargetAZ1Id 

  EFS2MountTargetAZ2Id:
    Description: EFS2 mount target Id in availability zone 2.
    Value:
      Ref: EFS2MountTargetAZ2
    Export:
      Name: EFS2MountTargetAZ2Id  
  
  EFS2MountTargetAZ3Id:
    Description: EFS2 mount target Id in availability zone 3.
    Value:
      Ref: EFS2MountTargetAZ3
    Export:
      Name: EFS2MountTargetAZ3Id  

  # EFS 3
  EFS3IPFS:
    Description: Elastic file system 3 IPFS
    Value:
      Ref: EFS3IPFS
    Export:
      Name: EFS3IPFS

  EFS3MountTargetAZ1Id:
    Description: EFS3 mount target Id in availability zone 1.
    Value:
      Ref: EFS3MountTargetAZ1
    Export:
      Name: EFS3MountTargetAZ1Id 

  EFS3MountTargetAZ2Id:
    Description: EFS3 mount target Id in availability zone 2.
    Value:
      Ref: EFS3MountTargetAZ2
    Export:
      Name: EFS3MountTargetAZ2Id  
  
  EFS3MountTargetAZ3Id:
    Description: EFS3 mount target Id in availability zone 3.
    Value:
      Ref: EFS3MountTargetAZ3
    Export:
      Name: EFS3MountTargetAZ3Id
```

### Criando o certificado digital

### Implantando os servidores IPFS

### Implantando o IPFS Cluster

### Testando o Cluster

# Referências
[IPFS Cluster com Kubernetes](https://aws.amazon.com/blogs/database/part-2-ipfs-on-aws-deploy-a-production-ipfs-cluster-on-amazon-eks/)

[Instalar Load Balancer Controller](https://docs.aws.amazon.com/eks/latest/userguide/aws-load-balancer-controller.html)

[Instalar EFS Driver](https://docs.aws.amazon.com/eks/latest/userguide/efs-csi.html)