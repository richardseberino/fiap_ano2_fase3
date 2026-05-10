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

Neste projeto estamos aplicando os conceitos de:
- Edge Computing: pre-processamento dos dados (armazenando em cache os dados e enviando de tempos em tempos para análise)
- Foge Computing: os dados são enviados para um broker MQTT local, próximo ao sensor que é coletado via node-Red e enviado para a nuvem para armazenamento e processamento
- Cloud Computing: o Node-Red esta enviao os dados coletados para um banco de dados serial na nuvem onde os dados são armazenados em grandes quanrtidade e por muito tempo para análises, e exibidos em gráficos. 

Segue o link do video demonstrando as duas entregas funcionando!
<a href="https://www.youtube.com/watch?v=fnNdVI6H_CM"><img src="assets/youtube.png"></a>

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


### Etapa 2: Instalar o Gateway para o WOKWI
Baixa o arquivo apropriado para a sua plataforma / Sistema operacional no site: https://github.com/wokwi/wokwigw/releases

Descompacte o arquivo e execute ele, você deve ter um resultado como a da imagem a seguir:

### Etapa 3: COnfigurando o InfluxDB


### Etapa 4: Configurando Node-RED
Algumas ações são necessárias no Node-REd:

#### Configurando o recebimento do MQTT
Para receber os dados dos sensores do ESP32 vamos precisar se conectar ao broker e ao tópico correto

a) Acesse a URL do node-RED pela url http://localhost:1880

b) Arraste um nó chmado "mqtt-in" para a área em branco do seu diagrama

c) clique duas vezes nele, na tela que abrir use o botão "+" para adicionar um nvoo servidor e faça isso com os dados abaixo:
- server: IP local do seu computador
- portal: 1883
- Client ID: node-rest-test

d) Nas configurações o Mqtt-in, agora deve aparecer seu servidor configurado selecionado. Configure os demais campos conforme segue:
- Action: Subscribe to a single Topic
- topic: dados-medicos
- QoS: 2
- Output: a parsed JSON Objetc

e) confirme a configuração clicando no botão "Done"

#### Formatando a mensagem
Para que os dados que estamos coletando possam ser armazedos corretamente precisamos formata-los. 

a) adicione um nó chamado "Function" na área do seu diagrama

b) Conecte a saída do nó mqtt ao seu nó "function"

c) Clique duas vezes nele para editar. Cole o código abaixo dentro dele e salve com o botão "Done"
```
msg.payload = {
    bpm: msg.payload.bpm,
    temperatura: msg.payload.temp,
    oxigenacao: msg.payload.spo2
};

// Tags ajudam a filtrar os dados depois no Grafana
msg.tags = {
    paciente_id: "paciente_01",
    setor: "UTI_02"
};

return msg;
```

#### Adicionando no node do InfluxDB:
Por padrão a instalação padrão do Node-RED não possui suporte ao influxdb, mas é fácil adicionar esta capacidade, pela própria interface do node-RED.

a) Acesse o menu no topo direito e escolha a opção "Manage palette"

b) No menu vertical na lateral esquerda, selecione "Palette" se já não estiver selecionado

c) nas habas horizontais selecione a opçao "Install"

d) pesquise por "influxdb" e instale com o botão "install" ao lado do item, deve ser o primeiro da lista (node-red-contrib-influxdb)

e) Agora procure na sessão "Storage" o nó "influxdb out" e adicione ao seu diagrama

f) Conecte a saída do nó function ao nó influxdb out que você acabou de adicionar

g) Clique duas vezes no nó do Influxdb para configura-lo. Cllique no botão "+" para adicionar um novo servidor de InfluxDB

h) Preencha os dados do servidor como descrito abaixo e confirme no botão "add":
- name: influxdb
- version: 2.0
- UTL: http://influxdb:8086
- Token: aquele que você salvou na etapa 3
- Connection timeout: 10 segundos
- Verify server certificate: desmarcado

i) Na tela de configuração principal do nó. Garanta que seu servidor esta selecionado e ajuste os demais campos como segue:
- Name: influxdb
- Server: [v2.0] INfluxdb
- Organization: fiap
- Bucket: dados-medicos
- Measurements: sinais_vitais
- Time Precision: Milliseconds (ms)

#### Configurando o Grafana
Para podermos acessar os dados de forma visual, vamos usar o Grafana. 

a) acesse a url do Grafana com seu navegador: http://localhost:3000, as credencias padrão são "admin" para usuário e senha. 

b) clique em "Connections", depois "Data sources", e encontre o InfluxDB na lista e clique nele. 

c) No final da tela de configurações, terá uma sessão chamada "InfluxDB Details". Configure conforme segue:
- Organization: fiap
- token: o mesmo que você coletou na etapa 3
- Default bucket: dados-medicos
- Min time interval: 10s
- Max series: 1000

d) Vá no menu esquerdo em "Dashboards" e depois cliquem no botão "New" e escolha a sub opção "Import". 

e) Arreste o arquivo dashboard.json desse repositório para a parte de cima da tela onde esta escrito "Upload dashboard json file".

f) Confirme a operação clicando no botão "import"


## Executando o código
Certifique-se de que todos os passos no item pre-requisitos foram realizados. 

### 1 - Inicie a coleta de dados com o ESP32
Tudo comça com a coleta de dados na origem, com nosso ESP32. 

a) Acesse o projeto na URL: https://wokwi.com/projects/463648186401713153

b) Ative o Gateway no WOKWI, apertando F1 e selecionando "Enable Private WOKWI IoT Gateway"

c) Edite o arquivo main.py na linha 10, substituindo o valor pelo IP do seu computador na sua rede. Não informe a porta, apenas o IP. 

d) Aperte o Play no diagrama para iniciar o aplicativo. Deixe essa janela do navegador aberta o tempo todo e a vista para não parar a execução. 

### 2 - Acompanhe no Grafna
O Grafana será a ferramenta onde vamos acompanhar os valores coletados na linha do tempo. 

a) Abra o navegador na URL http://localhost:3000, as credencias padrão são "admin" para usuário e senha. 

b) Vá em Dashboards e clique no nome do Dashboard "Monitoramento de Paciente - Sinais Vitais" para abrir

### 3 - Simule variações na coleta
Para ver os dados sendo alterados no Grafana precisamos ajustar os sensores no WOKWI
a) volte na janela onde o WOKWI esta sendo executado

b) Clique duas vezes no sensor DHT022. Ajuste os valores de Humidity (que vale aqui como Oxigenação, qualquer valor abaixo de 95 vai gerar um alerta), Temperature (qualquer valor acima de 37,5 vai gerar um alerta).

c) Para ajustar os batimentos cardiacos clique duas vezes no diagrama no Potenciometro e ajuste os valores. 


## 📁 Estrutura de pastas

Dentre os arquivos e pastas presentes na raiz do projeto, destacam-se:

- **assets**: contém os arquivos relacionados a elementos não estruturados deste repositório, como imagens.

- **README.md**: arquivo que serve como guia e explicação geral sobre o projeto (o mesmo que você está lendo agora).


## 🗃 Histórico de lançamentos

* 0.1.0 - 11/04/2026
    * Versão inicial

## 📋 Licença

<img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/cc.svg?ref=chooser-v1"><img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/by.svg?ref=chooser-v1"><p xmlns:cc="http://creativecommons.org/ns#" xmlns:dct="http://purl.org/dc/terms/"><a property="dct:title" rel="cc:attributionURL" href="https://github.com/agodoi/template">MODELO GIT FIAP</a> por <a rel="cc:attributionURL dct:creator" property="cc:attributionName" href="https://fiap.com.br">Fiap</a> está licenciado sobre <a href="http://creativecommons.org/licenses/by/4.0/?ref=chooser-v1" target="_blank" rel="license noopener noreferrer" style="display:inline-block;">Attribution 4.0 International</a>.</p>