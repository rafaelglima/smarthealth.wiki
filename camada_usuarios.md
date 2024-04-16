# Camada de Usuários - Bucket S3, Cloud9 e AWS Lambda

## Criar o Bucket S3 para representar o repositório de imagens / arquivos de sistemas médicos na Camada de Usuários

1. (Arquivo: [shdm-item8-buckets3-users.yaml](https://github.com/rafaelglima/smarthealth/blob/main/shdm-item8-buckets3-users.yaml))

* Antes de criar o bucket, crie uma chave no KMS e altere no arquivo acima (KMS-KEY-ARN). Ao criar essa chave deve-se atribuir a permissão para a role da função lambda (via console do KMS).
* Após a criação do Bucket será necessário criar uma função Lambda que será acionada mediante inserção de arquivos no Bucket

## Criar o ambiente de desenvolvimento no Cloud9

1. (Arquivo: [shdm-item9-cloud9-sa-east-1.yaml](https://github.com/rafaelglima/smarthealth/blob/main/shdm-item9-cloud9-sa-east-1.yaml))

* Após criar o ambiente do Cloud9, deve-se criar um usuário para acesso ao cli pelo terminal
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
* Após essa configuração foi desabilitado as credenciais padrões do Clou9 para que fique sempre do usuário que criamso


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
pip install confluent_kafka
chalice new-project
[definir nome lambda-users-s3 e escolher S3 Event Handler]
[confira a codificação]
cd lambda-users-s3
chalice deploy
```

# Referências
[AWS Policy Generator] (https://awspolicygen.s3.amazonaws.com/policygen.html)