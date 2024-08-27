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
## AWS Metrics ( Python ) 
### Import de bibliotecas
```
import boto3
from datetime import datetime
import pandas as pd
import plotly.graph_objects as go
from plotly.subplots import make_subplots
```
### Função para resgatar as métricas existentes
* São ao todos 3 funções semelhantes que resgatam as métricas das lambdas, do EC2 e do RDS
```
def get_lambda_metrics(function_name, metric_name, start_time, end_time):
    try:
        response = cloudwatch.get_metric_statistics(
            Namespace='AWS/Lambda',
            MetricName=metric_name,
            Dimensions=[
                {
                    'Name': 'FunctionName',
                    'Value': function_name
                },
            ],
            StartTime=start_time,
            EndTime=end_time,
            Period=300, 
            Statistics=['Average']
        )
        return response['Datapoints']
    except Exception as e:
        print(f"Erro ao obter métricas para {function_name} na métrica {metric_name}: {e}")
        return []
```
### Listagem das métricas escolhidas e definição do intervalo de tempo no qual as metricas serão resgatadas
```
# Define o período de tempo específico
start_time = datetime(2024, 8, 23, 0, 0, 0)
end_time = datetime(2024, 8, 23, 23, 59, 59)

print(f"Coletando métricas para o período de {start_time} a {end_time}")

# Lista todas as funções Lambda
functions = lambda_client.list_functions()

# Lista todas as instâncias EC2
instances = ec2_client.describe_instances()
instance_ids = [instance['InstanceId'] for reservation in instances['Reservations'] for instance in reservation['Instances']]

# Lista todas as instâncias RDS
rds_instances = rds_client.describe_db_instances()
rds_instance_ids = [db_instance['DBInstanceIdentifier'] for db_instance in rds_instances['DBInstances']]

# Métricas que queremos obter para Lambda, EC2 e RDS
lambda_metrics = [
    'ConcurrentExecutions',
    'Invocations',
    'PostRuntimeExtensionsDuration',
    'Duration',
    'Throttles',
    'Errors'
]

ec2_metrics = [
    'DiskReadBytes',
    'NetworkPacketsIn',
    'NetworkPacketsOut',
    'CPUUtilization',
    'NetworkIn',
    'NetworkOut'
]

rds_metrics = [
    'CPUUtilization',
    'ReadLatency',
    'ReadThroughput',
    'WriteLatency',
    'WriteThroughput'
]

# Dicionário para armazenar os dados
data = {
    'ResourceType': [],
    'ResourceId': [],
    'MetricName': [],
    'Timestamp': [],
    'Average': []
}
```
### Obtendo as métricas
* Novamente serão 3 funções semelhantes que pegam as métricas correspondentes
```
for function in functions['Functions']:
    function_name = function['FunctionName']
    print(f"Função Lambda: {function_name}")
    for metric in lambda_metrics:
        print(f"Coletando dados para {metric}")
        data_points = get_lambda_metrics(function_name, metric, start_time, end_time)
        if not data_points:
            print(f"Nenhum dado encontrado para {function_name} na métrica {metric}")
        for data_point in data_points:
            data['ResourceType'].append('Lambda')
            data['ResourceId'].append(function_name)
            data['MetricName'].append(metric)
            data['Timestamp'].append(data_point['Timestamp'].replace(tzinfo=None))  
            data['Average'].append(data_point.get('Average', 'N/A'))
```
### Criando um DataFrame
```
# Cria um DataFrame a partir dos dados
df = pd.DataFrame(data)

# Ordena o DataFrame por Timestamp
df = df.sort_values(by='Timestamp')
```
### Gerando planilhas e gráficos 
```
# Verifica se o DataFrame está vazio
if not df.empty:
    try:
        # Salva o DataFrame em uma planilha Excel
        df.to_excel('cloudwatch_metrics.xlsx', index=False)
        print("Métricas salvas na planilha 'cloudwatch_metrics.xlsx'")
        
        # Cria um gráfico interativo com Plotly para funções Lambda
        fig_lambda = make_subplots(specs=[[{"secondary_y": True}]])

        # Adiciona as linhas ao gráfico com eixos y secundários quando necessário
        for function_name in df[df['ResourceType'] == 'Lambda']['ResourceId'].unique():
            function_df = df[(df['ResourceType'] == 'Lambda') & (df['ResourceId'] == function_name)]
            for metric in function_df['MetricName'].unique():
                metric_data = function_df[function_df['MetricName'] == metric]
                fig_lambda.add_trace(
                    go.Scatter(
                        x=metric_data['Timestamp'],
                        y=metric_data['Average'],
                        name=f"{function_name} - {metric}"
                    ),
                    secondary_y=metric_data['Average'].max() > 1000  # Define como eixo y secundário se o valor máximo for maior que 1000
                )

        fig_lambda.update_layout(
            title_text="Métricas do CloudWatch para Funções Lambda",
            xaxis_title="Timestamp",
            yaxis_title="Media",
            legend_title_text="Métricas",
            legend=dict(orientation='h', yanchor='bottom', y=1.02, xanchor='right', x=1)
        )

        fig_lambda.update_yaxes(title_text="Media", secondary_y=False)
        fig_lambda.update_yaxes(title_text="Valores Grandes", secondary_y=True)

        # Salva o gráfico interativo como um arquivo HTML
        fig_lambda.write_html('lambda_metrics_graph.html')
        fig_lambda.show()
```
## Graph Generator ( Python )
### Import de bibliotecas
```
import pandas as pd
import plotly.express as px
import numpy as np
```
### Leitura da planilha de dados
```
# Escolha e leitura do arquivo .xlsx
file_path = 'output.xlsx'
df = pd.read_excel(file_path)

# Transformação do formato timedelta da planilha para segundos
def timedelta_to_seconds(td_str):
    td_str = td_str.strip()
    return pd.to_timedelta(td_str).total_seconds()
```
### Formatação dos dados e dos gráficos
```
# Converte os valores das colunas Tempo para segundos e armazena em uma nova coluna.
df['Tempo1_seconds'] = df['Tempo1'].apply(timedelta_to_seconds)
df['Tempo2_seconds'] = df['Tempo2'].apply(timedelta_to_seconds)
df['Tempo3_seconds'] = df['Tempo3'].apply(timedelta_to_seconds)

# Normalizar os valores do eixo x para o intervalo [0, 1]
x_normalized = np.linspace(0, 1, len(df))
df['x_normalized'] = x_normalized
```
### Geração dos gráficos 
```
# Gráfico para Tempo1
fig1 = px.line(df, x='x_normalized', y='Tempo1_seconds', title='Gráfico de Linha para Tempo1', labels={'x_normalized': 'Hora', 'Tempo1_seconds': 'Tempo (segundos)'})
fig1.update_layout(legend_title_text='Tempo1')
fig1.show()

# Gráfico para Tempo2
fig2 = px.line(df, x='x_normalized', y='Tempo2_seconds', title='Gráfico de Linha para Tempo2', labels={'x_normalized': 'Hora', 'Tempo2_seconds': 'Tempo (segundos)'})
fig2.update_layout(legend_title_text='Tempo2')
fig2.show()

# Gráfico para Tempo3
fig3 = px.line(df, x='x_normalized', y='Tempo3_seconds', title='Gráfico de Linha para Tempo3', labels={'x_normalized': 'Hora', 'Tempo3_seconds': 'Tempo (segundos)'})
fig3.update_layout(legend_title_text='Tempo3')
fig3.show()
```
## Iot Device Simulator ( Python )
### Import de bibliotecas
```
import time
import json
import uuid
import threading
from faker import Faker
from datetime import datetime, timezone
from AWSIoTPythonSDK.MQTTLib import AWSIoTMQTTClient
from concurrent.futures import ThreadPoolExecutor, as_completed
```
### Configurações Iniciais e certificados
```
# Configurações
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
NUM_DEVICES_PER_TOPIC = 1600  # Número de devices por topico
PUBLISH_INTERVAL = 25  # Intervalo de publicação em segundos
SIMULATION_DURATION = 3600  # Duração da simulação em segundos

# Definição do endpoint
host = 'a2sryy6dg4nuu6-ats.iot.us-east-1.amazonaws.com' 

# Certificados
rootCAPath = 'AmazonRootCA1.pem'
privateKeyPath = '1dea09b759d5f171118d55135572278ba07ff68c237584505dc46b12f911f89f-private.pem.key'
certificatePath = '1dea09b759d5f171118d55135572278ba07ff68c237584505dc46b12f911f89f-certificate.pem.crt'
```
### Configurações MQTT
```
# Inicializa o cliente MQTT
mqtt_client = AWSIoTMQTTClient(str(uuid.uuid4()))
mqtt_client.configureEndpoint(host, 8883)
mqtt_client.configureCredentials(rootCAPath, privateKeyPath, certificatePath)

# Configurações do MQTT
mqtt_client.configureAutoReconnectBackoffTime(1, 32, 20)
mqtt_client.configureOfflinePublishQueueing(-1)  
mqtt_client.configureDrainingFrequency(2)  
mqtt_client.configureConnectDisconnectTimeout(10)  
mqtt_client.configureMQTTOperationTimeout(10)  

# Conecta ao AWS IoT Core
mqtt_client.connect()
print("Conectado ao AWS IoT")
```
### Publicação das mensagens usando o recurso de threading
```
# Publica uma mensagem JSON simulada para um dispositivo específico em um determinado tópico MQT
def publish_messages(device_id, topic):
    message = {
        'dispositivo_id': str(uuid.uuid4()),
        'paciente_id': fake.random_int(min=1, max=1000),
        'valor': fake.random_int(min=90, max=100),
        'unidade': '%',
        'datahora': datetime.now(timezone.utc).strftime('%Y-%m-%dT%H:%M:%S'),
        '_id_': fake.random_int(min=90, max=100),
        'valorPAD': fake.random_int(min=90, max=100),
        'valorPAS': fake.random_int(min=90, max=100),
        'valorLATITUDE': fake.random_int(min=0, max=90),
        'valorLONGITUDE': fake.random_int(min=0, max=180),
        'valorPRECISAO': fake.random_int(min=0, max=5),
    }

    try:
        mqtt_client.publish(topic, json.dumps(message), 1) # Publica a mensagem no tópico MQTT
        print(f'Dispositivo {device_id} publicou no tópico {topic}:', message)
    except Exception as e:
        print(f'Erro ao publicar mensagem para dispositivo {device_id} no tópico {topic}: {e}')

# Publica mensagens para todos os dispositivos simulados em um tópico específico usando threads.
def publish_for_topic(topic):
    with ThreadPoolExecutor(max_workers=2) as executor:  # Limita o número de threads simultâneas
        futures = [executor.submit(publish_messages, device_id, topic) for device_id in range(1, NUM_DEVICES_PER_TOPIC + 1)]
        for future in as_completed(futures):
            try:
                future.result()  # Captura exceções se ocorrerem durante a execução
            except Exception as e:
                print(f'Erro na execução do thread: {e}')

start_time = time.time()

# Publica mensagens para todos os dispositivos em todos os tópicos
while time.time() - start_time < SIMULATION_DURATION:
    topic_threads = []
    for topic in TOPICS:
        thread = threading.Thread(target=publish_for_topic, args=(topic,))
        thread.start()
        topic_threads.append(thread)
    
    for thread in topic_threads:
        thread.join()  # Aguarda todos os threads de tópicos terminarem
    
    time.sleep(PUBLISH_INTERVAL)
```
### Disconecta após finalizar as simulações
```
# Desconecta após a simulação
mqtt_client.disconnect()
print('Dispositivos desconectados.')
```
## Logs Downloader ( Shell Script )
* Esse script é iniciado pelo prompt de comando usando o comando ./logs_downloader.sh
### Configuração inicial do intervalo de tempo a ser utilizado
```
DATE="2024-08-23"
START_TIME=$(date -d "$DATE 00:00:00" +%s000)
END_TIME=$(date -d "$DATE 23:59:59" +%s000)
OUTPUT_DIR="logs-$DATE"

echo "Baixando logs de todos os grupos para o dia $DATE..."

# Criar diretório de saída
mkdir -p "$OUTPUT_DIR"
```
### Listando, limpando e fazendo os downloads dos logs no intervalo escolhido
```
# Listar todos os grupos de logs
LOG_GROUPS=$(aws logs describe-log-groups --query 'logGroups[*].logGroupName' --output text)

for LOG_GROUP_NAME in $LOG_GROUPS; do
  # Remove possíveis espaços extras e caracteres especiais dos nomes dos grupos
  CLEAN_LOG_GROUP_NAME=$(echo "$LOG_GROUP_NAME" | sed 's/[^a-zA-Z0-9]/_/g')
  OUTPUT_FILE="$OUTPUT_DIR/${CLEAN_LOG_GROUP_NAME}.json"
  
  echo "Baixando logs do grupo $LOG_GROUP_NAME..."

  # Baixar logs e salvar em formato JSON
  MSYS_NO_PATHCONV=1 aws logs filter-log-events \
    --log-group-name "$LOG_GROUP_NAME" \
    --start-time $START_TIME \
    --end-time $END_TIME \
    --output json > "$OUTPUT_FILE"

done

echo "Todos os logs salvos no diretório $OUTPUT_DIR"
```



 

# Referências
[Implementation API Server for Hyperledger Fabric] (https://kctheservant.medium.com/rework-an-implementation-of-api-server-for-hyperledger-fabric-network-fabric-v2-2-a747884ce3dc)

[Uso da bilbioteca serverless nodejs para lambda] (https://www.youtube.com/watch?v=jiP45rEOEbA)
