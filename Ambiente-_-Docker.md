[Docker](https://www.docker.com) é uma ferramenta para a criação de containers, estes containers são executados de forma independente permitindo que todos os envolvidos no desenvolvimento possuam o mesmo ambiente.

No momento todos containers criados são para uso em ambiente de desenvolvimento.

> ## ⚠ Atenção
>
> É recomendado que o repositório seja clonado em um Linux para desenvolvimento com React, existe uma incompatibilidade entre Linux e Windows que não permite o funcionamento do hot-reload, ou seja, cada vez que for preciso visualizar uma modificação será necessário reiniciar o servidor manualmente.
>
> Caso você utilize Windows, faça a instalação de alguma distribuição Linux através do WSL, recomendamos o [Ubuntu](https://www.microsoft.com/pt-br/p/ubuntu/9nblggh4msv6?activetab=pivot:overviewtab).

## Subindo containers

Estando na raiz do repositório executar o comando:

```bash
docker-compose up -d
```

Pronto, após o processo finalizar seu ambiente já estará pronto para uso.
