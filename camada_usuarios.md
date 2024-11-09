# Camada de Usuários - Bucket S3, Cloud9 e AWS Lambda

## Criar o Bucket S3 para representar o repositório de imagens / arquivos de sistemas médicos na Camada de Usuários

1. (Arquivo: [shdm-item8-buckets3-users.yaml](https://github.com/rafaelglima/smarthealth/blob/main/cloudformation-shdm/shdm-item8-buckets3-users.yaml))

* Antes de criar o bucket, crie uma chave no KMS e altere no arquivo acima (KMS-KEY-ARN). Ao criar essa chave deve-se atribuir a permissão para a role da função lambda (via console do KMS).
* Após a criação do Bucket será necessário criar uma função Lambda que será acionada mediante inserção de arquivos no Bucket

## Criar o ambiente de desenvolvimento no Cloud9

1. (Arquivo: [shdm-item9-cloud9-sa-east-1.yaml](https://github.com/rafaelglima/smarthealth/blob/main/cloudformation-shdm/shdm-item9-cloud9-sa-east-1.yaml))

* Após criar o ambiente do Cloud9, deve-se criar um usuário para acesso ao cli pelo terminal. 
* Caso não queria utilizar o Cloud9 pode-se criar as funções lambdas pela máquina BastionHost.
* Para isso acesse o IAM e crie a política de nome 'AWSFullAccess' com o seguinte json.
* Esse código foi gerado com o AWS Policy Generator

```
{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Sid": "VisualEditor0",
			"Effect": "Allow",
			"Action": "*",
			"Resource": "*"
		}
	]
}
```
* Crie um Grupo de Usuários no IAM chamado 'AWSAdministrador'
* Crie um usuário (ex.: rafaelglimashcli)
* Crie a Access Key para cli em "Credenciais de Segurança" do Usuário
* Baixe o .csv se quiser
* Opcionalmente: pode-se criar um usuário no AWS Identity Center (sucesso o SSO) com autenticação MFA para outras aplicações.
* As credenciais foram efetivadas no ambiente Cloud9 mediante comando: aws configure
* Após essa configuração foi desabilitado as credenciais padrões do Clou9 para que fique sempre do usuário que criamos


## Preparando o ambiente de desenvolvimento no Cloud9

* Instalando os pacotes necessários
```
sudo apt update
sudo apt upgrade -y
sudo apt install python3-pip -y
sudo apt install python3-venv -y
sudo apt install python3-virtualenv -y
sudo pip install virtualenv==20.25.0
```
* Criando a função lambda referente ao repositório de imagens/arquivos de sistemas médicos
```
mkdir lambda-users-s3
cd lambda-users-s3
mkdir venv
cd venv
virtualenv lambda-users-s3
source lambda-users-s3/bin/activate
cd ..
pip install pytest
pip install chalice
pip install httpx 
pip install httpcore
pip install urllib3==1.26.18
pip install requests==2.28.2
pip install boto3
pip install botocore
pip install confluent_kafka
pip install aws-msk-iam-sasl-signer-python
pip install sockets
pip install pymysql
pip install datetime
pip install kafka-python
chalice new-project
[definir nome lambda-users-s3 e escolher S3 Event Handler]
[confira a codificação]
cd lambda-users-s3
chalice deploy
```

## Criando a Layer para adicionar à Função Lambda 

```
mkdir python
pip cache purge
python -m pip install httpx -t python/ && \
python -m pip install httpcore -t python/ && \
python -m pip install urllib3==1.26.18 -t python/ && \
python -m pip install requests==2.28.2 -t python/ && \
python -m pip install boto3 --no-deps -t python/ && \
python -m pip install botocore --no-deps -t python/ && \
python -m pip install confluent_kafka -t python/ && \
python -m pip install aws-msk-iam-sasl-signer-python --no-deps -t python/ && \
python -m pip install sockets -t python/ && \
python -m pip install pymysql -t python/ && \
python -m pip install datetime -t python/ && \
python -m pip install kafka-python -t python/

zip -r layer-users-s3.zip python

aws lambda publish-layer-version --layer-name layer-users-s3 --zip-file fileb://layer-users-s3.zip --compatible-runtimes python3.10 --region sa-east-1

```

### Criando Endpoint (VPC Endpoint) via Cloud Formation para que para que a Lambda da VPC de usuários e névoa se comunique com o S3, conforme arquivo abaixo:

1. (Arquivo: [shdm-item15-endpoint-users-fog.yaml](https://github.com/rafaelglima/smarthealth/blob/main/cloudformation-shdm/shdm-item15-endpoint-users-fog.yaml))

### Definindo as subredes e layer da implantação da função Lambda no arquivo .chalice/config.json

* Deve-se alterar os ids das subredes, o id do security group e a layer com sua versão.

```
{
  "version": "2.0",
  "app_name": "lambda-fog-ipfs",
  "stages": {
    "dev": {
      "api_gateway_stage": "api",
      "subnet_ids": ["subnet-061f1004db1eb262d","subnet-0c9c052579959e058","subnet-02e5e36c5aba9937a"],
      "layers": ["arn:aws:lambda:sa-east-1:730335447253:layer:layer-users-s3:1"]
    }
  }
}
```

# Referências
[AWS Policy Generator] (https://awspolicygen.s3.amazonaws.com/policygen.html)