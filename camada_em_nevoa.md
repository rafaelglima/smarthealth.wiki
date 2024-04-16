# Camada em Névoa - Ingestão de Dados, Arquitetura Lambda e AWS Lambda

## Configurando o Amazon MSK (Cluster Apache Kafka)

* Embora seja possível utilizar outro serviço similar como o Amazon Data Kinesis Data Stream, optou-se pelo Apache Kafka gerenciado pela AWS uma vez que é possível definir a subredes, o que tornaria o ambiente mais próximo de um cenário em uma rede Fog local.

* Foi criado o cluster Amazon MSK utilizando o arquivo via Cloud Formation.

* Logo após foi necessário criar uma Policy no IAM para que seja possível realizar a integração com o S3 via Amazon Firehose.
* Lembre-se de verificar / alterar os Resources.

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "kafka-cluster:Connect",
                "kafka-cluster:AlterCluster",
                "kafka-cluster:DescribeCluster"
            ],
            "Resource": [
                "arn:aws:kafka:sa-east-1:730335447253:cluster/shdm-item11-msk-sa-east-1/9f343d8f-87b6-42c5-8da3-6547b7fa23a2-4"
            ]
        },
        {
            "Effect": "Allow",
            "Action": [
                "kafka-cluster:DescribeTopic",
                "kafka-cluster:CreateTopic",
                "kafka-cluster:WriteData",
                "kafka-cluster:ReadData"
            ],
            "Resource": [
                "arn:aws:kafka:sa-east-1:730335447253:topic/shdm-item11-msk-sa-east-1/9f343d8f-87b6-42c5-8da3-6547b7fa23a2-4/topic-shdm"
            ]
        },
        {
            "Effect": "Allow",
            "Action": [
                "kafka-cluster:AlterGroup",
                "kafka-cluster:DescribeGroup"
            ],
            "Resource": [
                "arn:aws:kafka:sa-east-1:730335447253:group/shdm-item11-msk-sa-east-1/9f343d8f-87b6-42c5-8da3-6547b7fa23a2-4/group-shdm"
            ]
        }
    ]
}
```

### Criar Policy e Vincular à Role para permissão do Firehose

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "kafka:CreateVpcConnection",
            "Resource": "arn:aws:kafka:sa-east-1:730335447253:cluster/shdm-item11-msk-sa-east-1/9f343d8f-87b6-42c5-8da3-6547b7fa23a2-4"
        }
    ]
}
```


## Criar o Bucket S3 para representar o repositório (Data Lake) de imagens / arquivos de sistemas médicos que vieram a partir da camada de Usuários

* Após a criação do Bucket será necessário criar uma função Lambda que será acionada mediante inserção de arquivos no Bucket

### Criando a função lambda referente ao envio de arquivos para o Cluster IPFS e informações para o Cluster HapiFhir e Blockchain
```
mkdir lambda-fog-ipfs
cd lambda-fog-ipfs
mkdir venv
cd venv
virtualenv lambda-fog-ipfs
source lambda-fog-ipfs/bin/activate
cd ..
pip install pytest
pip install chalice
pip install httpx
pip install httpcore
pip install urllib3==1.26.18
pip install requests==2.28.2
pip install boto3
pip install botocore
pip install ipfshttpclient==0.4.12
pip install ipfscluster==0.2.0
chalice new-project
[definir nome lambda-fog-ipfs e escolher S3 Event Handler]
[confira a codificação]
cd lambda-fog-ipfs
chalice deploy
```

### Criando a Layer para adicionar à Função Lambda 

```
mkdir python
pip cache purge
python -m pip install httpx -t python/ && \
python -m pip install httpcore -t python/ && \
python -m pip install urllib3==1.26.18 -t python/ && \
python -m pip install requests==2.28.2 -t python/ && \
python -m pip install boto3 -t python/ && \
python -m pip install botocore -t python/ && \
python -m pip install ipfshttpclient==0.4.12 -t python/ && \
python -m pip install ipfscluster==0.2.0 -t python/

zip -r layer-fog-ipfs.zip python

aws lambda publish-layer-version --layer-name layer-fog-ipfs --zip-file fileb://layer-fog-ipfs.zip --compatible-runtimes python3.10 --region sa-east-1

```

### Definindo as subredes e layer da implantação da função Lambda no arquivo .chalice/config.json

* Deve-se alterar os ids das subredes, o id do security group e a layer com sua versão.

```
{
  "version": "2.0",
  "app_name": "lambda-fog-ipfs",
  "stages": {
    "dev": {
      "api_gateway_stage": "api",
      "subnet_ids": ["subnet-07bc3f3031ccf1600","subnet-0651f5557b6a0a0bc","subnet-095efa24bfa61fdef"],
      "layers": ["arn:aws:lambda:sa-east-1:730335447253:layer:layer-fog-ipfs:1"]
    }
  }
}
```

## Criar o processo para receber dados dos sensores IoT da Camada Usuários

* Após a criação do Data Kinesis Data Stream deve-se criar uma função Lambda que será acionada mediante o envio de dados

### Criando a função lambda referente ao envio de medições para o Cluster HapiFhir e Blockchain
```
mkdir lambda-fog-ipfs
cd lambda-fog-iot
mkdir venv
cd venv
virtualenv lambda-fog-iot
source lambda-fog-iot/bin/activate
cd ..
pip install pytest
pip install chalice
pip install httpx
pip install httpcore
pip install urllib3==1.26.18
pip install requests==2.28.2
pip install boto3
pip install botocore
chalice new-project
[definir nome lambda-fog-iot e escolher Lambda Functions only]
[confira a codificação]
cd lambda-fog-iot
chalice deploy
```

### Criando a Layer para adicionar à Função Lambda 

```
mkdir python
pip cache purge
python -m pip install httpx -t python/ && \
python -m pip install httpcore -t python/ && \
python -m pip install urllib3==1.26.18 -t python/ && \
python -m pip install requests==2.28.2 -t python/ && \
python -m pip install boto3 -t python/ && \
python -m pip install botocore -t python/

zip -r layer-fog-iot.zip python

aws lambda publish-layer-version --layer-name layer-fog-iot --zip-file fileb://layer-fog-iot.zip --compatible-runtimes python3.10 --region sa-east-1

```

### Definindo as subredes e layer da implantação da função Lambda no arquivo .chalice/config.json

* Deve-se alterar os ids das subredes, o id do security group e a layer com sua versão.

```
{
  "version": "2.0",
  "app_name": "lambda-fog-iot",
  "stages": {
    "dev": {
      "api_gateway_stage": "api",
      "subnet_ids": ["subnet-07bc3f3031ccf1600","subnet-0651f5557b6a0a0bc","subnet-095efa24bfa61fdef"],
      "layers": ["arn:aws:lambda:sa-east-1:730335447253:layer:layer-fog-iot:1"]
    }
  }
}
```

# Referências

[Create Cluster Amazon MSK] (https://docs.aws.amazon.com/pt_br/msk/latest/developerguide/create-cluster.html)

[IPFS Cluster API] (https://clearos.gitlab.io/clearfoundation/py-ipfs-cluster-api/client.html)

[Criando uma Layer] (https://repost.aws/knowledge-center/lambda-import-module-error-python)

[Arquivo config.json do Chalice] (https://chalice-fei.readthedocs.io/en/latest/topics/configfile.html)

[Boto3] (https://boto3.amazonaws.com/v1/documentation/api/latest/guide/s3.html)