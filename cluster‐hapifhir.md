# Criando o Cluster EKS

<p>Comando para criação do cluster EKS a partir do Bastion Host</p>

''''

eksctl create cluster --name hapifhir --version 1.28 --region us-east-1 --nodegroup-name workers --node-type t2.micro --nodes 2 --nodes-min 1 --nodes-max 3 --managed

''''


# Referências
[Instalar Kubectl] (https://docs.aws.amazon.com/eks/latest/userguide/install-kubectl.html)

[Instalar Eksctl] (https://eksctl.io/installation/)

[Conversão de Docker-Compose para Kubernetes] (https://kubernetes.io/docs/tasks/configure-pod-container/translate-compose-kubernetes/)