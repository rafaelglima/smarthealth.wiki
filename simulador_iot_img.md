# Simulador IoT

## Criar a Stack com a Instância EC2 para rodar os Simuladores em Linguagem Python Criados

1. (Arquivo [shdm-item3-iot-device-simulator-ec2](https://github.com/rafaelglima/smarthealth/blob/main/cloudformation-shdm/shdm-item3-iot-device-simulator-ec2.yaml))

2. (Arquivo [iotpaciente.py](https://github.com/rafaelglima/smarthealth/blob/main/scripts-ingestao/iotpaciente.py))

Observação: Pode-se alterar a quantidade de dispositivos, intervalo de envio e tempo total das simulações.

<!-- ## Criar a Stack com o Template do IoT Device Simulator 

1. (Arquivo [shdm-item3-iot-device-simulator.template](https://github.com/rafaelglima/smarthealth/blob/main/shdm-item3-iot-device-simulator.template))

* Verificar o site oficial e pode-se baixar o Implementation Guide e Template CloudFormation
* Durante o processo de criar a stack no CloudFormation adicione o e-mail que terá o acesso à Console Web.
* Após a criação lembre-de criar os tipos de dispositivos IoT
* Em seguida poderá criar uma Simulação (Limite de dispositivos é 100 por simulação, porém pode-se criar diversas simulações e executá-las ao mesmo tempo)
-->

## Criando os tipos de dispositivos IoT

### Dispositivos de Sinais Vitais
* Frequência Cardíaca
* Frequência Respiratória
* Pressão Arterial
* Temperatura Corporal

### Outros Dispositivos
* Oximetria de Pulso
* Glicemia
* Geolocalização
* Quedas
* Umidade Relativa
* Temperatura Ambiente

# Script para Ingestão de Imagens

* Esse script em Python é responsável pelo envio de imagens para a camada em névoa.
2. (Arquivo [imagesupload.py](https://github.com/rafaelglima/smarthealth/blob/main/scripts-ingestao/imagesupload.py))

Observação: O envio durante as simulações foi realizado a parte da VM EC2 criada.

<!-- # Referências -->
<!-- [Iot Device Simulator] (https://aws.amazon.com/solutions/implementations/iot-device-simulator/) -->