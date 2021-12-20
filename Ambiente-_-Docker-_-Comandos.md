# Principais comandos

Para utilizar o Docker, é necessário conhecer alguns comandos para serem usados no terminal.

> ### Observações
> 
> 1. Para utilizar os comandos do `docker-compose` é necessário estar na pasta referente ao primeiro clone feito, pois ele utiliza o arquivo [docker-compose.yaml](https://github.com/NathanReis/FTT-TCC/blob/environment-docker/docker-compose.yaml) como referência.
> 
> 2. Pode ser que ao utilizar os comandos de erro de falta de permissão, caso isso ocorra adicione `sudo` antes de todos os comandos.
> 
> 3. Está página considera que você já passou pela [criar estrutura](https://github.com/NathanReis/FTT-TCC/wiki/Ambiente-_-Docker-_-Estrutura).

## Subir containers

O comando abaixo irá executar todos os containers de uma vez.

```bash
docker-compose up -d
```

A flag `-d` deixa a execução dos containers rodando em background, ou seja, seu terminal não ficara travado.

Para subir um único container, basta passar o nome do serviço que deseja executar substituindo o trecho `<nome_do_servico>`.

Consulte o arquivo [docker-compose.yaml](https://github.com/NathanReis/FTT-TCC/blob/environment-docker/docker-compose.yaml) para ver os serviços existentes.

```bash
docker-compose up -d <nome_do_servico>
```

Quando for feito alguma alteração que impacte na imagem, é preciso passar a flag `--build` no momento que for subir o(s) container(s).

```bash
docker-compose up -d --build
```

## Acessar um container

O container precisa estar em execução para ser acessado, substitua o trecho `<nome_do_container>`.

Consulte o arquivo [docker-compose.yaml](https://github.com/NathanReis/FTT-TCC/blob/environment-docker/docker-compose.yaml) para ver os nomes de containers existentes.

```bash
docker exec -it <nome_do_container> sh
```

A flag `-it` permite que ao efetuar o acesso, seu terminal fique interativo, ou seja, será alterado o terminal da máquina pelo do container.

O `sh` é comando que será executado no container ao ser feito o acesso, no caso será executado o Shell.

## Encerrar acesso ao container

Basta usar o seguinte comando:

```bash
exit
```

## Derrubar containers

O comando abaixo irá derrubar todos os containers de uma vez.

```bash
docker-compose down
```

Para derrubar um único container, basta passar o nome do serviço que deseja encerrar substituindo o trecho `<nome_do_servico>`.

Consulte o arquivo [docker-compose.yaml](https://github.com/NathanReis/FTT-TCC/blob/environment-docker/docker-compose.yaml) para ver os serviços existentes.

```bash
docker-compose down <nome_do_servico>
```

## Reiniciar containers

O comando abaixo irá reiniciar todos os containers de uma vez.

```bash
docker-compose restart
```

Para reiniciar um único container, basta passar o nome do serviço que deseja encerrar substituindo o trecho `<nome_do_servico>`.

Consulte o arquivo [docker-compose.yaml](https://github.com/NathanReis/FTT-TCC/blob/environment-docker/docker-compose.yaml) para ver os serviços existentes.

```bash
docker-compose restart <nome_do_servico>
```