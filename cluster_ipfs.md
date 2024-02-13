# Criando o Cluster IPFS utilizando EKS

## Comando para criação do cluster EKS a partir do Bastion Host

```
eksctl create cluster --name ipfs-cluster --region us-east-1 --version 1.28 --vpc-public-subnets [subnet1-id],[subnet2-id],[subnet3-id] --node-type t3.medium --nodegroup-name workers --nodes 2 --nodes-min 1 --nodes-max 3 --managed

```
### Habilita a conexão do cluster para o gerenciamento via console
```
aws eks update-kubeconfig --name ipfs-cluster --region us-east-1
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

### Instalando o Amazon EFS Driver 

### Criando o EFS Filesystem

### Criando o certificado digital

### Implantando os servidores IPFS

### Implantando o IPFS Cluster

### Testando o Cluster

# Referências
[IPFS Cluster com Kubernetes](https://aws.amazon.com/blogs/database/part-2-ipfs-on-aws-deploy-a-production-ipfs-cluster-on-amazon-eks/)

[Instalar Load Balancer Controller](https://docs.aws.amazon.com/eks/latest/userguide/aws-load-balancer-controller.html)

[Instalar EFS Driver](https://docs.aws.amazon.com/eks/latest/userguide/efs-csi.html)