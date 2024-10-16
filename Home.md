<h1 align="center">Smart Health - SHDM</h1>
<p align="center"><i>Repositório da arquitetura dos estudos de caso utilizada na tese de doutorado! </i></p>

# Sobre este projeto

Este é um repositório usado como base para mostrar o passo a passo de construção do ambiente de testes (estudo de caso) referente à arquitetura de saúde inteligente (Smarthealth).

***

## 1 - Tecnologias Utilizadas

### Linguagens
<p display="inline-block">
  <img width="48" src="https://s3.dualstack.us-east-2.amazonaws.com/pythondotorg-assets/media/community/logos/python-logo-only.png" alt="python-logo"/>
  <img width="48" src="https://cdn.iconscout.com/icon/free/png-512/free-nodejs-1-226034.png?f=webp&w=256" alt="nodejs-logo"/>
  <img width="48" src="https://go.dev/blog/go-brand/Go-Logo/PNG/Go-Logo_Aqua.png" alt="go-logo"/>
</p>

### Ferramentas
<p display="inline-block">
  <img width="48" src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/9a/Visual_Studio_Code_1.35_icon.svg/2048px-Visual_Studio_Code_1.35_icon.svg.png" alt="vscode-logo"/>

<img width="48" src="https://e7.pngegg.com/pngimages/223/956/png-clipart-logo-counter-strike-global-offensive-cloud9-north-america-league-of-legends-championship-series-symbol-symbol-miscellaneous-blue.png" alt="cloud9-logo"/>
</p>

                                                                                                  
<!-- ## 2 - Cenário Baseline 

### 2.1 - [Arquitetura Baseline](arquitetura_baseline)

### 2.2 - [VPCs, Subnets e Bastion Host](vpc_subnets_baseline)

### 2.3 - [Camada de Usuários](camada_usuarios_baseline)

### 2.4 - [Camada em Nuvem](camada_nuvem_baseline)
-->

## 2 - Cenário SHDM

### 2.1 - [Arquitetura do Estudo de Caso](arquietura_smarthealth)

### 2.2 - [VPCs, Subnets e Bastion Host](vpc_subnets)

### 2.3 - [Camada de Usuários - Simulador IoT](simulador_iot)

### 2.4 - [Camada de Usuários - Bucket S3, Cloud9 e AWS Lambda](camada_usuarios)

### 2.5 - [Camada em Névoa - Ingestão de Dados, Arquitetura Lambda e AWS Lambda](camada_em_nevoa)

### 2.6 - [Camada em Nuvem - SGBD PostgreSQL (Amazon RDS)](sgbd_postgresql)

### 2.7 - [Camada em Nuvem - Cluster Hapi-Fhir (Amazon EKS)](cluster_hapifhir)

### 2.8 - [Camada em Nuvem - Cluster IPFS (Amazon EKS e Amazon EFS)](cluster_ipfs)

### 2.9 - [Camada em Nuvem - Blockchain Hyperledger Fabric, AWS Lambda e API Gateway](blockchain_hyperledger)

<!-- ### 3.10 - [Camada em Nuvem - SIS Web (Amazon EC2 + Auto Scaling + Load Balancer)](sis_web) -->

### 2.10 - [Codificação](codificacao) 
 * Lambda-Users-S3 (Linguagem: Python)
 * Lambda-Fog-IoT (Linguagem: Python)
 * Lambda-Fog-IPFS (Linguagem: Python)
 * Lambda-Cloud-BC (Linguagem: Node.js)
 * Chaincode SmartHealthCC (Linguagem: Go)

***

# Referências

[AWS] (https://aws.amazon.com)

[Hapi Fhir] (https://hapifhir.io/hapi-fhir/docs/)

[Hapi Fhir - Repositório] (https://github.com/hapifhir/hapi-fhir-jpaserver-starter)

[IPFS] (https://docs.ipfs.tech)

[IPFS Cluster] (https://docs.ipfs.tech)

[Hyperledger Fabric] (https://hyperledger-fabric.readthedocs.io)
