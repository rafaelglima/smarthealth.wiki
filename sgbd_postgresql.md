# Camada em Nuvem - SGBD PostgreSQL (Amazon RDS)

## Criando o banco de dados usando o CloudFormation

1. (Arquivo [shdm-item3-iot-device-simulator.template](https://github.com/rafaelglima/smarthealth/blob/main/shdm-item3-iot-device-simulator.template))

* Verificar o site oficial e pode-se baixar o Implementation Guide e Template CloudFormation



## Importando a Base de Dados do Hapi Fhir

* Observação: Essa base foi gerada via dump em uma instalação local do Hapi Fhir via Docker.

## Alguns comandos possíveis ao conectar via psql:

```
\d : usado para listar todas as tabelas do banco de dados
\d <nome-da-tabela> : mostra as informações sobre a tabela como colunas, indexs e etc
\l : lista todos os banco de dados da conexão
\c <nome-do-banco-de-dados> : usado para mudar para o banco de dados indicado, sem precisar fechar a conexão e iniciar uma nova
\x : formata a saída de uma query
\df : lista todas as procedures do banco
\ef <procedure> : mostra a query que constroe a procedure
```
# Referências
[Iot Device Simulator] (https://aws.amazon.com/solutions/implementations/iot-device-simulator/)