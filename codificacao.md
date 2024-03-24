# Codificação

## Lambda-IoT (Python)

```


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
