# Criando a Blockchain

### Criar Private Blockchain (HyperLedger) via Console Web
### Criar VM BCHost1 
### Seguir link para instalação client BC:
- https://docs.aws.amazon.com/managed-blockchain/latest/hyperledger-fabric-dev/get-started-create-client.html
- Enroll Member Admin 
-- Quando registrar o usuário admin utilizar o comando sem variáveis
```
fabric-ca-client enroll \
-u 'https://admin:senha@ca.m-yumwzw4djngv5k2mj6ppuunb7y.n-5ldyibq45vhapchemzvkilage4.managedblockchain.us-east-1.amazonaws.com:30002' \
--tls.certfiles /home/ec2-user/managedblockchain-tls-chain.pem -M /home/ec2-user/admin-msp
```
------------------------------

## Criar uma VM no EC2 através do Cloudformation:

1. (Arquivo: [shdm-item16-ec2-bc](https://github.com/rafaelglima/smarthealth/blob/main/cloudformation-shdm/shdm-item16-ec2-bc.yaml)) 

## Instalar os recursos na VM: Go, Nodejs, Npm e Docker (permissão)
```
wget https://go.dev/dl/go1.21.6.linux-amd64.tar.gz
sudo tar -xvf go1.21.6.linux-amd64.tar.gz 
sudo chown -R ubuntu.ubuntu go
export GOPATH=$HOME/go
export PATH=$PATH:$GOPATH/bin
sudo apt -y install nodejs
sudo apt -y install npm
node -v
npm -v
sudo usermod -aG docker $USER
sudo reboot
```

## Instalando o fabric (ex.: versão 2.4.9):
```
curl -sSL https://bit.ly/2ysbOFE | sudo bash -s -- 2.4.9 1.5.5
sudo chown -R ubuntu.ubuntu fabric-samples
```

## Criar o chaincode smarthealth na pasta:
```
 ˜/fabric-samples/chaincode/smarthealth/go
```

### Código em Go do chaincode (smarthealth.go):
1. (Arquivo: [smarthealth.go](https://github.com/rafaelglima/smarthealth/blob/main/chaincode/smarthealth.go)) 

### Dentro da pasta do chaincode executar:
```
GO111MODULE=on go mod vendor
```

<!--
## Dentro da pasta test-network executar:
```
export PATH=${PWD}/../bin:$PATH
export FABRIC_CFG_PATH=$PWD/../config/
peer version
```

## Subindo a rede blockchain de teste:
```
./network.sh up createChannel -ca -c channelsh -s couchdb
```

## Instalando o chaincode:
```
./network.sh deployCC -c channelsh -ccn smarthealthcc -ccp ../chaincode/smarthealth/go -ccv 1 -ccl go
```

## Variáveis de ambiente necessárias para manipular Org1 e Org2:
```
# ORG1
export CORE_PEER_TLS_ENABLED=true
export CORE_PEER_TLS_CLIENTAUTHREQUIRED=false
export CORE_PEER_LOCALMSPID="Org1MSP"
export CORE_PEER_TLS_ROOTCERT_FILE=${PWD}/organizations/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt
export CORE_PEER_MSPCONFIGPATH=${PWD}/organizations/peerOrganizations/org1.example.com/users/Admin@org1.example.com/msp
export CORE_PEER_ADDRESS=localhost:7051

# ORG2
export CORE_PEER_TLS_ENABLED=true
export CORE_PEER_LOCALMSPID="Org2MSP"
export CORE_PEER_TLS_ROOTCERT_FILE=${PWD}/organizations/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt
export CORE_PEER_MSPCONFIGPATH=${PWD}/organizations/peerOrganizations/org2.example.com/users/Admin@org2.example.com/msp
export CORE_PEER_ADDRESS=localhost:9051
```

## Iniciando o Ledger:
```
peer chaincode invoke -o localhost:7050 --ordererTLSHostnameOverride orderer.example.com --tls --cafile "${PWD}/organizations/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem" -C channelsh -n smarthealthcc --peerAddresses localhost:7051 --tlsRootCertFiles "${PWD}/organizations/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt" --peerAddresses localhost:9051 --tlsRootCertFiles "${PWD}/organizations/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt" -c '{"function":"InitLedger","Args":[]}'
```

## Executando query de consulta:
```
peer chaincode query -C channelsh -n smarthealthcc -c '{"Args":["QueryAllSensorMeasurements"]}'
```

## Invocação uma função:
```
peer chaincode invoke -o localhost:7050 --ordererTLSHostnameOverride orderer.example.com --tls --cafile "${PWD}/organizations/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem" -C channelsh -n smarthealthcc --peerAddresses localhost:7051 --tlsRootCertFiles "${PWD}/organizations/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt" --peerAddresses localhost:9051 --tlsRootCertFiles "${PWD}/organizations/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt" -c '{"function":"CreateSensorMeasurement","Args":["1","2", "3", "4", "5", "6", "7"]}'
```

->>

## Criando a função lambda (api em nodejs) referente ao recebimento de informações da Camada em Névoa e para invocação do Chaincode

Observações:
* Instalar antes o nvm (https://github.com/nvm-sh/nvm)
```
wget -qO- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash

export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # This loads nvm
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"
```
* Instalar e usar via NVM o node 18.2.20
```
nvm ls-remote
nvm install 18.20.3
nvm use 18.20.3
node --version
```
### Criando a função lambda
```
mkdir lambda-cloud-bc
cd lambda-cloud-bc
npm -g install serverless@3
serverless create --template aws-nodejs --path .
serverless deploy -v
```

### Criando as Layers para adicionar à Função Lambda 

Observações: 
* Devido ao tamanho das bibliotecas foi necessário dividir em duas layers as bibliotecas.
* Ao compactar a pasta node_modules precisar estar dentro de uma pasta chamada nodejs
* As bibliotecas necessárias instaladas via npm install são: express, body-parser, @grpc/grpc-js, serverless, serverless-http, fs, path, fabric-network, fabric-ca-client
* Foi preciso habilitar na VpcSH da camada em nuvem "Enable DNS resolution" e "Enable DNS hostnames"
```
[separe as bibliotecas da pasta nodejs em duas pastas nodejs]
zip -r l1-cloud-bc.zip nodejs
zip -r l2-cloud-bc.zip nodejs
aws lambda publish-layer-version --layer-name l1-cloud-bc --zip-file fileb://l1-cloud-bc.zip --compatible-runtimes nodejs18.x --region us-east-1
aws lambda publish-layer-version --layer-name l2-cloud-bc --zip-file fileb://l2-cloud-bc.zip --compatible-runtimes nodejs18.x --region us-east-1

```

### Adicionar na role da lambda criada uma Policy para permitir a mudança de VPC da função lambda e também criar a Role que permite a Lambda realizar ações na Blockchain 

* Lembrar de aumentar o timeout da Função Lambda em suas configurações
* Após implantar a função deve-se alterar a VPC dela para a VPC que criamos na Camada em Nuvem (10.20.0.16/0)

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeNetworkInterfaces",
        "ec2:CreateNetworkInterface",
        "ec2:DeleteNetworkInterface",
        "ec2:DescribeInstances",
        "ec2:AttachNetworkInterface"
      ],
      "Resource": "*"
    }
  ]
}
```

# Referências
[Passo Preparar Blockchain no Amazon] (https://docs.aws.amazon.com/ja_jp/managed-blockchain/latest/hyperledger-fabric-dev/managed-blockchain-get-started-tutorial.html)

[Role IAM para Cliente Hyperledger] (https://docs.aws.amazon.com/ja_jp/managed-blockchain/latest/hyperledger-fabric-dev/security_iam_hyperledger_ec2_client.html)

[Exemplo de aplicação JS para Blockchain] (https://github.com/hyperledger/fabric-samples/blob/release-2.2/asset-transfer-basic/application-javascript/app.js)

[Exemplo de template do Connection Profile] (https://github.com/aws-samples/amb-hf-workshop-supplychain-app/blob/main/lib/lambda/connection-profile-template.json)

[Usando a rede test_network (Caso não utilize a Amazon Managed Blockchain)] (https://hyperledger-fabric.readthedocs.io/en/latest/test_network.html)

[Lambda Limits (Cinco Layers/Tamanho Lambda)] (https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html)