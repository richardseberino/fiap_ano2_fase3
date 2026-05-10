# FIAP - Faculdade de Informática e Administração Paulista

<p align="center">
<a href="https://www.fiap.com.br/"><img src="assets/logo-fiap.png" alt="FIAP - Faculdade de Informática e Administração Paulista" border="0" width="40%" height="40%"></a>
</p>

<br>

# Ano 2 - Fase 3

## Grupo DRELL

## 👨‍🎓 Integrantes:
- <a href="https://www.linkedin.com/in/richard-marques-26b3a14/">Richard</a>
- <a href="https://www.linkedin.com/in/luis-fernando-dos-santos-costa-b69894365/">Luis</a>

## 👩‍🏫 Professores:
### Tutor(a)
- <a href="https://github.com/leoruiz197">Leo Ruiz</a>
### Coordenador(a)
- <a href="https://www.linkedin.com/in/andregodoichiovato/">Andre Godoi</a>


## 📜 Descrição

Este repositório contém os arquivos solicitados para a etapa de criação de um componente ESP32 com sensores para capturar dados da saúdo de pacientes e envia-los uma base serial para análise.

![Demonstração do Projeto](./assets/home.png)

Neste projeto estamos aplicando os conceitos de:
- Edge Computing: pre-processamento dos dados (armazenando em cache os dados e enviando de tempos em tempos para análise)
- Fog Computing: os dados são enviados para um broker MQTT local, próximo ao sensor que é coletado via node-Red e enviado para a nuvem para armazenamento e processamento
- Cloud Computing: o Node-Red esta enviao os dados coletados para um banco de dados serial na nuvem onde os dados são armazenados em grandes quanrtidade e por muito tempo para análises, e exibidos em gráficos. 

PS: Aqui usamos um Grafana e um InxfluxDB rodando via container / Docker para simular um provedor de Cloud. 

Segue o link do video demonstrando o projeto funcionando!
<a href="https://www.youtube.com/watch?v=h8PI2iubEm8"><img src="assets/youtube.png"></a>

## Requisitos: Preparando a infraestrutura
Para rodar este código você vai precisar:
- Uma conta no WOKI (httpss://wokwi.com)
- Docker instalado na máquina para executar a infra (Mqtt server, Node-RED, influxdb e Grafana)
- Wokwi Gateway (utilitário para conectar o WOKI web na sua rede local)

### Etapa 1: Subindo a infraestrutura
Execute o comando abaixo a partir da raiz do repositório que você baixou:
```
docker-compose up 
```

Para checar se sua infra esta funcionando, rode o comando abaixo:
```
docker ps
```

Você deve ter um resultado como o da imagem a seguir:
![resultado da execução](./assets/docker-setup1.png)

### Etapa 2: Instalar o Gateway para o WOKWI
Baixa o arquivo apropriado para a sua plataforma / Sistema operacional no site: https://github.com/wokwi/wokwigw/releases

Descompacte o arquivo e execute ele, você deve ter um resultado como a da imagem a seguir:
![Gateway WOKWI rodando](./assets/wokwi-gateway.png)


### Etapa 3: Configurando o InfluxDB
Uma vez que a infraestrutura do nosso projeto esta em execução vamos acessar a console do InfluxDB para fazer a configuração inicial.
a) acesse a URL http://localhost:8086 para o primeiro setup. Informe os valores a seguir:
- username: fiap
- password: fiap@1234
- initial organization name: fiap
- initial bucket name: dados-medicos

![Console inicial do InfluxDB](./assets/setup-influxdb.png)

b) Nesta tela será gerado um token para as integrações futuras. Armazene esse valor em lugar seguro para uso posterior. 
![Token InfluxDB](./assets/influxdb-token.png)


### Etapa 4: Configurando Node-RED
Algumas ações são necessárias no Node-REd:

#### 4.1 - Configurando o recebimento do MQTT
Para receber os dados dos sensores do ESP32 vamos precisar se conectar ao broker e ao tópico correto

a) Acesse a URL do node-RED pela url http://localhost:1880

b) Arraste um nó chmado "mqtt-in" para a área em branco do seu diagrama. Clique duas vezes nele, na tela que abrir use o botão "+" para adicionar um novo servidor
![Setup Inicial Nó MQTT](./assets/nodered-mqtt-setup1.png)

c) Faça isso com os dados abaixo:
- server: IP local do seu computador
- portal: 1883
- Client ID: node-rest-test
![Setup Servidor MQTT](./assets/nodered-mqtt-setup2.png)

d) Nas configurações o Mqtt-in, agora deve aparecer seu servidor configurado selecionado. Configure os demais campos conforme segue:
- Action: Subscribe to a single Topic
- topic: dados-medicos
- QoS: 2
- Output: a parsed JSON Objetc
![Setup integração MQTT](./assets/nodered-mqtt-setup3.png)

e) confirme a configuração clicando no botão "Done"

#### 4.2 - Formatando a mensagem
Para que os dados que estamos coletando possam ser armazedos corretamente precisamos formata-los. 

a) adicione um nó chamado "Function" na área do seu diagrama

b) Conecte a saída do nó mqtt ao seu nó "function"

c) Clique duas vezes nele para editar. Cole o código abaixo dentro dele e salve com o botão "Done"
```
msg.payload = {
    bpm: msg.payload.bpm,
    temperatura: msg.payload.temp,
    oxigenacao: msg.payload.oxi
};

// Tags ajudam a filtrar os dados depois no Grafana
msg.tags = {
    paciente_id: "paciente_01",
    setor: "UTI_02"
};

return msg;
```
![Setup Fnction](./assets/nodered-function.png)


#### 4.3 - Adicionando no node do InfluxDB:
Por padrão a instalação padrão do Node-RED não possui suporte ao influxdb, mas é fácil adicionar esta capacidade, pela própria interface do node-RED.

a) Acesse o menu no topo direito e escolha a opção "Manage palette"
![Gerenciando Nós](./assets/nodered-influx-setup1.png)

b) No menu vertical na lateral esquerda, selecione "Palette" se já não estiver selecionado

c) nas habas horizontais selecione a opçao "Install"

d) pesquise por "influxdb" e instale com o botão "install" ao lado do item, deve ser o primeiro da lista (node-red-contrib-influxdb)
![Instalação do Node InfluxDB](./assets/nodered-influx-setup2.png)

e) Agora procure na sessão "Storage" o nó "influxdb out" e adicione ao seu diagrama

f) Conecte a saída do nó function ao nó influxdb out que você acabou de adicionar

g) Clique duas vezes no nó do Influxdb para configura-lo. Cllique no botão "+" para adicionar um novo servidor de InfluxDB
![Setup Node InfluxDB](./assets/nodered-influx-setup3.png)

h) Preencha os dados do servidor como descrito abaixo e confirme no botão "add":
- name: influxdb
- version: 2.0
- UTL: http://influxdb:8086
- Token: aquele que você salvou na etapa 3
- Connection timeout: 10 segundos
- Verify server certificate: desmarcado
![Setup Servidor InfluxDB](./assets/nodered-influx-setup4.png)

i) Na tela de configuração principal do nó. Garanta que seu servidor esta selecionado e ajuste os demais campos como segue:
- Name: influxdb
- Server: [v2.0] INfluxdb
- Organization: fiap
- Bucket: dados-medicos
- Measurements: sinais_vitais
- Time Precision: Milliseconds (ms)
![Setup Node InfluxDB](./assets/nodered-influx-setup5.png)

#### 4.4 - Configurando o Grafana
Para podermos acessar os dados de forma visual, vamos usar o Grafana. 

a) acesse a url do Grafana com seu navegador: http://localhost:3000, as credencias padrão são "admin" para usuário e senha. 

b) clique em "Connections", depois "Data sources", e encontre o InfluxDB na lista e clique nele. 
![Configuração DataSources Grafana](./assets/grafana-setup1.png)


c) No final da tela de configurações, terá uma sessão chamada "InfluxDB Details". Configure conforme segue:
- Organization: fiap
- token: o mesmo que você coletou na etapa 3
- Default bucket: dados-medicos
- Min time interval: 10s
- Max series: 1000
![Configuração DataSources Grafana](./assets/grafana-setup2.png)

d) Vá no menu esquerdo em "Dashboards" e depois cliquem no botão "New" e escolha a sub opção "Import". 
![Configuração Dashboards Grafana](./assets/grafana-setup3.png)

e) Arreste o arquivo dashboard.json desse repositório para a parte de cima da tela onde esta escrito "Upload dashboard json file".
![Configuração Dashboards Grafana](./assets/grafana-setup4.png)

f) Confirme a operação clicando no botão "import"
![Configuração Dashboards Grafana](./assets/grafana-setup5.png)

## Executando o código
Certifique-se de que todos os passos no item pre-requisitos foram realizados. 

### 1 - Inicie a coleta de dados com o ESP32
Tudo comça com a coleta de dados na origem, com nosso ESP32. 

a) Acesse o projeto na URL: https://wokwi.com/projects/463648186401713153

b) Ative o Gateway no WOKWI, apertando F1 e selecionando "Enable Private WOKWI IoT Gateway"
![Configuração de Conectividade do WOKWI com rede local](./assets/wokwi-setup1.png)

c) Edite o arquivo main.py na linha 10, substituindo o valor pelo IP do seu computador na sua rede. Não informe a porta, apenas o IP. 
![Ajustge do endereço IP do MQTT Local](./assets/wokwi-setup2.png)

d) Aperte o Play no diagrama para iniciar o aplicativo. Deixe essa janela do navegador aberta o tempo todo e a vista para não parar a execução. 
![Rodando o dispositivo IoT](./assets/wokwi-setup3.png)

### 2 - Acompanhe no Grafna
O Grafana será a ferramenta onde vamos acompanhar os valores coletados na linha do tempo. 

a) Abra o navegador na URL http://localhost:3000, as credencias padrão são "admin" para usuário e senha. 

b) Vá em Dashboards e clique no nome do Dashboard "Monitoramento de Paciente - Sinais Vitais" para abrir
![Abrindo Dashboard Grafana](./assets/grafana-run1.png)

### 3 - Simule variações na coleta
Para ver os dados sendo alterados no Grafana precisamos ajustar os sensores no WOKWI
a) volte na janela onde o WOKWI esta sendo executado

b) Clique duas vezes no sensor DHT022. Ajuste os valores de Humidity (que vale aqui como Oxigenação, qualquer valor abaixo de 95 vai gerar um alerta), Temperature (qualquer valor acima de 37,5 vai gerar um alerta).
![Ajustando Oxigenação e Temperatura do corpo](./assets/ajuste-sensor1.png)

c) Para ajustar os batimentos cardiacos clique duas vezes no diagrama no Potenciometro e ajuste os valores. 
![Ajustando Batimentos cardiacos](./assets/ajuste-sensor2.png)

d) O resutlado dos ajustes devem refletir no Dashboard do Grafana
![Resultados on-line](./assets/grafana-run2.png)


## 📁 Estrutura de pastas

Dentre os arquivos e pastas presentes na raiz do projeto, destacam-se:

- **assets**: contém os arquivos relacionados a elementos não estruturados deste repositório, como imagens.

- **README.md**: arquivo que serve como guia e explicação geral sobre o projeto (o mesmo que você está lendo agora).


## 🗃 Histórico de lançamentos

* 0.1.0 - 11/04/2026
    * Versão inicial

## 📋 Licença

<img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/cc.svg?ref=chooser-v1"><img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/by.svg?ref=chooser-v1"><p xmlns:cc="http://creativecommons.org/ns#" xmlns:dct="http://purl.org/dc/terms/"><a property="dct:title" rel="cc:attributionURL" href="https://github.com/agodoi/template">MODELO GIT FIAP</a> por <a rel="cc:attributionURL dct:creator" property="cc:attributionName" href="https://fiap.com.br">Fiap</a> está licenciado sobre <a href="http://creativecommons.org/licenses/by/4.0/?ref=chooser-v1" target="_blank" rel="license noopener noreferrer" style="display:inline-block;">Attribution 4.0 International</a>.</p>