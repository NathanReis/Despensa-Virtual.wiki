# Docker e container

[Docker](https://www.docker.com) é uma ferramenta para a criação de containers, estes containers são executados de forma independente permitindo que todos os envolvidos no desenvolvimento possuam o mesmo ambiente.

Os containers utilizam na grande maioria das vezes o Linux como SO.

No momento todos containers criados são para uso em ambiente de desenvolvimento.

> ## ❗ Atenção
>
> ⚠ O repositório deve ser clonado em um Linux para utilizar os containers
>
> Para desenvolvimento com `React` ou `React Native`, existe uma incompatibilidade entre Linux e Windows que não permite o funcionamento do `hot-reload` e `fast refresh`, ou seja, cada vez que for preciso visualizar uma modificação será necessário reiniciar a aplicação manualmente.
>
> Caso você utilize Windows, faça a instalação de alguma distribuição Linux para ser usada através do WSL, recomendamos o [Ubuntu](https://www.microsoft.com/pt-br/p/ubuntu/9nblggh4msv6?activetab=pivot:overviewtab).

Por conta da estrutura do repositório, cada parte da solução está em uma `branch` diferente, então para conseguir utilizar o Docker será precisa clonar os repositórios em uma ordem e estrutura específica.

## Subindo todos containers

Estando na raiz do repositório, execute o comando:

```bash
docker-compose up -d
```

## Derrubando todos containers

Estando na raiz do repositório, execute o comando:

```bash
docker-compose down
```

## Acessando um container

O container precisa estar em execução para ser acessado, caso contrário você receberá um erro, utilize o comando:

```bash
docker exec -it <nomecontainer> sh
```

Substitua o `<nomecontainer>` pelo nome do container que deseja acessar, para conferir quais nomes estão disponível, abra o arquivo [docker-compose.yaml](https://github.com/NathanReis/FTT-TCC/blob/main/docker-compose.yaml) e observe que para cada `service` existe um atributo `container_name`.

### Saindo do container acessado

No terminal do container acessado basta digitar:

```bash
exit
```