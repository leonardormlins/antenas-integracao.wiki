# 1. Source Control Mgmt
Para o versionamento e controle do código fonte, está sendo utilizadas as tecnologias GIT e GITHUB:

 

# 2. Cloud
A aplicação está sendo hospedada em um servidor atravez do Google Cloud.
#### Instalação e configuração da máquina virtual no Google Cloud
##### 1. Criar uma instância de VM do Debian 9 no GoogleCloud;
Ao colocar a instância em execução, o acesso à VM é feito por SSH pela própria página do googleCloud onde é aberto um terminal. É através desse terminal que serão feitos os passos a seguir para configuração do ambiente e deploy do projeto.
##### 2. Instalar os pacotes no Debian 9:
* Instalar GIT - **sudo apt-get install git**
* Instalar o Docker;
* Instalar o docker-compose;

 

##### 3. Habilitar o Acesso por HTTP:
* Abrir o GoogleCloud Console;
* Em recursos, clicar em **Compute Engine**;
* Clicar no nome da Instância da VM criada;
* Na parte superior, clicar em **Editar**;
* Rolar a página para baixo e em **Firewalls**, marcar a opção **Permitir Tráfego HTTP**;
* Na política de controle do Firewall, liberar as portas 8080 a 8089, 5000, 9000 e 9990;

 

# 3. Containers
A inicialização e controle dos containers é realizado através do docker-compose. Para isso foi criado um arquivo docker-compose.yml na pasta "/etc/antenasdocker/". O conteúdo do docker-compose.yml é o seguinte:

 

` version: "2"` <br>
` services:`<br>
`   webserver:`<br>
`     build:`<br>
`       context: .`<br>
`       dockerfile: Dockerfile_tomcat`<br>
`     container_name: webServer_antenas`<br>
`     ports:`<br>
`       - "8080:8081"`<br>
`       - "8085:8080"`<br>
`     volumes:`<br>
`       - /var/dockerVolumes/jenkins/workspace/antenas-ci/build/libs:/usr/local/tomcat/webapps`<br>
`     depends_on:`<br>
`       - jenkins`<br>
`       - mongo`<br>
`     command: java -jar ./usr/local/tomcat/webapps/antenas-ci.jar`<br>
`     restart: always`<br>
`     `<br>
`   jenkins:`<br>
`     image: jenkins/jenkins:lts`<br>
`     container_name: jenkins_antenas`<br>
`     ports:`<br>
`       - "5000:5000"`<br>
`       - "8082:8080"`<br>
`     volumes:`<br>
`       - /var/dockerVolumes/jenkins/:/var/jenkins_home`<br>
`     restart: always`<br>
`     `<br>
`   mongo:`<br>
`     image: mongo`<br>
`     container_name: mongo_antenas`<br>
`     environment:`<br>
`       MONGO_INITDB_ROOT_USERNAME: root`<br>
`       MONGO_INITDB_ROOT_PASSWORD: 12345678`<br>
`     restart: always`<br>
`   mongo-express:`<br>
`     image: mongo-express`<br>
`     container_name: mongoExrpess_antenas`<br>
`     depends_on:`<br>
`       - mongo`<br>
`     restart: always`<br>
`     ports:`<br>
`       - "8081:8081"`<br>
`     environment:`<br>
`       ME_CONFIG_MONGODB_ADMINUSERNAME: root`<br>
`       ME_CONFIG_MONGODB_ADMINPASSWORD: 12345678`<br>
`       `<br>
`   portainer:`<br>
`     image: portainer/portainer`<br>
`     container_name: portainer_antenas`<br>
`     restart: always`<br>
`     ports:`<br>
`       - "9000:9000"`<br>
`       - "8083:8000"`<br>
`     volumes: `<br>
`       - /var/run/docker.sock:/var/run/docker.sock`<br>
`       - /var/dockerVolumes/portainer:/data portainer/portainer`<br>

 

Com esse docker-compose foram criados os seguintes containers:
### 1. Container webServer_antenas
 Necessário para rodar a aplicação e torná-la disponível na web. Este servidor trata-se de um tomcat versão 8.0 e será substituído por um wildfly em uma futura srpint. A aplicação é disponibilizada na porta 8080;
### 2. Container Mongodb 
Utilizado como banco de dados da aplicação internamente através da porta padrão 27017;
### 3. Container MongodbExpress 
Para administração interativa do Mongodb pela porta 8081;
### 4. Conainer Jenkins 
Responsável pelo Continuous Integration. Realiza o deploy automático da aplicação no servidor fazendo o build para que o container "webserver-antenas" execute a aplicação. A administração do jenkins é feita através da porta 8082;

 

##### 4.1. Comunicação do Github para o Jenkins
A comunicação entre o Github e o Jenkins ocorre em função de uma API. 
Depois do item anterior, é necessário configurar o Github para enviar uma requisição para o Jenkins em nosso servidor. Isso é feito seguindo os seguintes passos:
1. Acessar o projeto no Github;
1. Clicar em **Settings**;
1. Clicar em **Webhooks**;
1. Clicar em **Add**;
1. Em **Payload Url**, inserir: http://_Ip_do_Servidor:_porta_Jenkins_>/github-webhook/
1. Em **Content Type** escolher **application/json**;
1. Logo abaixo marcar a opção **Send me everything**; em uma pasta que também é um volume do container antenas-server.

 

##### 4.2. Configurar o Jenkins com a API do github
1. Abrir o Jenkins;
1. Clicar no nome do Projeto;
1. Clicar em Configurar;
1. Na Aba **Trigger de builds**, marcar a opção "**GitHub hook trigger for GITScm polling**";
1. Na aba **Gerenciamento de código fonte**, em credentials adicionar a credencial do github;

 

### Inicialização dos containers
A inicialização automática dos continers é configurada executando o comando:

 

`cronjob -e`

 

Será aberto um arquivo de texto e no final deve-se acrescentar:

 

`@reboot docker-comopse up -d`

 

## 4. Continuous Integration
Para o continuous Integration foi escolhido o Jenkins que após um commit no github, é feito um deploy de um arquivo .jar em um volume compartilhado com o container webserver que é responsável por rodar a aplicação.

 

## 5. Collaboration
Para a colaboração entre os integrantes do time está sendo utilizado o Trello, e o próprio github para compartilhamento de informações e distribuição das tarefas;

 

# 6. Monitoring

 

Estão sendo utilizadas as métricas do próprio Google Cloud em conjuto de um container **SonarQube**.

 

## 7. Testing

 

## 8. Analytics
## 9. Database Automation
## 10. Release Orchestration
## 11. Security
## 12. Configuration
## 13. AIOps