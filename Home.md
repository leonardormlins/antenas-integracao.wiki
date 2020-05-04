Welcome to the antenas-integracao wiki!


1. GOOGLE CLOUD PARA DEPLOY DA APLICAÇÃO
1.1. Criar uma instância de VM do Debian 9 no GoogleCloud;
Ao colocar a instância em execução, o acesso à VM é feito por SSH pela própria página do googleCloud onde é aberto um terminal. É através desse terminal que serão feitos os passos a seguir para configuração do ambiente e deploy do projeto.

1.2. Instalar os pacotes no Debian 9:
Instalar GIT - sudo apt-get install git
Instalar JDK - sudo apt install openjdk-8-jdk;
Instalar GRADLE - https://linuxize.com/post/how-to-install-gradle-on-debian-9/;
Instalar UNZIP - sudo apt-get install unzip;
Instalar o MONGODB - https://docs.mongodb.com/manual/tutorial/install-mongodb-on-debian/;
Instalar o Docker;
1.3. Habilitar o Acesso por HTTP:
Abrir o GoogleCloud Console;
Em recursos, clicar em Compute Engine;
Clicar no nome da Instância da VM criada;
Na parte superior, clicar em Editar;
Rolar a página para baixo e em Firewalls, marcar a opção Permitir Tráfego HTTP;
Clicar em Salvar;
2. Conainers Docker
O projeto está sendo executado utilizando-se três containers

Container Mongodb - Utilizado como banco de dados da aplicação.
Conainer Jenkins - Realiza o deploy da aplicação, fazendo o build para que o container antena-server execute a aplicação.
Conainer antena-server - Responsável por executar a aplicação.
2.1. Container MongoDB
O banco de dados, mongodb, é utilizado pela aplicação pela porta padrão 27017. Sua instalação consistiu apenas em executar a imagem disponível no repositório do dockerhub.

2.2. Container Jenkins
O Jenkins é uma aplicação fundamental para realização do deploy da aplicação sempre que um commit novo commit é enviado para o Github. Por meio de um endereço webhook, uma API do github envia uma requisição POST que informa à nossa aplicação Jenkins que foi realizado o push com um novo commit. Essa requisição é um gatilho para que o Jenkins baixe o código fonte do projeto e faça o build da aplicação. O arquivo compilado pelo jenkis (.jar) é salvo em uma pasta que também é um volume do container antenas-server.

2.2.1. Instalação do Jenkins
A instalação desse container foi feita seguindo as recomendações do projeto conforme descrito no repositório:

[https://github.com/jenkinsci/docker](Link do Projeto Jenkins)
2.2.2. Incluir projeto do Github no Jenkins
2.2.3. Configurar o deploy automático no Jenkins
Abrir o Jenkins;
Clicar no nome do Projeto;
Clicar em Configurar;
Na Aba Trigger de builds, marcar a opção "GitHub hook trigger for GITScm polling";
Na aba Gerenciamento de código fonte, em credentials adicionar a credencial do github;
2.2.4. Comunicação do Github x Jenkins
A comunicação entre o Github e o Jenkins ocorre em função de uma API. Depois do item anterior, é necessário configurar o Github para enviar uma requisição para o Jenkins em nosso servidor. Isso é feito seguindo os seguintes passos:

Acessar o projeto no Github;
Clicar em Settings;
Clicar em Webhooks;
Clicar em Add;
Em Payload Url, inserir: http://_Ip_do_Servidor:porta_Jenkins>/github-webhook/
Em Content Type escolher application/json;
Logo abaixo marcar a opção Send me everything;
2.3. Container antenas-server
O container antenas-server é responsável por rodar a aplicação na porta 8081. A imagem do container foi criada com o seguinte Dockerfile:

# Pull base image.
FROM ubuntu:latest
RUN \
# Update
apt-get update -y && \
# Install Java
apt-get install default-jre -y
EXPOSE 8081<br>

Após isso é construída a imagem docker:

docker build . -t antenas-server-image

2.4. Inicialização dos Containers
Os três Containers são inicializados pelo host assim que a máquina virtual é inicializada. Para que isso seja possível criado o seguinte script:

2.4.1 Script start-antenas.sh
#!/bin/bash
# Subir o container JENKINS
sudo docker restart _[ id do Container ]_

# Subir o Container Mongodb
sudo docker restart _[id do container ]_

# Subir o Container antena-server docker run -d -p 8081:8081 --name antenas-server -v /var/lib/docker/volumes/[volume_docker]/_data/workspace/antenas-ci/build/libs:/var/www/antenas --rm -i -t antenas-server-image

#executa a aplicação docker exec -d antenas-server java -jar /var/www/antenas/antenas-ci.jar

Com o script criado, deve-se configurar o Host para que quando ele for iniciado, o script start-antenas.sh seja executado:

Abrir o terminal do host;
Executar o comando:
crontab -e

No final do arquivo de texto aberto, incluir o seguinte:
@reboot /usr/local/bin/start-antenas.sh

Agora, quando o servidor for ligado, ele irá iniciar também os três containers.

2.5. Reiniciar o container antenas-server
Toda vêz que é realizado um push no github, o jenkins é informado e realiza o deploy da aplicação, ou seja, o jenkins gera um novo arquivo .jar da aplicação. Para que o novo build gerado pelo jenkins seja utilizado pelo container antenas-server, o antenas-server deve ser parado e rodado novamente pelo seguinte script:

2.5.1. Script restart-antenasConainerServerOnly.sh
#!/bin/bash
docker stop antenas-server
docker run -d -p 8081:8081 --name antenas-server -v /var/lib/docker/volumes/[volume_docker]/_data/workspace/antenas-ci/build/libs:/var/www/antenas --rm -i -t antenas-server-image
docker exec -d antenas-server java -jar /var/www/antenas/antenas-ci.jar

3. Configuração do Jenkins
Até agora, tudo foi instalado e configurado para que o jenkis possa automatizar o deploy do projeto. No entanto, o próprio jenkins apesar de instalado ainda não está configurado adequadamente.

5. Clonar o projeto na VM;
Copiar o Projeto para a VM - git clone https://github.com/Marcoskisto/ProjetoAntena.git
Descompactar o Projeto - unzip ProjetoAntena.zip;
Entrar na pasta do projeto - cd ProjetoAntena
Compilar o projeto - gradle build
Colocar projeto em execução - gradle run