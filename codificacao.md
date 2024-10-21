# Codificação - Funções Lambda

## Função Lambda - Camada de Usuários - Ingestão de Imagens (Python)

* Código da AWS Lambda responsável por receber imagens e salvar no Datalake
1. ([lambda-users-s3](https://github.com/rafaelglima/smarthealth/tree/main/lambdas/lambda-users-s3)) 

## Função Lambda - Camada em Névoa - IPFS (Python)

* Código AWS Lambda para receber imagens e salvar via POST no sistema IPFS
1. ([lambda-fog-ipfs](https://github.com/rafaelglima/smarthealth/tree/main/lambdas/lambda-fog-ipfs)) 

## Função Lambda - Camada em Névoa - IoT (Python)

* Código das funções lambda IoT de cada tipo de sensor que processam mensagens MQTT gravando as informações no HAPI FHIR e na BlockChain via POST.
1. ([lambda-fog-iot](https://github.com/rafaelglima/smarthealth/tree/main/lambdas/lambda-fog-iot)) 

## Função Lambda - Camada em Nuvem - API Blockchain (Node.js)

* Código responsável para conexão à rede Blockchain Hyperledger Fabric (Amazon Managed Blockchain)
1. ([lambda-cloud-bc](https://github.com/rafaelglima/smarthealth/tree/main/lambdas/lambda-cloud-bc)) 




<!--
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
-->

<!--
## Lambda-Fog-Iot (Python)

* Codigo presente nas lambdas Iot que processam mensagens MQTT, gravando as informações no HAPI FHIR e na BlockChain.

### Recebimento do evento e configuração de banco de dados
```
@app.lambda_function(name='temperatura_corporal')
def temperatura_corporal(event,context):
    
    timestamp1=datetime.now()
    json_string = json.dumps(event)

    host = "bancologs.c7kcq6eqamub.sa-east-1.rds.amazonaws.com"
    user = "admin"
    password = "1fiPE9u0p2U9SSOjWZ9h"
    database = "lambdalogs"
```
### Análisee conversão dos dados para JSON
```
data = json.loads(json_string)
    value = [record['value'] for record in data if record['topic'] == 'topic-temperatura-corporal']
    
    #convertendo string decodificada para json
    valor = json.loads(base64.b64decode(value[0]).decode("utf-8"))
    valordata = datetime.strptime(valor['datahora'], '%Y-%m-%dT%H:%M:%S')
    Tempo1 = (timestamp1 - valordata).total_seconds()
```
### Criação do Json no formato FHIR
```
observation_json = {
    'resourceType': 'Observation',
    'status': 'final',
    'meta': {
        'source': 'e2GnP9EXQJ#QJVvZPm1IHZlXkQq'
    },
    'code': {
        'coding': [{
            'system': 'http://loinc.org/',
            'code': '2222-2',
            'display': valor['_id_'],
        }]
    },
    'subject': {
        'reference': f'Patient/{valor["paciente_id"]}'
    },
    'valueQuantity': {
        'value': valor['valor'],
        'unit': valor['unidade']
    },
    'device': {
        'id': valor['dispositivo_id'],
    },
    'effectiveDateTime': valor['datahora']
    }

    timestamp2 = datetime.now()
    Tempo2 = (timestamp2 - timestamp1).total_seconds()
    jsonfhir = json.dumps(observation_json)
```
### POST das informações formatadas no FHIR
```
 try:
        conn = http.client.HTTPConnection('acdba15b2a6dd4ffc810773b2c1ee2e1-818048396.us-east-1.elb.amazonaws.com',8080)
        conn.request('POST', '/fhir/Observation', jsonfhir, headers)
        response = conn.getresponse()
    
        if response.status // 100 == 2:
            timestamp4 = datetime.now()
            Tempo3 = (timestamp4 - timestamp3).total_seconds()
            response_data = response.read()
            response_json = json.loads(response_data)
            id_observation = response_json.get('id')
```

### Formatação para formato da BlockChain
```
BC_json={
            "id": id_observation,
            "deviceId": valor['dispositivo_id'],
            "patientId": valor['paciente_id'],
            "unit": valor['unidade'],
            "value1": valor['valor'],
            "value2": 0,
            "value3": 0,
            "timestamp": valor['datahora']
            }
                        
            jsonBC = json.dumps(BC_json)
```

### Post na BlockChain
```
try:
                conn = http.client.HTTPSConnection('khnqmo67dzocjdbgjmdkimvdya0vvdth.lambda-url.us-east-1.on.aws')
                conn.request('POST', '/addmeasurement', jsonBC, headers)
                response = conn.getresponse()
```
### Conexão e gravação no banco de dados
```
try:
                        
                        connection = pymysql.connect(
                            host=host,
                            user=user,
                            password=password,
                            database=database
                        )
                        cursor = connection.cursor()

                        
                        insert_query = """
                        INSERT INTO logscompletoiot (idobservation, nomedevice, tempo1, tempo2, tempo3, tempo4, tempo5, idpaciente, valor1) 
                        VALUES (%s, %s, %s, %s, %s, %s, %s, %s, %s);
                        """
                        cursor.execute(insert_query, (id_observation, 'temperatura_corporal', Tempo1, Tempo2, Tempo3, Tempo4, 0, valor['paciente_id'], valor['valor']))
                        
                        
                        connection.commit()
                        print("Dados inseridos no MySQL com sucesso!")
```

-->

<!--
## Lambda-Fog-Ipfs (Python)
* Código da Lambda que verifica quando um arquivo entra em um bucket S3, faz o download e salva os dados relacionados

### Configurações iniciais e download do arquivo
```
@app.on_s3_event(bucket=S3_BUCKET, events=['s3:ObjectCreated:*'])
def s3_handler(event):
    app.log.debug("Received event for bucket: %s, key: %s",
                  event.bucket, event.key)
    timestamp1=datetime.now()
    try:
        ipfs_client = ipfscluster.connect('/dns4/k8s-default-ipfsclus-3f56978d74-44210d145a938626.elb.us-east-1.amazonaws.com/tcp/9094')
                           
        #S3
        s3 = boto3.client('s3')

        host = "bancologs.c7kcq6eqamub.sa-east-1.rds.amazonaws.com"
        user = "admin"
        password = "1fiPE9u0p2U9SSOjWZ9h"
        database = "lambdalogs"
        
        # Download do arquivo do S3
        temp_file = "/tmp/" + event.key #f'/tmp/{event.key}'  # Caminho temporário para armazenar o arquivo
        s3.download_file(event.bucket, event.key, temp_file)
        timestamp2=datetime.now()
        Tempo1=(timestamp2-timestamp1).total_seconds()
```

### Adiciona e pina ao ipfs, além de extrair dados sobre o arquivo
```
with open(temp_file, 'rb') as file:
            ipfs_data = ipfs_client.add_files(file)

        # O hash do arquivo adicionado ao IPFS
        
        ipfs_hash = ipfs_data['cid']
        name = ipfs_data['name']
        nome_arquivo, extensao = os.path.splitext(name)
        
        # Pinar o arquivo
        ipfs_pin = ipfs_client.pins.add(ipfs_hash)
```
### Formatação para o FHIR
```
Media_Json={
            "resourceType": "Media",
            "status": "completed",
            "type": {
                "coding": [
                    {
                        "system": "http://terminology.hl7.org/CodeSystem/media-type",
                        "code": "image",
                        "display": "Image"
                    }
                ]
            },
            "subject": {
                "reference": "Patient/1"
            },
            "createdDateTime": datahora,
            "content": {
                "contentType": "image/jpeg",
                "url": ipfs_hash,
                "title": nome_arquivo
            },
            "note": [
                {
                    "text": "Teste de imagem"
                }
            ]
        }
        
        id_media=None
        jsonfhir = json.dumps(Media_Json)
```

### Post Fhir
```
try:
            conn = http.client.HTTPConnection('acdba15b2a6dd4ffc810773b2c1ee2e1-818048396.us-east-1.elb.amazonaws.com',8080) #('10.20.12.58', 31621)
            conn.request('POST', '/fhir/Media', jsonfhir, headers)
            response = conn.getresponse()
            if response.status // 100 == 2:
                response_data = response.read()
                response_json = json.loads(response_data)
                id_media = response_json.get('id')
```
### Formatação BlockChain
```
BC_json={
                "fileid": id_media,
                "hash":ipfs_hash,
                "filename":nome_arquivo,
                "filetype":extensao,
                "timestamp":datahora
                }
```
### Post BlockChain
```
                try:
                    conn = http.client.HTTPSConnection('khnqmo67dzocjdbgjmdkimvdya0vvdth.lambda-url.us-east-1.on.aws')#endereco da lambda bc
                    conn.request('POST', '/addfile', jsonBC, headers)
                    response = conn.getresponse()
```
### Conexão e gravação no banco de dados
```
 try:
                        
                            connection = pymysql.connect(
                                host=host,
                                user=user,
                                password=password,
                                database=database
                            )
                            cursor = connection.cursor()

                            
                            insert_query = """
                            INSERT INTO logscompletoimages (idobservation, nomedevice, tempo1, tempo2, tempo3, tempo4, tempo5) 
                            VALUES (%s, %s, %s, %s, %s, %s, %s);
                            """
                            cursor.execute(insert_query, (id_media, 'images', Tempo1, Tempo2, Tempo3, Tempo4, Tempo5))
                            
                            
                            connection.commit()
                            print("Dados inseridos no MySQL com sucesso!")

                        except pymysql.MySQLError as db_error:
                            print(f"Erro ao inserir dados no MySQL: {db_error}")

                        finally:
                            if connection:
                                cursor.close()
                                connection.close()
```
-->

<!--
## Lambda-Users-S3 (Python)
* Código da lambda responsável por receber um arquivo em um bucket s3 e enviar para o bucket final

### Configuração dos buckets de origem e de destino
```
from chalice import Chalice

app = Chalice(app_name='lambda-users-s3')
app.debug = True

#Bucket Origem
S3_BUCKET_ORIG = "repo-users-dicom-sa-east-1-904233115303"
#Bucket Destino
S3_BUCKET_DEST = "repo-fog-dicom-sa-east-1-904233115303" #os.environ.get('APP_BUCKET_NAME', '')
```
### Função que recebe o arquivo e faz o upload em seguida
```
try:
        #S3
        s3_client = boto3.client('s3')
    
        # Download do arquivo do S3
        temp_file = "/tmp/" + event.key  #Caminho temporário para armazenar o arquivo
        s3_client.download_file(event.bucket, event.key, temp_file) #bucket, object_name, file_name
        
        # Upload do arquivo pro S3 da camada em nevoa
        s3_client.upload_file(temp_file, S3_BUCKET_DEST, event.key)
        
        print(f'O arquivo foi enviado para o S3')

    except Exception as e:
        print(e)
        print(f'Erro com o envio do arquivo')
```

-->

<!--
## Lambda-Cloud-Bc (JavaScript)
* Código responsável pelas funções que são usadas pelas lambdas para se conectarem a blockchain

### Configuração inicial
```
'use strict';

const express = require('express');
const bodyParser = require('body-parser');
const serverless = require("serverless-http")

const app = express();
app.use(bodyParser.json());

// Setting for Hyperledger Fabric

const { Wallet, Wallets, Gateway, GatewayOptions } = require('fabric-network');
const FabricCAServices = require('fabric-ca-client');
const fs = require('fs');
const path = require('path');
const ccpPath = path.resolve(__dirname, '.',  'connection-org1.json');

const { buildCAClient, registerAndEnrollUser, enrollAdmin } = require('./CAUtil.js');
const { buildCCPOrg1, buildWallet } = require('./AppUtil.js');


// Variaveis
const channelName = 'mychannel';
const chaincodeName = 'mycc';
const mspOrg1 = 'm-YUMWZW4DJNGV5K2MJ6PPUUNB7Y'; //memberid
const org1UserId = 'appUser';

```
### Função GET 'queryallmeasurements'
```
app.get('/queryallmeasurements', async function (req, res) {
    try {
        let ccp = JSON.parse(fs.readFileSync(ccpPath, 'utf8'));
        // Create a new file system based wallet for managing identities.
        const walletPath = path.join(process.cwd(), 'wallet');
    	const wallet = await buildWallet(Wallets, walletPath);    
        
        //build ca client
        const caClient = buildCAClient(FabricCAServices, ccp, 'ca.m-yumwzw4djngv5k2mj6ppuunb7y.n-5ldyibq45vhapchemzvkilage4.managedblockchain.us-east-1.amazonaws.com');
        
        //apos ter as identidades na pasta da wallet
        const identity = await wallet.get('appUser');

        // Criação e conexão do gateway
        const gateway = new Gateway();
        await gateway.connect(ccp, { wallet, identity: 'appUser', discovery: { enabled: false, asLocalhost: true } });

        // Acesso ao canal (network)
        const network = await gateway.getNetwork('mychannel');

        // Acesso ao contrato (smart contract)
        const contract = network.getContract('mycc');

        // Avaliação da transação especificada
        const result = await contract.evaluateTransaction('queryAllSensorMeasurements');
        console.log(`Transaction has been evaluated, result is: ${result.toString()}`);

        // Envio do resultado da transação como resposta
        res.send(`Resultado: ${result.toString()}`);

        // Desconexão do gateway
        await gateway.disconnect();

    } catch (error) {
        console.error(`Failed to evaluate transaction: ${error}`);
        res.status(500).json({ error: error.toString() });
    }
});
```

### Função GET 'queryallfiles'
```
app.get('/queryallfiles', async function (req, res) {
       try {
        let ccp = JSON.parse(fs.readFileSync(ccpPath, 'utf8'));
        // Create a new file system based wallet for managing identities.
        const walletPath = path.join(process.cwd(), 'wallet');
    	const wallet = await buildWallet(Wallets, walletPath);    
        
        //build ca client
        const caClient = buildCAClient(FabricCAServices, ccp, 'ca.m-yumwzw4djngv5k2mj6ppuunb7y.n-5ldyibq45vhapchemzvkilage4.managedblockchain.us-east-1.amazonaws.com');
        
        //apos ter as identidades na pasta da wallet
        const identity = await wallet.get('appUser');

        // Criação e conexão do gateway
        const gateway = new Gateway();
        await gateway.connect(ccp, { wallet, identity: 'appUser', discovery: { enabled: false, asLocalhost: true } });

        // Acesso ao canal (network)
        const network = await gateway.getNetwork('mychannel');

        // Obter o contrato da rede
        const contract = network.getContract('mycc');

        // Avaliar a transação especificada
        const result = await contract.evaluateTransaction('queryAllFiles');
        console.log(`Transação foi avaliada, o resultado é: ${result.toString()}`);
        res.status(200).json({ response: result.toString() });

        // Desconectar do gateway
        await gateway.disconnect();

    } catch (error) {
        console.error(`Falha ao avaliar a transação: ${error}`);
        res.status(500).json({ error: error.message });
    }
});
```
### Função POST 'addmeasurement'
```
app.post('/addmeasurement/', async function (req, res) {
    try {
        let ccp = JSON.parse(fs.readFileSync(ccpPath, 'utf8'));
        // Create a new file system based wallet for managing identities.
        const walletPath = path.join(process.cwd(), 'wallet');
    	const wallet = await buildWallet(Wallets, walletPath);    
        
        //build ca client
        const caClient = buildCAClient(FabricCAServices, ccp, 'ca.m-yumwzw4djngv5k2mj6ppuunb7y.n-5ldyibq45vhapchemzvkilage4.managedblockchain.us-east-1.amazonaws.com');
        
        //apos ter as identidades na pasta da wallet
        const identity = await wallet.get('appUser');

        // Criação e conexão do gateway
        const gateway = new Gateway();
        await gateway.connect(ccp, { wallet, identity: 'appUser', discovery: { enabled: false, asLocalhost: true } });

        // Acesso ao canal (network)
        const network = await gateway.getNetwork('mychannel');

        // Get the contract from the network.
        const contract = network.getContract('mycc');

        // Submit the specified transaction.
        // createCar transaction - requires 5 argument, ex: ('createCar', 'CAR12', 'Honda', 'Accord', 'Black', 'Tom')
        // changeCarOwner transaction - requires 2 args , ex: ('changeCarOwner', 'CAR10', 'Dave')
        //await contract.submitTransaction('createSensorMeasurement', req.body.measurementid, req.body.deviceid, req.body.patientid, req.body.unit, req.body.value1, req.body.value2, req.body.timestamp);
        await contract.submitTransaction('createSensorMeasurement', req.body.id, req.body.deviceId, req.body.patientId, req.body.unit, req.body.value1, req.body.value2, req.body.value3, req.body.timestamp);
        //req.body.deviceType,
        console.log('Transaction has been submitted');
        res.send('Transaction has been submitted');

        // Disconnect from the gateway.
        await gateway.disconnect();

    } catch (error) {
        console.error(`Failed to submit transaction: ${error}`);
        process.exit(1);
    }
})
```

### Função POST 'addfile'
```
app.post('/addfile/', async function (req, res) {
    try {
        let ccp = JSON.parse(fs.readFileSync(ccpPath, 'utf8'));
        // Create a new file system based wallet for managing identities.
        const walletPath = path.join(process.cwd(), 'wallet');
    	const wallet = await buildWallet(Wallets, walletPath);    
        
        //build ca client
        const caClient = buildCAClient(FabricCAServices, ccp, 'ca.m-yumwzw4djngv5k2mj6ppuunb7y.n-5ldyibq45vhapchemzvkilage4.managedblockchain.us-east-1.amazonaws.com');
        
        //apos ter as identidades na pasta da wallet
        const identity = await wallet.get('appUser');

        // Criação e conexão do gateway
        const gateway = new Gateway();
        await gateway.connect(ccp, { wallet, identity: 'appUser', discovery: { enabled: false, asLocalhost: true } });

        // Acesso ao canal (network)
        const network = await gateway.getNetwork('mychannel');

        // Get the contract from the network.
        const contract = network.getContract('mycc');

        // Submit the specified transaction.
        // createCar transaction - requires 5 argument, ex: ('createCar', 'CAR12', 'Honda', 'Accord', 'Black', 'Tom')
        // changeCarOwner transaction - requires 2 args , ex: ('changeCarOwner', 'CAR10', 'Dave')
        await contract.submitTransaction('createFile', req.body.fileid, req.body.hash, req.body.filename, req.body.filetype, req.body.timestamp);
        console.log('Transaction has been submitted');
        res.send('Transaction has been submitted');

        // Disconnect from the gateway.
        await gateway.disconnect();

    } catch (error) {
        console.error(`Failed to submit transaction: ${error}`);
        process.exit(1);
    }
})
```
-->

<!--
## IotPaciente (Python)

* Script responsável pela simulação de envio de dados IoT, além do recebimento e armazenamento posterior dos dados gerados pela simulação.

### Import de dependências

```
import os
import re
import subprocess
import time
import json
import random
import uuid
import threading
import pandas as pd
import pymysql
from faker import Faker
from datetime import datetime, timezone, timedelta
from AWSIoTPythonSDK.MQTTLib import AWSIoTMQTTClient
from concurrent.futures import ThreadPoolExecutor, as_completed
```
### Configuração do banco de dados

```
db_config = {
    'host': 'bancologs.c7kcq6eqamub.sa-east-1.rds.amazonaws.com',
    'user': 'admin',
    'password': 'senha',
    'database': 'lambdalogs'
}
```

### Configurações do Script 

```
fake = Faker()
    TOPICS = [
        'monitoramento/oximetria_pulso',
        'monitoramento/quedas',
        'monitoramento/pressao_arterial',
        'monitoramento/glicemia',
        'monitoramento/temperatura_ambiente',
        'monitoramento/frequencia_cardiaca',
        'monitoramento/frequencia_respiratoria',
        'monitoramento/umidade_relativa',
        'monitoramento/temperatura_corporal',
        'monitoramento/geolocalizacao'
    ]
    NUM_DEVICES_PER_TOPIC = 3200  # Número de devices por tópico
    PUBLISH_INTERVAL = 10  # Intervalo de publicação em segundos
    SIMULATION_DURATION = 1800  # Duração da simulação em segundos

    # Definição do endpoint AWS IoT
    host = 'a19ppd9pj5qumm-ats.iot.sa-east-1.amazonaws.com'

    # Certificados
    rootCAPath = 'AmazonRootCA1 (3).pem'
    privateKeyPath = '5687cd371b0c83b4b2c359c81fde56e0f967877997d2baf43235dc3d38b19b90-private.pem.key'
    certificatePath = '5687cd371b0c83b4b2c359c81fde56e0f967877997d2baf43235dc3d38b19b90-certificate.pem.crt'
```

### Configurações MQTT

```
    mqtt_client = AWSIoTMQTTClient(str(uuid.uuid4()))
    mqtt_client.configureEndpoint(host, 8883)
    mqtt_client.configureCredentials(rootCAPath, privateKeyPath, certificatePath)
    mqtt_client.connect()
```

### Exemplo de mensagem enviada pela função publish_messages
```
message = {
    'dispositivo_id': str(uuid.uuid4()),
    'paciente_id': paciente_id,
    'valor': fake.random_int(min=154, max=154),
    'unidade': 'int',
    'datahora': datetime.now(timezone.utc).strftime('%Y-%m-%dT%H:%M:%S'),
    '_id_': fake.random_int(min=90, max=100),
}
```

### Função que faz os envios de mensagens MQTT com o uso de threads
```
def publish_for_topic(topic, use_alert=False):
        with ThreadPoolExecutor(max_workers=2) as executor:
            publish_func = publish_messages_alert if use_alert else publish_messages
            futures = [executor.submit(publish_func, device_id, topic) for device_id in range(1, NUM_DEVICES_PER_TOPIC + 1)]
            for future in as_completed(futures):
                try:
                    future.result()
                except Exception as e:
                    print(f'Erro na execução do thread: {e}')
```

### Conexão no banco de dados e recuperação dos registros
```
# Conexão com o banco de dados MySQL usando pymysql
    connection = pymysql.connect(**db_config)
    cursor = connection.cursor(pymysql.cursors.DictCursor)

    # Definir o intervalo de tempo para buscar os logs
    end_time = datetime.now(timezone.utc)
    start_time = end_time - timedelta(seconds=SIMULATION_DURATION)

    query = """
        SELECT idobservation, idpaciente, nomedevice, tempo1, tempo2, tempo3, tempo4, tempo5, timestamp_column, valor1, valor2, valor3
        FROM logscompletoiot
        WHERE timestamp_column BETWEEN %s AND %s
    """
    cursor.execute(query, (start_time, end_time))
    logs = cursor.fetchall()

    # Processar os logs obtidos do banco de dados
    all_data = []
    for log in logs:
        all_data.append({
            'IDobservation': log['idobservation'],
            'IDpaciente': log['idpaciente'],
            'NomeDevice': log['nomedevice'],
            'Tempo1': log['tempo1'],
            'Tempo2': log['tempo2'],
            'Tempo3': log['tempo3'],
            'Tempo4': log['tempo4'],
            'Tempo5': log['tempo5'],
            'Timestamp': log['timestamp_column'],
            'Valor1': log['valor1'],
            'Valor2': log['valor2'],
            'Valor3': log['valor3']
        })
```

### Gerando planilha com os dados e finalizando o processo
```
df = pd.DataFrame(all_data)
    df['Tempo1'] = df['Tempo1'].map(lambda x: f"{x:.6f}")
    df['Tempo2'] = df['Tempo2'].map(lambda x: f"{x:.6f}")
    df['Tempo3'] = df['Tempo3'].map(lambda x: f"{x:.6f}")
    df['Tempo4'] = df['Tempo4'].map(lambda x: f"{x:.6f}")
    df['Tempo5'] = df['Tempo5'].map(lambda x: f"{x:.6f}")

    timestamp_str = end_time.strftime('%Y-%m-%d_%H-%M-%S')
    output_excel = os.path.join(output_dir, f'dados_{timestamp_str}.xlsx')
    
    # Salvar o DataFrame como Excel
    df.to_excel(output_excel, index=False)
    print(f"Dados processados e salvos em {output_excel}")
    cont = cont + 1

    # Fechar a conexão com o banco de dados
    cursor.close()
    connection.close()
```

## ImagesUpload (Python)

* Script responsável por enviar imagens para um bucket S3 e, em seguida, recuperar os logs gerados pelo processo.

### Dependencias e configurações de banco de dados
```
import os
import boto3
import time
import json
import re
import subprocess
import pandas as pd
import pymysql
from datetime import datetime, timezone, timedelta
from botocore.exceptions import NoCredentialsError

db_config = {
    'host': 'bancologs.c7kcq6eqamub.sa-east-1.rds.amazonaws.com',
    'user': 'admin',
    'password': '1fiPE9u0p2U9SSOjWZ9h',  
    'database': 'lambdalogs'
}
```

### Funções de envio das imagens das pastas e para o s3
```
 def upload_file_to_s3(file_path, bucket_name, s3_file_name):
        try:
            s3.upload_file(file_path, bucket_name, s3_file_name)
            time.sleep(1)
            print(f'Sucesso: {file_path} foi enviado para {bucket_name}/{s3_file_name}')
        except FileNotFoundError:
            print(f'Erro: O arquivo {file_path} não foi encontrado.')
        except NoCredentialsError:
            print('Erro: Credenciais não encontradas.')

    def upload_images_from_folder(folder_path, bucket_name):
        start_time = datetime.now(timezone.utc)  # Marca o início do upload
        for root, dirs, files in os.walk(folder_path):
            for file in files:
                if file.lower().endswith('.dcm'):  # Filtro para imagens
                    file_path = os.path.join(root, file)
                    s3_file_name = os.path.relpath(file_path, folder_path)
                    upload_file_to_s3(file_path, bucket_name, s3_file_name)
        end_time = datetime.now(timezone.utc)  # Marca o fim do upload
        return start_time, end_time
```

### Função que esvazia o bucket S3
```
def empty_s3_bucket(bucket_name):
        try:
            # Listar todos os objetos no bucket
            response = s3.list_objects_v2(Bucket=bucket_name)
            if 'Contents' in response:
                objects = [{'Key': obj['Key']} for obj in response['Contents']]
                # Excluir todos os objetos
                s3.delete_objects(Bucket=bucket_name, Delete={'Objects': objects})
                print(f"Bucket {bucket_name} esvaziado com sucesso.")
            else:
                print(f"O bucket {bucket_name} já está vazio.")
        except Exception as e:
            print(f'Erro ao esvaziar o bucket: {e}')
```
### Função para pegar os registros gravados no banco de dados
```
 def fetch_logs_from_database(start_time, end_time, output_dir):
        # Adiciona 3 minutos ao tempo final
        end_time += timedelta(minutes=3)
        start_time -= timedelta(minutes=2)

        connection = pymysql.connect(**db_config)
        cursor = connection.cursor(pymysql.cursors.DictCursor)

        query = """
            SELECT idobservation, nomedevice, tempo1, tempo2, tempo3, tempo4, tempo5
            FROM logscompletoimages
            WHERE timestamp_column BETWEEN %s AND %s
        """
        cursor.execute(query, (start_time, end_time))
        logs = cursor.fetchall()

        # Processar os logs obtidos do banco de dados
        all_data = []
        for log in logs:
            all_data.append({
                'IDobservation': log['idobservation'],
                'NomeDevice': log['nomedevice'],
                'Tempo1': log['tempo1'],
                'Tempo2': log['tempo2'],
                'Tempo3': log['tempo3'],
                'Tempo4': log['tempo4'],
                'Tempo5': log['tempo5']
            })

        # Salvar os dados em um arquivo Excel
        df = pd.DataFrame(all_data)

        # Formatar os valores para 6 casas decimais
        df['Tempo1'] = df['Tempo1'].map(lambda x: f"{x:.6f}")
        df['Tempo2'] = df['Tempo2'].map(lambda x: f"{x:.6f}")
        df['Tempo3'] = df['Tempo3'].map(lambda x: f"{x:.6f}")
        df['Tempo4'] = df['Tempo4'].map(lambda x: f"{x:.6f}")
        df['Tempo5'] = df['Tempo5'].map(lambda x: f"{x:.6f}")

        # Criar o caminho do arquivo de saída com base no diretório e timestamp
        timestamp_str = end_time.strftime('%Y-%m-%d_%H-%M-%S')
        output_excel = os.path.join(output_dir, f'dados_{timestamp_str}.xlsx')
        
        # Salvar o DataFrame como Excel
        df.to_excel(output_excel, index=False)
        print(f"Dados processados e salvos em {output_excel}")

        cursor.close()
        connection.close()

```
-->

# Referências
[Implementation API Server for Hyperledger Fabric] (https://kctheservant.medium.com/rework-an-implementation-of-api-server-for-hyperledger-fabric-network-fabric-v2-2-a747884ce3dc)

[Uso da bilbioteca serverless nodejs para AWS Lambda] (https://www.youtube.com/watch?v=jiP45rEOEbA)
