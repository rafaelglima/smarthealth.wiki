# Criando a Blockchain

## Criar uma VM no EC2 com os recursos: Go, Nodejs, Npm e Docker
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