Bom, para ter o Docker você pode seguir o tutorial, mas se quiser o Docker 
desktop (interface), por exemplo, o melhor é seguir as documentações.

## Instalação no Windows

Para Windows, na verdade, o processo bem mais complicado, primeiro você vai precisar do wsl
(Subsistema Linux para Windows). Então eu recomendo você seguir a documentação se quiser melhores 
detalhes, mas basicamente o WSL, como o nome já diz seria um Linux por baixo dos panos que vai 
executar em paralelo com o Windows, a instalação dele é necessária pois o Docker para executar 
precisa de alguns recursos Linux, então o WSL seria meio que um Linux rodando por baixo dos panos para que
o Docker funcione no windows, deixo a documentação explicando para mais detalhes.

> https://learn.microsoft.com/pt-br/windows/wsl/

Mas vamos lá, primeiro você abre o powershell em modo administrador e executa o seguinte comando
abaixo para habilitar as configurações necessárias para ter o wsl em sua máquina, ele também vai 
instalar o Ubuntu como distro Linux, mas depois você pode alterar isso.

```
wsl --install
```
Após essa instalação você pode seguir a documentação e instalar o Docker desktop, sendo uma interface para o Docker, não te obrigando a fazer tudo por terminal, oque eu recomendo, pois assim você tem um melhor aprendizado, fora que saberá cada coisa que está acontecendo. 

> https://docs.docker.com/desktop/install/windows-install/

## Instalação no Linux
> https://docs.docker.com/desktop/install/linux-install/

No Linux, na verdade, a instalação do Docker é bem simples, basta abrir o terminal
e seguir a lista de comandos, irei explicar o que cada um deles faz:

Lembrando que, eu usei como base o ubunto para essa documentação, qualquer versão 
diferente de Linux que tenha gerenciadores de pacotes diferentes podem precisar 
de um processo diferente.

O comando abaixo é para você atualizar o seu gerenciador de pacotes.
```
$ sudo apt-get update
```
Agora esse comando abaixo vai finalmente instalar o Docker na sua máquina, provavelmente
vai aparecer uma pergunta no terminal com y/n? Digite Y para seguir a instalação.
```
$ sudo apt install docker.io
```
Então execute o comando abaixo para instalar o docker-compose, recurso importantíssimo e que será utilizado no próximo guia.
```
sudo apt install docker-compose
``` 
Após isso você pode fechar o terminal e abrir outro, e após executar *docker ps* deve aparecer 
a seguinte imagem no terminal.

![exemploDockerPs.png](https://github.com/DRodrigues17/guia-rapido-de-docker/assets/91800053/68269a91-0b3e-4feb-aee5-917890ab72eb)