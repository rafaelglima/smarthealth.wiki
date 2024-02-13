# Criando a Blockchain

## Criar uma VM no EC2 através do Cloudformation:
````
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
````

## Instalar os recursos na VM: Go, Nodejs, Npm e Docker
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
sudo apt -y install docker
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

# Referências
[Usando a rede test_network] (https://hyperledger-fabric.readthedocs.io/en/latest/test_network.html)