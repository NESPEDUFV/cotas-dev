# CoTaS@Home: Context of Things as a Service at Home

Um serviço de distribuição de objetos inteligentes a partir de seus perfis contextuais para casas inteligentes

## Table of contents

- [CoTaS@Home: Context of Things as a Service at Home](#cotashome-context-of-things-as-a-service-at-home)
  - [Table of contents](#table-of-contents)
  - [Como instalar](#como-instalar)
    - [NS3](#ns3)
    - [Jena Fuseki](#jena-fuseki)
    - [CoAP](#coap)
    - [json e httplib](#json-e-httplib)
    - [Dados do CoTaS@Home](#dados-do-cotashome)
  - [Como executar](#como-executar)

## Como instalar

O serviço CoTaS@Home possui algumas dependencias, sendo elas:

- Uma biblioteca para encapsular mensagens no formato de protocolo de aplicação CoAP <coap3/coap.h>
- Uma bilioteca para lidar com requisições http <httplib.h>
- Uma biblioteca para lidar com o formato de mensagens json <json.hpp>
- Network Simulator 3 (ns3) para simulações
- Jena Fuseki como banco de dados ontológico
  
### NS3

Para instalar o ns3, basta seguir os passos do tutorial no link da propria organização [ns3](https://www.nsnam.org/releases/).

A versão utilizada para o desenvolvimento do projeto é >3.48, atualmente estamos desenvolvendo na 3.48

### Jena Fuseki

Para instalar o jena fuseki basta seguir os passos do tutorial no link da propria organização [jena-fuseki](https://jena.apache.org/documentation/fuseki2/).

No desenvolvimento estamos usando a versão dockerizada do software, para baixar entre no  [repositorio jena-fuseki-docker](https://repo1.maven.org/maven2/org/apache/jena/jena-fuseki-docker/) e selecione a versão desejada.

A versão utilizada para o desenvolvimento do projeto é >5.5.0, atualmente estamos desenvolvendo na 5.5.0.

Neste repositório também existe os arquivos docker usados para o desenvolvimento, todos eles se encontram no diretório [jena-fuseki](/jena-fuseki/).

> obs: execute os dois comandos a seguir dentro do diretório do docker-compose.yaml

Para biuldar a primeira vez o conteiner, basta executar o comando a seguir na pasta ```cotas-dev/jena-fuseki```

```docker compose build --build-arg JENA_VERSION=5.5.0```

> recomendo a instalação do [docker rootless](https://docs.docker.com/engine/security/rootless/) para usos gerais

### CoAP

Para instalar o CoAP que usamos no projeto basta clonar [este fork](https://github.com/piface314/libcoap/tree/develop-4.3.5) do repositório original do libcoap, e, na branch develop-4.3.5 executar os seguintes comandos:

```./autogen.sh```

```./configure --prefix="${NS3_HOME}/build"  --disable-doxygen --disable-manpages```

```make```

```make install```

onde NS3_HOME é uma variável de ambiente com o caminho até a pasta do ns3, para isso configure no bash_aliases do linux, ex:

```export NS3_HOME="/home/username/diretorio/até/ns-3.48"```

### json e httplib

Ambas bibliotecas são header only, então ao executar o script que transfere os dados para seu simulador ns3 ele irá já deixar configurado.

### Dados do CoTaS@Home

Para instalar o CoTaS@Home em seu simulador, basta clonar o repositório dentro da pasta 'src'

```ns3.28/src/```

e rodar novamente o build do ns3 (na raiz do ns3)

```./ns3 build```

## Como executar

Feita todas devidas instalações das dependencias basta executar o conteiner do jena fuseki (dockercompose dentro de ```cotas-dev/jena-fuseki```) com as configurações usadas em desenvolvimento:

depois executar o conteiner com:

```sudo docker compose up```

> ATENÇÃO

Dependendo de como você configurou a instalação do seu docker, será necessário alterar as permissões de leitura, escrita e execução da pasta ```cotas-dev/jena-fuseki/databases```. Para isso execute o comando a seguir dentro da pasta ```jena-fuseki```:

```sudo chmod 777 databases```

Feita essa alteração, suba novamente o conteiner

Com o banco ativo, entre no diretório do ns3 e execute em seu terminal:

```./ns3 run casaInteligente_20.cc```
