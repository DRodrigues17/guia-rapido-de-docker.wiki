1. Pegando a imagem

Seguindo os últimos 2 tutoriais, eu acredito que agora você já estaria hábil para executar um container no Docker.

Então, para fazer isso é simples, primeiro, você precisa executar o seguinte comando para baixar a imagem do sistema
que deseja, nesse caso usaremos o mongo de exemplo.
```
docker pull mongo
```
![puxandoImagemDocker.png](https://github.com/DRodrigues17/guia-rapido-de-docker/assets/91800053/647f96db-79ef-4fac-83ff-d8d42b94d4ea)

Você pode inclusive ver ela listada entre suas imagens executando 
```
docker image ls
```

![dockerImageLs.png](https://github.com/DRodrigues17/guia-rapido-de-docker/assets/91800053/b7e62397-cd80-47e7-a83f-a0b977850776)

2. Executando um container

Esse comando abaixo executará um container, com algumas configurações que você pode fazer que apesar de serem opcionais 
eu fortemente recomendo que você faça, para que seja mais fácil de utilizar e manipular ele. Sem essas configurações no comando, seu container será feito com configurações aleatórias, tornando a utilização mais difícil.
Logo abaixo do comando, eu deixarei breves explicações de cada parte dele, para que você possa saber o que está sendo feito.

```
 docker run --name nomecontainer -d -p 27017:27017 mongo 
```
* --name
Quando executamos docker run sem nenhuma configuração, o container fica com um nome aleatório, com 
o comando --name, podemos pôr o nome que desejarmos, nisso fica mais tranquilo na hora de trabalhar com ele, executar
pausar, excluir, etc...

* -d
Esta parte serve para que no momento em que executarmos o comando, o terminal não fique "ocupado" e você seja obrigado a abrir uma nova aba para continuar usando ele, 
que o terminal ficará "ocupado" enquanto o container executa, por isso é necessário o -d caso você não queira abrir uma
nova aba do terminal.

* -p
Esta é para um fim mais específico, definir a porta em que o container é exposto, lembre do que eu falei, um container
é um "pedaço" isolado da memória feito só para aquele programa, então no caso do mongo, por exemplo, a porta padrão dele 
é exposta só dentro do container, esse comando serve para quando você quer, por exemplo, expor ela para a máquina, podendo assim acessar o banco de sua aplicação.

Após tudo isso, você pode executar o comando e veremos que diferente de antes, que você executava docker ps e não aparecia nada,
agora aparece o container que criamos e executamos.

```
docker ps
```

![dockerPsMongo.png](https://github.com/DRodrigues17/guia-rapido-de-docker/assets/91800053/d2e5e97d-2381-4a28-af34-709716c49a6c)

Após isso, você pode abrir outra aba do terminal e executar o comando mongo, para entrar no mongo shell e usar o mongodb
normalmente.

![mongoFuncionando.png](https://github.com/DRodrigues17/guia-rapido-de-docker/assets/91800053/34b83e2a-44bd-4176-bce5-f7b518fe7a7c)

Você também pode apagar esse container se quiser com o seguinte comando
```
docker kill nomecontainer
```
![exemploDockerKill.png](https://github.com/DRodrigues17/guia-rapido-de-docker/assets/91800053/6ca80e57-f87a-4131-abd9-9505294ebc73)

```
docker stop nomecontainer
```

Você pode também apenas pausar o container executando o mesmo comando, mas com um stop no lugar de kill. Nisso quando 
você executar *docker ps -a* (comando que serve para mostrar todos os container, não só os em execução igual o ps padrão) 
vai aparecer o container que criamos pausado e para executar ele novamente é a mesma coisa, mas com um start no lugar do stop.
```
docker ps -a
```

## Docker-compose

Se você olhar dentre os arquivos deste projeto, verá que temos um arquivo chamado docker-compose, ele serve para a mesma função, executar containers, contudo de uma maneira mais adequada pensando em escopo de aplicação, pois é mais visível e dá para fazer uma série de configurações como criar mais de um container, definir a ordem que os containers são criados, a rede deles, etc...

Vamos dar uma analisada nesse arquivo linha a linha, peguei o postgres como exemplo dessa vez:

![código docker-compose.png](https://github.com/DRodrigues17/guia-rapido-de-docker/assets/91800053/eba69dd7-3eaa-4823-9860-7865b1e6a7f8)


Na linha 1, vemos a palavre "version" seguida do número 3,1 em aspas simples, isso se deve ao fato de que
os arquivos yaml são organizados pela identação, logo precisamos especificar a versão para podermos identar e a configuração 
funcionar corretamente.

Na linha 3 observamos a palavra services, aqui começa a configuração que diz respeito aso containers, os serviços que o 
Docker vai subir para que a aplicação funcione corretamente.

Na linha 4 observamos a palavra db, que nada mais seria que o nome do serviço (container), aqui podemos por o nome que 
bem entendermos, mas preferi seguir a documentação e deixar como db mesmo. 

Da linha 5 para baixo observamos o que eu estava falando, sendo justamente a possibilidade configurar cada coisa do 
container, nesse caso, na linha 5 estamos dizendo a imagem que queremos e a versão, podemos pegar sempre a mais recente ou uma versão especifica, desde que ela exista no [dockerhub](https://hub.docker.com/).

Na linha 6 estamos dizendo que queremos que o container para que ele pare que ele reinicie sempre que iniciarmos o docker, porém pare de apenas quando mandarmos ele parar toda vez que ligarmos a maquina, uma alternativa pra ele seria pormos always e ele independente de mandarmos parar vai sempre reiniciar quando iniciarmos o docker.

Na parte de enviroment, estamos definindo o user, a senha e o banco do container, para que na hora da conexão não seja qualquer um que consiga conectar. Nesse caso, você pode fazer o teste, abra um debeaver da vida e tente conectar na porta 5432 sem essas configurações.

Na linha 11, estamos definindo a porta que o container irá executar.

Por fim na linha 13, estamos definindo os volumes do container que seria onde as informações do banco será salvo, 
se você ir nessa pasta de sua máquina, irá ver a informação sendo salva, com as pastas e tudo mais.

Agora na hora de executar, você pode abrir um terminal na pasta base do projeto e executar o seguinte comando:
```
docker-compose up -d
```
Com isso, você irá executar o docker-compose e ele criara um container com todas as imagens presentes nele, veja 
um print do Docker desktop para mostrar-lhe como fica o container.


![docker-commposeSendoExecutado.png](https://github.com/DRodrigues17/guia-rapido-de-docker/assets/91800053/1f627d28-be89-41db-bc96-c6f59c5222fb)
![exemploPostgreInterface.png](https://github.com/DRodrigues17/guia-rapido-de-docker/assets/91800053/0dd5b434-820f-40b1-bf3a-711594291346)