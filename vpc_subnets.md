# Criando as VPCs e Subnets

## Criando a VPC e Subnets da Camada Usuários (Stacks via CloudFormation)

### Código CloudFormation para a VPC da Camada em Névoa (Fog Layer) 

1. (Arquivo: [shdm-item1-vpc-sa-east-1.yaml](https://github.com/rafaelglima/smarthealth/blob/main/shdm-item1-vpc-sa-east-1.yaml))

Deve-se criar a Stack na região de São Paulo (sa-east-1)

```
Description: VPC - Layer Fog - (uso em SaoPaulo - sa-east-1) - 1 VPC (Fog) com 3 subnets em AZs diferentes

Resources:
  #VPC
  vpcSH:
    Type: 'AWS::EC2::VPC'
    Properties:
      CidrBlock: 10.10.0.0/16
      EnableDnsSupport: true
      EnableDnsHostnames: true
      Tags:
        - Key: Name
          Value: vpcSH

  #Subnets
  PubSN1:
    Type: 'AWS::EC2::Subnet'
    Properties:
      AvailabilityZone: sa-east-1a
      VpcId: !Ref vpcSH
      CidrBlock: 10.10.0.0/20
      Tags:
        - Key: Name
          Value: PubSN1
  PubSN2:
    Type: 'AWS::EC2::Subnet'
    Properties:
      AvailabilityZone: sa-east-1b
      VpcId: !Ref vpcSH
      CidrBlock: 10.10.16.0/20
      Tags:
        - Key: Name
          Value: PubSN2
  PubSN3:
    Type: 'AWS::EC2::Subnet'
    Properties:
      AvailabilityZone: sa-east-1c
      VpcId: !Ref vpcSH
      CidrBlock: 10.10.32.0/20
      Tags:
        - Key: Name
          Value: PubSN3

  #Internet Gateway  
  igw1SH:
    Type: 'AWS::EC2::InternetGateway'
    Properties:
      Tags:
        - Key: Name
          Value: IG1
  AttachGateway:
    Type: 'AWS::EC2::VPCGatewayAttachment'
    Properties:
      VpcId: !Ref vpcSH
      InternetGatewayId: !Ref igw1SH

  #Tabela de Rotas
  rtPub:
    Type: 'AWS::EC2::RouteTable'
    Properties:
      VpcId: !Ref vpcSH
      Tags:
        - Key: Name
          Value: rtPub

  #Associar tabela de rotas as subnets da VPC
  routeTableAssoc1IG:
    Type: 'AWS::EC2::SubnetRouteTableAssociation'
    Properties:
      SubnetId: !Ref PubSN1
      RouteTableId: !Ref rtPub

  routeTableAssoc2IG:
    Type: 'AWS::EC2::SubnetRouteTableAssociation'
    Properties:
      SubnetId: !Ref PubSN2
      RouteTableId: !Ref rtPub

  routeTableAssoc3IG:
    Type: 'AWS::EC2::SubnetRouteTableAssociation'
    Properties:
      SubnetId: !Ref PubSN3
      RouteTableId: !Ref rtPub

  #criando rota default    
  Rota1:
    Type: 'AWS::EC2::Route'
    Properties:
      RouteTableId: !Ref rtPub
      DestinationCidrBlock: 0.0.0.0/0
      GatewayId: !Ref igw1SH

#Outputs
Outputs:
  VpcId:
    Description: ID of created VPC 1
    Value: !Ref vpcSH
    Export:
      Name: VpcId
  VpcSHCidrBlock:
    Description: CidrBlock of created VPC 1
    Value:
      Fn::GetAtt:
        - vpcSH
        - CidrBlock      
  PubSN1Id:
    Description: ID of public subnet 1
    Value: !Ref PubSN1
    Export:
      Name: PubSN1Id
  PubSN2Id:
    Description: ID of public subnet 2
    Value: !Ref PubSN2
    Export:
      Name: PubSN2Id
  PubSN3Id:
    Description: ID of public subnet 3
    Value: !Ref PubSN3
    Export:
      Name: PubSN3Id
  rtPubId:
    Description: ID of route table
    Value: !Ref rtPub
    Export:
      Name: rtPubId    
```
### Código CloudFormation para a VPC da Camada em Nuvem (Cloud Layer) 

1. (Arquivo: [shdm-item2-vpc-us-east-1.yaml](https://github.com/rafaelglima/smarthealth/blob/main/shdm-item2-vpc-us-east-1.yaml))

Deve-se criar a Stack na região da Virgínia (us-east-1)

```
Description: VPC - Layer Cloud - (uso em Norte Virginia - us-east-1) - 1 VPC com 6 subnets (3 publicas e 3 privadas)

Resources:
  #VPC
  vpcSH:
    Type: 'AWS::EC2::VPC'
    Properties:
      CidrBlock: 10.20.0.0/16
      EnableDnsSupport: true
      Tags:
        - Key: Name
          Value: vpcSH
          
  #Subnets
  PubSN1:
    Type: 'AWS::EC2::Subnet'
    Properties:
      AvailabilityZone: us-east-1a
      VpcId: !Ref vpcSH
      CidrBlock: 10.20.1.0/24
      MapPublicIpOnLaunch: true
      Tags:
        - Key: Name
          Value: PubSN1
        - Key: kubernetes.io/role/elb
          Value: 1  
  PubSN2:
    Type: 'AWS::EC2::Subnet'
    Properties:
      AvailabilityZone: us-east-1b
      VpcId: !Ref vpcSH
      CidrBlock: 10.20.2.0/24
      MapPublicIpOnLaunch: true
      Tags:
        - Key: Name
          Value: PubSN2
        - Key: kubernetes.io/role/elb
          Value: 1  
  PubSN3:
    Type: 'AWS::EC2::Subnet'
    Properties:
      AvailabilityZone: us-east-1c
      VpcId: !Ref vpcSH
      CidrBlock: 10.20.3.0/24
      MapPublicIpOnLaunch: true
      Tags:
        - Key: Name
          Value: PubSN3                                       
        - Key: kubernetes.io/role/elb
          Value: 1  
  PrivSN1:
    Type: 'AWS::EC2::Subnet'
    Properties:
      AvailabilityZone: us-east-1a
      VpcId: !Ref vpcSH
      CidrBlock: 10.20.11.0/24
      MapPublicIpOnLaunch: true
      Tags:
        - Key: Name
          Value: PrivSN1
        - Key: kubernetes.io/role/internal-elb
          Value: 1  
  PrivSN2:
    Type: 'AWS::EC2::Subnet'
    Properties:
      AvailabilityZone: us-east-1b
      VpcId: !Ref vpcSH
      CidrBlock: 10.20.12.0/24
      MapPublicIpOnLaunch: true
      Tags:
        - Key: Name
          Value: PrivSN2
        - Key: kubernetes.io/role/internal-elb
          Value: 1  
  PrivSN3:
    Type: 'AWS::EC2::Subnet'
    Properties:
      AvailabilityZone: us-east-1c
      VpcId: !Ref vpcSH
      CidrBlock: 10.20.13.0/24
      MapPublicIpOnLaunch: true
      Tags:
        - Key: Name
          Value: PrivSN3
        - Key: kubernetes.io/role/internal-elb
          Value: 1  
          
  #Internet Gateway  
  igw1SH:
    Type: 'AWS::EC2::InternetGateway'
    Properties:
      Tags:
        - Key: Name
          Value: IG1
  AttachGateway1:
    Type: 'AWS::EC2::VPCGatewayAttachment'
    Properties:
      VpcId: !Ref vpcSH
      InternetGatewayId: !Ref igw1SH

  #Tabela de Rotas
  rtPub:
    Type: 'AWS::EC2::RouteTable'
    Properties:
      VpcId: !Ref vpcSH
      Tags:
        - Key: Name
          Value: rtPub
  rtPriv1:
    Type: 'AWS::EC2::RouteTable'
    Properties:
      VpcId: !Ref vpcSH
      Tags:
        - Key: Name
          Value: rtPriv1
  rtPriv2:
    Type: 'AWS::EC2::RouteTable'
    Properties:
      VpcId: !Ref vpcSH
      Tags:
        - Key: Name
          Value: rtPriv2
  rtPriv3:
    Type: 'AWS::EC2::RouteTable'
    Properties:
      VpcId: !Ref vpcSH
      Tags:
        - Key: Name
          Value: rtPriv3

  #Associar tabela de rotas as subnets da VPC
  routeTableAssoc1IG:
    Type: 'AWS::EC2::SubnetRouteTableAssociation'
    Properties:
      SubnetId: !Ref PubSN1
      RouteTableId: !Ref rtPub

  routeTableAssoc2IG:
    Type: 'AWS::EC2::SubnetRouteTableAssociation'
    Properties:
      SubnetId: !Ref PubSN2
      RouteTableId: !Ref rtPub

  routeTableAssoc3IG:
    Type: 'AWS::EC2::SubnetRouteTableAssociation'
    Properties:
      SubnetId: !Ref PubSN3
      RouteTableId: !Ref rtPub

  routeTableAssoc4IG:
    Type: 'AWS::EC2::SubnetRouteTableAssociation'
    Properties:
      SubnetId: !Ref PrivSN1
      RouteTableId: !Ref rtPriv1

  routeTableAssoc5IG:
    Type: 'AWS::EC2::SubnetRouteTableAssociation'
    Properties:
      SubnetId: !Ref PrivSN2
      RouteTableId: !Ref rtPriv2

  routeTableAssoc6IG:
    Type: 'AWS::EC2::SubnetRouteTableAssociation'
    Properties:
      SubnetId: !Ref PrivSN3
      RouteTableId: !Ref rtPriv3

  #criando rota default    
  Rota1:
    Type: 'AWS::EC2::Route'
    Properties:
      RouteTableId: !Ref rtPub
      DestinationCidrBlock: 0.0.0.0/0
      GatewayId: !Ref igw1SH
  #As Rotas 2, 3 e 4 podem ser eliminadas para manter as subredes privadas.
  Rota2:
    Type: 'AWS::EC2::Route'
    Properties:
      RouteTableId: !Ref rtPriv1
      DestinationCidrBlock: 0.0.0.0/0
      GatewayId: !Ref igw1SH
  Rota3:
    Type: 'AWS::EC2::Route'
    Properties:
      RouteTableId: !Ref rtPriv2
      DestinationCidrBlock: 0.0.0.0/0
      GatewayId: !Ref igw1SH
  Rota4:
    Type: 'AWS::EC2::Route'
    Properties:
      RouteTableId: !Ref rtPriv3
      DestinationCidrBlock: 0.0.0.0/0
      GatewayId: !Ref igw1SH

#Outputs
Outputs:
  VpcId:
    Description: ID of created VPC 1 - Cloud Layer
    Value: !Ref vpcSH
    Export:
      Name: VpcId 
  VpcSHCidrBlock:
    Description: CidrBlock of created VPC 1 - Cloud Layer
    Value:
      Fn::GetAtt:
        - vpcSH
        - CidrBlock
    Export:
      Name: VpcSHCidrBlock       
  PubSN1Id:
    Description: ID of public subnet 1
    Value: !Ref PubSN1
    Export:
      Name: PubSN1Id
  PubSN2Id:
    Description: ID of public subnet 2
    Value: !Ref PubSN2
    Export:
      Name: PubSN2Id
  PubSN3Id:
    Description: ID of public subnet 3
    Value: !Ref PubSN3
    Export:
      Name: PubSN3Id
  PrivSN1Id:
    Description: ID of private subnet 1
    Value: !Ref PrivSN1
    Export:
      Name: PrivSN1Id
  PrivSN2Id:
    Description: ID of private subnet 2
    Value: !Ref PrivSN2
    Export:
      Name: PrivSN2Id
  PrivSN3Id:
    Description: ID of private subnet 3
    Value: !Ref PrivSN3
    Export:
      Name: PrivSN3Id      
  rtPubId:
    Description: ID of route table
    Value: !Ref rtPub
    Export:
      Name: rtPubId     
  rtPriv1Id:
    Description: ID of route table
    Value: !Ref rtPriv1
    Export:
      Name: rtPriv1Id               
  rtPriv2Id:
    Description: ID of route table
    Value: !Ref rtPriv2
    Export:
      Name: rtPriv2Id    
  rtPriv3Id:
    Description: ID of route table
    Value: !Ref rtPriv3
    Export:
      Name: rtPriv3Id                
```

## Criando a instância EC2 do Bastion Host via CloudFormation 

1. (Arquivo: [shdm-item4-ec2-bastionhost.yaml](https://github.com/rafaelglima/smarthealth/blob/main/shdm-item4-ec2-bastionhost.yaml))

* Antes de criar a stack deve-se criar o par de chaves e definir o mesmo nome que no script do CloudFormation (ex.: shdmkey)
* Deve-se criar um role do EC2 com permissão para gerir serviços do AWS e anexar à instância criada

```
Description: Instancia EC2 para Gerenciar Arquitetura

Resources:
  # Security Group 
  InstanceSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Enable SSH access via port 22 and 80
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

  EC2Instance: 
    Type: AWS::EC2::Instance
    Properties:
      InstanceType: "t2.small"
      ImageId: "ami-08af887b5731562d3"
      Tags:
        - Key: Name
          Value: BastionHost1
      KeyName: "shdmkey"
      BlockDeviceMappings: 
      - DeviceName: "/dev/sda1"
        Ebs: 
          VolumeType: "gp2"
          DeleteOnTermination: "true"
          VolumeSize: 30
      NetworkInterfaces: 
        - AssociatePublicIpAddress: "true"
          DeviceIndex: "0"
          GroupSet: 
            - !GetAtt "InstanceSecurityGroup.GroupId"
          SubnetId: !ImportValue "PubSN1Id"
      UserData:
        Fn::Base64:
          !Sub |
            #!/bin/bash
            apt-get update
            apt-get -y install curl
            apt-get -y install jq
            apt-get -y install mc
            apt-get -y install net-tools
  EIP:
      Type: AWS::EC2::EIP
      Properties:
        InstanceId: !Ref EC2Instance
        Domain: !ImportValue 'VpcId'
        Tags:
          - Key: Name
            Value: BH1EIP
Outputs:
  PublicIP:
    Description: Public IP da instancia EC2
    Value: !GetAtt [EC2Instance, PublicIp]
    Export:
        Name: PublicIP
  SGBHId:
    Description: Id do SG da instancia EC2
    Value: !GetAtt "InstanceSecurityGroup.GroupId"
    Export:
        Name: SGBHId     
```

## Criando o enlace de comunicação utilizando VPC Peering

1. (Arquivo: [shdm-item5-vpc-peering.yaml](https://github.com/rafaelglima/smarthealth/blob/main/shdm-item5-vpc-peering.yaml))

* Estando na região de São Paulo (sa-east-1) identifique o VPC Id da Camada em Nuvem (VPC de destino) e altere no script CloudFormation (shdm-item4-vpc-peering)
* Criar a stack que adiciona o VPC Peering entre a Camada em Névoa e Camada em Nuvem
* Crie posteriormente as rotas (ida e volta) entre as subredes da Camada em Névoa e Camada em Nuvem

```
Description: VPC Peering Connection - Conexao entre Fog e Cloud Layers

Resources:
  #VPC Peering
  vpcPeeringConnection:
    Type: AWS::EC2::VPCPeeringConnection
    Properties:
      VpcId: !ImportValue 'VpcId'
      #VPC de Destino (alterar o PeerVpcId)
      PeerRegion: us-east-1
      PeerVpcId: vpc-05183e56089aee723
      Tags:
      - Key: Name
        Value: VPC-Peering-Fog-to-Cloud

#Outputs
Outputs:
  VpcPeeringId:
    Description: ID of created VPC Peering
    Value: !Ref vpcPeeringConnection
    Export:
      Name: VpcPeeringId
```

## Criando as rotas 

1. (Arquivo: [hdm-item6-rotas-sa-east-1.yaml](https://github.com/rafaelglima/smarthealth/blob/main/shdm-item6-rotas-sa-east-1.yaml))
2. (Arquivo: [shdm-item7-rotas-us-east-1.yaml](https://github.com/rafaelglima/smarthealth/blob/main/shdm-item7-rotas-us-east-1.yaml))

* Criando as rotas na Camada em Névoa

```
Description: Rotas sa-east-1 - para o VPC Peering Connection - Fog to Cloud

Resources:
  Rota1:
    Type: 'AWS::EC2::Route'
    Properties:
      RouteTableId: !ImportValue 'rtPubId'
      DestinationCidrBlock: 10.20.0.0/16
      GatewayId: !ImportValue 'VpcPeeringId'
```

* Criando as rotas na Camada em Nuvem
```
Description: Rotas us-east-1 - para o VPC Peering Connection - Cloud to Fog

Resources:
  Rota1:
    Type: 'AWS::EC2::Route'
    Properties:
      RouteTableId: !ImportValue 'rtPubId'
      DestinationCidrBlock: 10.10.0.0/16
      GatewayId: 'pcx-05f7e3f9aa61dbc4c'

  Rota2:
    Type: 'AWS::EC2::Route'
    Properties:
      RouteTableId: !ImportValue 'rtPriv1Id'
      DestinationCidrBlock: 10.10.0.0/16
      GatewayId: 'pcx-05f7e3f9aa61dbc4c'

  Rota3:
    Type: 'AWS::EC2::Route'
    Properties:
      RouteTableId: !ImportValue 'rtPriv2Id'
      DestinationCidrBlock: 10.10.0.0/16
      GatewayId: 'pcx-05f7e3f9aa61dbc4c'

  Rota4:
    Type: 'AWS::EC2::Route'
    Properties:
      RouteTableId: !ImportValue 'rtPriv3Id'
      DestinationCidrBlock: 10.10.0.0/16
      GatewayId: 'pcx-05f7e3f9aa61dbc4c' 
```