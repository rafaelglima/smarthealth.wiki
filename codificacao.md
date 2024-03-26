# Codificação

## Lambda-Sensors (Python)

### Criando o ambiente virtual
```
sudo add-apt-repository ppa:deadsnakes/ppa -y
sudo apt install python3.8
sudo apt install python3.8-distutils

mkdir lambda-sensors
cd lambda-sensors
mkdir venv
cd venv
virtualenv -p python3.8 lambda-sensors
source lambda-sensors/bin/activate
cd ..
cd lambda-sensors
pip install chalice
chalice new-project 
[escolher Function Lambda Only]
```
### Código da Lambda
```
```

### Criando a Layer
```
mkdir python
python -m pip install httpx -t python/ && \
python -m pip install httpcore -t python/ && \
python -m pip install urllib3==1.26.18 -t python/ && \
python -m pip install boto3 -t python/ 

zip -r layer_lambda-sensors.zip python

aws lambda publish-layer-version --layer-name layer_lambda-sensors --zip-file fileb://layer_lambda-sensors.zip --compatible-runtimes python3.8 --region sa-east-1

```
### Deploy lambda usando o Chalice:
1.  Alterar o arquivo da pasta do projeto chalice .chalice/config.json para definir previamente as subnets e layer.


## Lambda-IPFS (Python)

```


```

## API-BC (Node.js)

### Preparar o host da API:
* Os passos abaixo podem ser seguidos conforme a referência [[1]](https://kctheservant.medium.com/rework-an-implementation-of-api-server-for-hyperledger-fabric-network-fabric-v2-2-a747884ce3dc):
1.  Executar o script "registerUser.js" do fabcar para criar o appUser.id para a API;
2.  Criar a pasta "apiserver" e a subpasta "wallet" no host da API e copiar o appUser.id para a pasta wallet;
3. Copiar o o arquivo de conexão "connection-org1.json" para a pasta apiserver;
4. Alterar o host/ip de conexão de localhost para o endereço ip do API Host;
5. Instalar pacotes do ambiente;
6. Rodar a apiserver.js


## Lambda-BC (Nodejs)
Transformando a apiserver.js em uma função lambda.
Utilizando a IDE do Cloud9 da AWS.

```
cd enviroment
mkdir apiserver
nvm ls
nvm use 18.19.1
npm install serverless -g
serverless create --template aws-nodejs --path .
serverless deploy -v
```

#### Criando duas layers necessárias devido ao tamanho das bibliotecas. Deve-se dividir em duas etapas para empacotar e enviar.
```
zip -r nodejs_1.zip nodejs
aws lambda publish-layer-version --layer-name nodejs_1 --zip-file fileb://nodejs_1.zip --compatible-runtimes nodejs18.x --region us-east-1

zip -r nodejs_2.zip nodejs
aws lambda publish-layer-version --layer-name nodejs_2 --zip-file fileb://nodejs_2.zip --compatible-runtimes nodejs18.x --region us-east-1

```
#### Adicionar na role da lambda criada uma policy para poder mudar de vpc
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

### Deploy lambda usando o serverless:
1.  Alterar o arquivo da pasta do projeto serverless.yml para definir previamente region e versão do nodejs.
```
nvm ls
nvm use 18.19.1
serverless deploy
```

# Referências
[Implementation API Server for Hyperledger Fabric] (https://kctheservant.medium.com/rework-an-implementation-of-api-server-for-hyperledger-fabric-network-fabric-v2-2-a747884ce3dc)

[Uso da bilbioteca serverless nodejs para lambda] (https://www.youtube.com/watch?v=jiP45rEOEbA)
