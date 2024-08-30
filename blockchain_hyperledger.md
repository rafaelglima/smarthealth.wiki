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
```
Description: Instancia EC2 para BC Hyperledger Fabric

Resources:
  # Security Group 
  InstanceSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Enable SSH access via port 22 and 80 and AllPortsTCP
      VpcId: !ImportValue 'VpcId'
      SecurityGroupIngress:
      - IpProtocol: tcp
        FromPort: 22
        ToPort: 22
        CidrIp: "0.0.0.0/0"
      - IpProtocol: tcp
        FromPort: 80
        ToPort: 80
        CidrIp: "0.0.0.0/0"
      - IpProtocol: tcp
        FromPort: 0
        ToPort: 65535
        CidrIp: "0.0.0.0/0"

  EC2Instance: 
    Type: AWS::EC2::Instance
    Properties:
      InstanceType: "t2.small"
      ImageId: "ami-0c7217cdde317cfec"
      Tags:
        - Key: Name
          Value: BCHost1
      KeyName: "ec2ufsc1"
      BlockDeviceMappings: 
      - DeviceName: "/dev/sda1" #/dev/sdm
        Ebs: 
          VolumeType: "gp2"
          DeleteOnTermination: "true"
          VolumeSize: 30
      NetworkInterfaces: 
        - AssociatePublicIpAddress: "true"
          DeviceIndex: "0"
          GroupSet: 
            - !GetAtt "InstanceSecurityGroup.GroupId"
          SubnetId: !ImportValue "PrivSN1Id"
      UserData:
        Fn::Base64:
          !Sub |
            #!/bin/bash
            apt-get update
            apt-get -y install curl
            apt-get -y install docker-compose
            apt-get -y install docker
            apt-get -y install jq
            apt-get -y install mc
  EIP:
      Type: AWS::EC2::EIP
      Properties:
        InstanceId: !Ref EC2Instance
        Domain: !ImportValue 'VpcId'
        Tags:
          - Key: Name
            Value: BC1EIP
Outputs:
  PublicBCIP:
    Description: Public IP da instancia EC2 BC
    Value: !GetAtt [EC2Instance, PublicIp]
    Export:
        Name: PublicBCIP
  SGBCId:
    Description: Id do SG da instancia EC2
    Value: !GetAtt "InstanceSecurityGroup.GroupId"
    Export:
        Name: SGBCId     
```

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
```go
/*
SPDX-License-Identifier: Apache-2.0
*/

package main

import (
	"encoding/json"
	"fmt"
	"strconv"

	"github.com/hyperledger/fabric-contract-api-go/contractapi"
)

// SmartContract provides functions for managing a car
type SmartContract struct {
	contractapi.Contract
}

type SensorMeasurement struct {
	DeviceId   string `json:"deviceId"`
	PatientId  string `json:"patientId"`
	Unit	   string `json:unit`
	Value1 	   string `json:"value1"`
	Value2	   string `json:"value2"`
	Timestamp  string `json:"timestamp"`
}

type File struct {
	Hash   	  string `json:"hash"`
	FileName  string `json:"fileName"`
	FileType  string `json:"fileType"`
	Timestamp string `json:"timestamp"`
}

// QueryResult structure used for handling result of query
type QueryResult struct {
	Key    string `json:"Key"`
	Record *SensorMeasurement
}

type QueryResult2 struct {
	Key    string `json:"Key"`
	Record *File
}

// InitLedger adds a base set of cars to the ledger
func (s *SmartContract) InitLedger(ctx contractapi.TransactionContextInterface) error {
	measurements := []SensorMeasurement{
		SensorMeasurement{DeviceId: "", PatientId: "", Unit: "", Value1: "", Value2: "", Timestamp: ""},
	}

	files := []File{
		File{Hash: "", FileName: "", FileType: "", Timestamp: ""},
	}

	for i, measurement := range measurements {
		measurementAsBytes, _ := json.Marshal(measurement)
		err := ctx.GetStub().PutState("MEASUREMENT"+strconv.Itoa(i), measurementAsBytes)

		if err != nil {
			return fmt.Errorf("Failed to put sensorMeasurement to world state. %s", err.Error())
		}
	}

	for i, file := range files {
		fileAsBytes, _ := json.Marshal(file)
		err := ctx.GetStub().PutState("FILE"+strconv.Itoa(i), fileAsBytes)

		if err != nil {
			return fmt.Errorf("Failed to put file to world state. %s", err.Error())
		}
	}

	return nil
}

// CreateCar adds a new car to the world state with given details
func (s *SmartContract) CreateSensorMeasurement(ctx contractapi.TransactionContextInterface, measurementNumber string, deviceId string, patientId string, unit string, value1 string, value2 string, timestamp string) error {
	measurement := SensorMeasurement{
		DeviceId:   deviceId,
		PatientId:  patientId,
		Unit: unit,
		Value1: value1,
		Value2:  value2,
		Timestamp: timestamp,
	}

	measurementAsBytes, _ := json.Marshal(measurement)

	return ctx.GetStub().PutState(measurementNumber, measurementAsBytes)
}

func (s *SmartContract) CreateFile(ctx contractapi.TransactionContextInterface, fileNumber string, hash string, fileName string, fileType string, timestamp string) error {
	file := File{
		Hash:   hash,
		FileName:  fileName,
		FileType: fileType,
		Timestamp: timestamp,
	}

	fileAsBytes, _ := json.Marshal(file)

	return ctx.GetStub().PutState(fileNumber, fileAsBytes)
}

// QueryCar returns the car stored in the world state with given id
func (s *SmartContract) QuerySensorMeasurement(ctx contractapi.TransactionContextInterface, measurementNumber string) (*SensorMeasurement, error) {
	measurementAsBytes, err := ctx.GetStub().GetState(measurementNumber)

	if err != nil {
		return nil, fmt.Errorf("Failed to read from world state. %s", err.Error())
	}

	if measurementAsBytes == nil {
		return nil, fmt.Errorf("%s does not exist", measurementNumber)
	}

	measurement := new(SensorMeasurement)
	_ = json.Unmarshal(measurementAsBytes, measurement)

	return measurement, nil
}

func (s *SmartContract) QueryFile(ctx contractapi.TransactionContextInterface, fileNumber string) (*File, error) {
	fileAsBytes, err := ctx.GetStub().GetState(fileNumber)

	if err != nil {
		return nil, fmt.Errorf("Failed to read from world state. %s", err.Error())
	}

	if fileAsBytes == nil {
		return nil, fmt.Errorf("%s does not exist", fileNumber)
	}

	file := new(File)
	_ = json.Unmarshal(fileAsBytes, file)

	return file, nil
}

// QueryAllCars returns all cars found in world state
func (s *SmartContract) QueryAllSensorMeasurements(ctx contractapi.TransactionContextInterface) ([]QueryResult, error) {
	startKey := ""
	endKey := ""

	resultsIterator, err := ctx.GetStub().GetStateByRange(startKey, endKey)

	if err != nil {
		return nil, err
	}
	defer resultsIterator.Close()

	results := []QueryResult{}

	for resultsIterator.HasNext() {
		queryResponse, err := resultsIterator.Next()

		if err != nil {
			return nil, err
		}

		measurement := new(SensorMeasurement)
		_ = json.Unmarshal(queryResponse.Value, measurement)

		queryResult := QueryResult{Key: queryResponse.Key, Record: measurement}
		results = append(results, queryResult)
	}

	return results, nil
}

func (s *SmartContract) QueryAllFiles(ctx contractapi.TransactionContextInterface) ([]QueryResult2, error) {
	startKey := ""
	endKey := ""

	resultsIterator, err := ctx.GetStub().GetStateByRange(startKey, endKey)

	if err != nil {
		return nil, err
	}
	defer resultsIterator.Close()

	results := []QueryResult2{}

	for resultsIterator.HasNext() {
		queryResponse, err := resultsIterator.Next()

		if err != nil {
			return nil, err
		}

		file := new(File)
		_ = json.Unmarshal(queryResponse.Value, file)

		queryResult := QueryResult2{Key: queryResponse.Key, Record: file}
		results = append(results, queryResult)
	}

	return results, nil
}

func main() {

	chaincode, err := contractapi.NewChaincode(new(SmartContract))

	if err != nil {
		fmt.Printf("Error create smarthealth chaincode: %s", err.Error())
		return
	}

	if err := chaincode.Start(); err != nil {
		fmt.Printf("Error starting smarthealth chaincode: %s", err.Error())
	}
}

```

## Dentro da pasta do chaincode executar:
```
GO111MODULE=on go mod vendor
```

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