# Camada em Nuvem - SGBD PostgreSQL (Amazon RDS)

## Criando o banco de dados usando o CloudFormation

1. (Arquivo [shdm-item10-rds-hapifhir.yaml](https://github.com/rafaelglima/smarthealth/blob/main/cloudformation-shdm/shdm-item10-rds-hapifhir.yaml))

* Observação: Por questões de custos envolvidos, não foi considerada a replicação do SGBD nesse script do CloudFormation. Posteriormente durante as simulações foi adicionado o recurso via console.

## Importando a Base de Dados do Hapi Fhir

1. (Arquivo: [dbhapifhir.sql](https://github.com/rafaelglima/smarthealth/blob/main/arquivos-hapifhir/dbhapifhir.sql))

* Observação: Essa base foi gerada via dump em uma instalação local do Hapi Fhir via Docker.
* Deve-se verificar o endereço de conexão (DBEndpoint) em Outputs da Stack criada e deve-se conectar a partir do Bastion Host.
* Pode-se copiar o arquivo da base de dados .sql para um bucket S3 e então realizar a importação.

### Instalando cliente no Ubuntu
```
sudo apt install postgresql-client-16
```

### Realizando a conexão
```
psql -h hapifhir.cbm4qokq8wgm.us-east-1.rds.amazonaws.com -p 5432 -d dbhapifhir -U hapifhir
```

### Baixando o arquivo .sql e importando para o banco de dados no RDS

```
aws s3 cp s3://arquivos-shdm/dbhapifhir.sql .
psql -h hapifhir.cbm4qokq8wgm.us-east-1.rds.amazonaws.com -p 5432 -d dbhapifhir -U hapifhir -f dbhapifhir.sql
```

### Alguns comandos possíveis ao conectar via psql:

```
\d : usado para listar todas as tabelas do banco de dados
\d <nome-da-tabela> : mostra as informações sobre a tabela como colunas, indexs e etc
\l : lista todos os banco de dados da conexão
\c <nome-do-banco-de-dados> : usado para mudar para o banco de dados indicado, sem precisar fechar a conexão e iniciar uma nova
\x : formata a saída de uma query
\df : lista todas as procedures do banco
\ef <procedure> : mostra a query que constroe a procedure
\q : para sair
```
# Referências
[Comandos S3 via Cli] (https://docs.aws.amazon.com/pt_br/cli/v1/userguide/cli-services-s3-commands.html)