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
Script utilizando CloudFormation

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
Certificado digital criado a partir do script do CloudFormation do passo a seguir (Cognito)

### Implantando o Cognito
```
Description: Cognito IPFS

Parameters:
  AuthName:
    Type: String
    Description: Unique Auth Name for Cognito Resources
    Default: "ipfs"
  DomainName:
    Type: String
    Description: Domain Name
    Default: "ipfs-gateway.fhircloud.com.br"

Resources:

  Certificate: 
    Type: "AWS::CertificateManager::Certificate"
    Properties: 
      DomainName: !Ref DomainName
      ValidationMethod: DNS
      KeyAlgorithm: EC_prime256v1
      CertificateTransparencyLoggingPreference: DISABLED

  UserPool:
    Type: "AWS::Cognito::UserPool"
    Properties:
      UserPoolName: !Sub ${AuthName}-user-pool

  UserPoolDomain: 
    Type: AWS::Cognito::UserPoolDomain 
    Properties:
      UserPoolId: !Ref UserPool 
      Domain: !Ref "AWS::AccountId" 

  # Creates a User Pool Client to be used by the identity pool
  UserPoolClient:
    Type: "AWS::Cognito::UserPoolClient"
    Properties:
      ClientName: !Sub ${AuthName}-client
      GenerateSecret: true
      ExplicitAuthFlows:
        - ALLOW_USER_PASSWORD_AUTH
        - ALLOW_REFRESH_TOKEN_AUTH
      AllowedOAuthFlowsUserPoolClient: true
      AllowedOAuthFlows: 
        - code
      AllowedOAuthScopes: 
        - openid
      SupportedIdentityProviders: 
        - COGNITO
      UserPoolId: !Ref UserPool
      CallbackURLs: 
        - !Sub
          - 'https://${Domain}/oauth2/idpresponse'
          - Domain: !Ref DomainName
  EIP1:
    Type: AWS::EC2::EIP
    Properties:
      Tags:
        - Key: Name
          Value: IPFSEIP1
  EIP2:
    Type: AWS::EC2::EIP
    Properties:
      Tags:
        - Key: Name
          Value: IPFSEIP2
  EIP3:
    Type: AWS::EC2::EIP
    Properties:
      Tags:
        - Key: Name
          Value: IPFSEIP3

Outputs:
  UserPoolId:
    Value: !Ref UserPool
    Export:
      Name: UserPoolId
  UserPoolClientId:
    Value: !Ref UserPoolClient
    Export:
      Name: UserPoolClientId
  CertificateARN:
    Value: !Ref Certificate
    Export:
      Name: CertificateARN      

```
#### Criando usuário do Cognito:
```
USER_POOL_ID=$(aws cognito-idp list-user-pools --max-results 10 --query 'UserPools[?Name == `ipfs-user-pool`].Id' --output text) 
aws cognito-idp admin-create-user --user-pool-id $USER_POOL_ID --username testuser --temporary-password testUser@123
```

#### Substituir o CERTIFICATE_ARN do Certificado pelo valor gerado no Output do Stack do script do CloudFormation acima
```
CERTIFICATE_ARN="arn:aws:acm:us-east-1:918950227115:certificate/1d98f4fc-663b-4dda-93dc-c56e442a7712" && \
COGNITO_DOMAIN=918950227115.auth.us-east-1.amazoncognito.com && \
ACCOUNT_ID=$(aws sts get-caller-identity --query "Account" --output text) && \
REGION=$(aws configure get region) && \
AZ_1=${REGION}a && \
AZ_2=${REGION}b && \
AZ_3=${REGION}c && \
EIP_1=$(aws ec2 describe-addresses --filters Name=tag:Name,Values=IPFSEIP1 --query Addresses[0].PublicIp --output text) && \
EIP_2=$(aws ec2 describe-addresses --filters Name=tag:Name,Values=IPFSEIP2 --query Addresses[0].PublicIp --output text) && \
EIP_3=$(aws ec2 describe-addresses --filters Name=tag:Name,Values=IPFSEIP3 --query Addresses[0].PublicIp --output text) && \
EIP_ALLOC_1=$(aws ec2 describe-addresses --filters Name=tag:Name,Values=IPFSEIP1 --query Addresses[0].AllocationId --output text) && \
EIP_ALLOC_2=$(aws ec2 describe-addresses --filters Name=tag:Name,Values=IPFSEIP2 --query Addresses[0].AllocationId --output text) && \
EIP_ALLOC_3=$(aws ec2 describe-addresses --filters Name=tag:Name,Values=IPFSEIP3 --query Addresses[0].AllocationId --output text) && \
USER_POOL_ID=$(aws cognito-idp list-user-pools --max-results 10 --query 'UserPools[?Name == `ipfs-user-pool`].Id' --output text) && \
USER_POOL_ARN=arn:aws:cognito-idp:$REGION:$ACCOUNT_ID:userpool/$USER_POOL_ID && \
USER_POOL_CLIENT_ID=$(aws cognito-idp list-user-pool-clients --user-pool-id $USER_POOL_ID --query 'UserPoolClients[0].ClientId' --output text) && \
FSID_1=$(aws efs describe-file-systems --query 'FileSystems[?Tags[?Key == `Name`&& Value == `EFS1IPFS`]] | [0].FileSystemId' --output text) && \
FSID_2=$(aws efs describe-file-systems --query 'FileSystems[?Tags[?Key == `Name`&& Value == `EFS2IPFS`]] | [0].FileSystemId' --output text) && \
FSID_3=$(aws efs describe-file-systems --query 'FileSystems[?Tags[?Key == `Name`&& Value == `EFS3IPFS`]] | [0].FileSystemId' --output text)
```

### Implantando os servidores IPFS

#### Preparando os Manifests
```
# efs-storageclass.yaml manifest
wget https://aws-blogs-artifacts-public.s3.amazonaws.com/artifacts/DBBLOG-3086/manifest/efs-storageclass_template.yaml && \
cat efs-storageclass_template.yaml | \
sed -e s/FSID_1/$FSID_1/ | \
sed -e s/FSID_2/$FSID_2/ | \
sed -e s/FSID_3/$FSID_3/ \
> efs-storageclass.yaml

# Prepare ipfs.yaml manifest
wget https://aws-blogs-artifacts-public.s3.amazonaws.com/artifacts/DBBLOG-3086/manifest/ipfs_template.yaml && \
cat ipfs_template.yaml | \
sed -e s#AZ_1#$AZ_1# | \
sed -e s#AZ_2#$AZ_2# | \
sed -e s#AZ_3#$AZ_3# | \
sed -e s#EIP_1#$EIP_1# | \
sed -e s#EIP_2#$EIP_2# | \
sed -e s#EIP_3#$EIP_3# | \
sed -e s#EIP_ALLOC_1#$EIP_ALLOC_1# | \
sed -e s#EIP_ALLOC_2#$EIP_ALLOC_2# | \
sed -e s#EIP_ALLOC_3#$EIP_ALLOC_3# | \
sed -e s#USER_POOL_ARN#$USER_POOL_ARN# | \
sed -e s#USER_POOL_CLIENT_ID#$USER_POOL_CLIENT_ID# | \
sed -e s#COGNITO_DOMAIN#$COGNITO_DOMAIN# | \
sed -e s#CERTIFICATE_ARN#$CERTIFICATE_ARN# \
> ipfs.yaml

# Prepare ipfs-cluster.yaml manifest
wget https://aws-blogs-artifacts-public.s3.amazonaws.com/artifacts/DBBLOG-3086/manifest/ipfs-cluster_template.yaml && \
cat ipfs-cluster_template.yaml | \
sed -e s/AZ_1/$AZ_1/ | \
sed -e s/AZ_2/$AZ_2/ | \
sed -e s/AZ_3/$AZ_3/ \
> ipfs-cluster.yaml
```

#### Criando um EFS Storage Class
```
kubectl create -f efs-storageclass.yaml
```
#### Criando o Configmap e Volumes Persistentes
O arquivo ipfs-pvc foi adaptado para três volumes.
Link: https://aws-blogs-artifacts-public.s3.amazonaws.com/artifacts/DBBLOG-3086/manifest/ipfs-pvc.yaml
```
wget https://aws-blogs-artifacts-public.s3.amazonaws.com/artifacts/DBBLOG-3086/configmap/001-update-config.sh && \
mkdir -p configmap/container-init.d/ && \
mv 001-update-config.sh configmap/container-init.d/ && \
kubectl create configmap ipfs-config-script --from-file=configmap/container-init.d/ && \
kubectl create -f ipfs-pvc.yaml && \
kubectl create -f ipfs.yaml
```

### Implantando o IPFS Cluster
```
wget https://dist.ipfs.tech/ipfs-cluster-service/v1.0.7/ipfs-cluster-service_v1.0.7_linux-amd64.tar.gz && \
tar xzf ipfs-cluster-service_v1.0.7_linux-amd64.tar.gz
```

#### Gerando as configurações e atualizando os services.json
```
# Generate config
./ipfs-cluster-service/ipfs-cluster-service init --consensus crdt && \
mv /home/ec2-user/.ipfs-cluster ./config-peer-1 && \
./ipfs-cluster-service/ipfs-cluster-service init --consensus crdt && \
mv /home/ec2-user/.ipfs-cluster ./config-peer-2 && \
cp config-peer-1/service.json config-peer-2/ && \
./ipfs-cluster-service/ipfs-cluster-service init --consensus crdt && \
mv /home/ec2-user/.ipfs-cluster ./config-peer-3 && \
cp config-peer-1/service.json config-peer-3/ && \
PEER1_ID=$(cat config-peer-1/identity.json | jq -r '.id') && \
PEER2_ID=$(cat config-peer-2/identity.json | jq -r '.id') && \
PEER3_ID=$(cat config-peer-3/identity.json | jq -r '.id') && \
echo /dns4/ipfs-cluster-peer-1/tcp/9096/p2p/$PEER1_ID >> config-peer-2/peerstore && \
echo /dns4/ipfs-cluster-peer-2/tcp/9096/p2p/$PEER2_ID >> config-peer-1/peerstore && \
echo /dns4/ipfs-cluster-peer-3/tcp/9096/p2p/$PEER3_ID >> config-peer-3/peerstore

# Update the services.json files
cat config-peer-1/service.json | \
jq '.cluster.peername = "peer-1"' | \
jq '.api.restapi.http_listen_multiaddress = "/ip4/0.0.0.0/tcp/9094"' | \
jq '.ipfs_connector.ipfshttp.node_multiaddress = "/dns4/ipfs-rpc-api-peer-1/tcp/5001"' \
> config-peer-1/service.json.new && mv config-peer-1/service.json.new config-peer-1/service.json && \
cat config-peer-2/service.json | \
jq '.cluster.peername = "peer-2"' | \
jq '.api.restapi.http_listen_multiaddress = "/ip4/0.0.0.0/tcp/9094"' | \
jq '.ipfs_connector.ipfshttp.node_multiaddress = "/dns4/ipfs-rpc-api-peer-2/tcp/5001"' \
> config-peer-2/service.json.new && mv config-peer-2/service.json.new config-peer-2/service.json && \
cat config-peer-3/service.json | \
jq '.cluster.peername = "peer-3"' | \
jq '.api.restapi.http_listen_multiaddress = "/ip4/0.0.0.0/tcp/9094"' | \
jq '.ipfs_connector.ipfshttp.node_multiaddress = "/dns4/ipfs-rpc-api-peer-3/tcp/5001"' \
> config-peer-3/service.json.new && mv config-peer-3/service.json.new config-peer-3/service.json
```

#### Criando os configmaps
```
kubectl create configmap ipfs-cluster-config-peer-1 --from-file=config-peer-1/ && \
kubectl create configmap ipfs-cluster-config-peer-2 --from-file=config-peer-2/ && \
kubectl create configmap ipfs-cluster-config-peer-3 --from-file=config-peer-3/
```

#### Criando o ipfs-cluster
O arquivos ipfs-cluster-pvc foi adaptado para três peers
Link: https://aws-blogs-artifacts-public.s3.amazonaws.com/artifacts/DBBLOG-3086/manifest/ipfs-cluster-pvc.yaml
```
kubectl create -f ipfs-cluster-pvc.yaml && \
kubectl create -f ipfs-cluster.yaml
```

### Testando o Cluster

#### Download do binário do ipfs-cluster-ctl
```
wget https://dist.ipfs.tech/ipfs-cluster-ctl/v1.0.7/ipfs-cluster-ctl_v1.0.7_linux-amd64.tar.gz && \
tar xzf ipfs-cluster-ctl_v1.0.7_linux-amd64.tar.gz
```
#### Validando sua conexão com o cluster
```
IPFS_CLUSTER_NLB=$(kubectl get service/ipfs-cluster-api -o jsonpath='{.status.loadBalancer.ingress[0].hostname}') && \
./ipfs-cluster-ctl/ipfs-cluster-ctl --host /dns4/$IPFS_CLUSTER_NLB/tcp/9094 id
```
#### Pinando um arquivo:
```
curl -o aws.png https://a0.awsstatic.com/libra-css/images/logos/aws_logo_smile_179x109.png && \
./ipfs-cluster-ctl/ipfs-cluster-ctl --host /dns4/$IPFS_CLUSTER_NLB/tcp/9094 add aws.png && \
./ipfs-cluster-ctl/ipfs-cluster-ctl --host /dns4/$IPFS_CLUSTER_NLB/tcp/9094 pin ls
```
Observação:# Lembrar de atualizar o CNAME do ipfs-gateway no DNS para o endereço que está no kubectl get ingress (ipfsgate) para que a autenticação do cognito redirecione adequadamente. Ai pode acessar https://ipfs-gateway.fhircloud.com.br e ele redireciona pro Cognito Domain pra autenticar. E ai depois deve-se digitar o endereço completo do hash de um arquivo ipfs. https://ipfs-gateway.fhircloud.com.br/ipfs/CID

# Referências
[IPFS Cluster com Kubernetes](https://aws.amazon.com/blogs/database/part-2-ipfs-on-aws-deploy-a-production-ipfs-cluster-on-amazon-eks/)

[Instalar Load Balancer Controller](https://docs.aws.amazon.com/eks/latest/userguide/aws-load-balancer-controller.html)

[Instalar EFS Driver](https://docs.aws.amazon.com/eks/latest/userguide/efs-csi.html)