## buildando o projeto

Como eu executei meu projeto via IDE, isso pode acabar poluindo o build do projeto, então executei o comando abaixo para excluir a pasta build.

```gradle
./gradlew clean
```
Após isso executei o comando abaixo para buildar o projeto, assim já gerando o executável jar que preciso para gerar a imagem do docker.

```gradle
./gradlew build
```

## gerando a imagem:

Após esses passos configurei o arquivo abaixo .

```dockerfile
FROM openjdk:21
LABEL authors="drodrigues17"

ARG JAR_FILE=build/libs/*jar
COPY ${JAR_FILE} app.jar

ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Explicando o dockerfile acima:

- a linha `FROM openjdk:21` serve para dizer qual a imagem necessária para gerar essa nova imagem, nesse caso é o Java que estou usando no projeto.
- a linha `LABEL authors="drodrigues17"` serve para dizer quem é o autor, nesse caso tu usaria o teu usuário.
- a linha `ARG JAR_FILE=build/libs/*jar` serve como uma variável, que nesse caso usamos para dizer de onde o docker deve pegar o arquivo jar, ele vai copiar o caminho desse jar.
- a linha `COPY ${JAR_FILE} app.jar` serve para copiar esse jar que ele encontrou na linha acima para app.jar, é como se eu renomeasse ele para app.jar.
- a linha `ENTRYPOINT ["java", "-jar", "app.jar"]` serve como um comando no terminal, seria como abrir o terminal e executar `java -jar app.jar` . Essa linha vai executar o executável gerado.

### Depois executei o comando abaixo: 

```console
docker build -t drodrigues17/guia-rapido-docker:1.0.0 .
```
![image](https://github.com/DRodrigues17/guia-rapido-de-docker/assets/91800053/447b993c-ea86-4f64-8db2-034436518a92)

### explicando o comando acima:
- o trecho `docker build` serve para indicar ao docker que quero gerar uma imagem
- a flag `-t` serve para indicar que é uma imagem de minha propriedade
- o trecho `drodrigues17` serve para eu nomear o responsável pela imagem. Se você for executar esse comando precisa passar o nome do seu usuário no [dockerhub](https://hub.docker.com/)
- o trecho `/guia-rapido-docker` é para indicar o nome da imagem, nesse caso deixei o nome do projeto mesmo
- o trecho `:1.0.0` server para especificar a versão da imagem
-o . no final do comando é pra indicar que o dockerfile está na mesma pasta em que o terminal está aberto

## Como subi minha imagem para o dockerhub?

executei `docker login` no terminal para logar no docker usando minhas credenciais já registradas no [Docker Desktop](https://www.docker.com/products/docker-desktop/).

após isso executei o seguinte comando para subir a imagem que acabamos de criar:
```console
docker push drodrigues17/guia-rapido-docker:1.0.0

```
![image](https://github.com/DRodrigues17/guia-rapido-de-docker/assets/91800053/a1a8ff37-b1b4-434c-a5f3-60c91bdd0688)

Agora essa imagem está disponível na minha [página no dockerhub](https://hub.docker.com/r/drodrigues17/guia-rapido-docker)

A partir daí podemos baixar a imagem, seguindo o que foi falado em outros tópicos. executando o container abaixo para puxar a imagem e após isso usar o outro comando mais abaixo para criar um container a partir da imagem que puxamos

```console
 docker pull drodrigues17/guia-rapido-docker:1.0.0
```
![image](https://github.com/DRodrigues17/guia-rapido-de-docker/assets/91800053/0566d99c-decc-45ab-923a-eaabcb875df7)


```console
docker run --name teste-minha-image -d  drodrigues17/guia-rapido-docker:1.0.0
```

![image](https://github.com/DRodrigues17/guia-rapido-de-docker/assets/91800053/ddad0d82-b2d8-4479-bed3-11e841f26db4)


## Atualizando minha imagem

Como o projeto na hora que criei tinha apenas uma conexão com o postgre, a imagem que acabei de criar não fazia nada, e era dada apenas como um projeto spring boot rodando, mas sem nenhum endpoint ou ou ação sendo feita, por isso atualizei ele para o código que está na branch [adicionando endpoint](https://github.com/DRodrigues17/guia-rapido-de-docker/tree/adicionando-endpoint) e criei uma nova versão da imagem a partir desse código.

**ps :** o código da primeira versão está presente na branch [primeira-versao-da-imagem](https://github.com/DRodrigues17/guia-rapido-de-docker/tree/primeira-versão-da-imagem)


![image](https://github.com/DRodrigues17/guia-rapido-de-docker/assets/91800053/69d85d2b-1aeb-457d-aac4-ddeeecaf3ea9)

Após isso, criei uma tag a partir da nova imagem criada com o comando abaixo, essa tag latest serve para indicar que é a versão mais recente do projeto.

```console 
docker tag drodrigues17/guia-rapido-docker:1.0.1 drodrigues17/guia-rapido-docker:latest
```

Depois disso, enviei essas duas versões para o dockerhub, note que precisei subir as duas versões, pois sem isso o dockerhub não tem como saber que existe uma tag latest.


![image](https://github.com/DRodrigues17/guia-rapido-de-docker/assets/91800053/0edd5f68-4060-4078-a136-a4ab184b4493)

Ppós isso, executei o docker-compose do projeto, porém com algumas alterações. Nessa versão, adicionei um serviço para puxar a nova imagem que criamos e adicionei tanto o postgres quanto nossa imagem à mesma rede, para que eles consigam se comunicar.

Note que para a nossa imagem não passei uma versão especifica, isso se deve ao fato de que uma vez tendo feito upload de uma tag latest, o docker por padrão já irá pegar ela caso eu não passe versão especifica.


```yaml
version: '3.1'

services:
  db:
    image: postgres
    restart: unless-stopped
    environment:
      POSTGRES_USER: postgres
      POSTGRES_DB: db-postgres
      POSTGRES_PASSWORD: 5432
    ports:
      - "5432:5432"
    networks:
      - guia-docker  
    volumes:
        - "~/data/postgre:/var/lib/postgresql/data"
  minha-imagem:
    image: drodrigues17/guia-rapido-docker
    restart: unless-stopped
    networks:
      - guia-docker
    ports:
      - "8017:8017"  
    depends_on:
      - db  
    environment:
      SENHA_POSTGRE: 5432
      URL_POSTGRE: jdbc:postgresql://db:5432/db-postgres
      USUARIO_POSTGRE: postgres
networks:
  guia-docker:
    driver: bridge
```
