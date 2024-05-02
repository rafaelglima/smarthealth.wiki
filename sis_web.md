# Preparando a instância do sistema web

## Criando a instância via CloudFormation 

1. (Arquivo: [shdm-item16-ec2-sis-cloud.yaml](https://github.com/rafaelglima/smarthealth/blob/main/shdm-item16-ec2-sis-cloud.yaml))

* Antes de criar a stack deve-se criar o par de chaves e definir o mesmo nome que no script do CloudFormation (ex.: shdmkey2)
* Altere a permissão do arquivo shdmkey2.pem com o comando: chmod 400 shdmkey2.pem
* Deve-se criar um role do EC2 com permissão para gerir serviços do AWS e anexar à instância criada

### Preparando a instância

* Instalando pacotes
```
sudo apt update
sudo apt upgrade -y
sudo reboot
```