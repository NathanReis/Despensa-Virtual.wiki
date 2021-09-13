[Docker](https://www.docker.com) é uma ferramenta para a criação de containers, estes containers são executados de forma independente permitindo que todos os envolvidos no desenvolvimento possuam o mesmo ambiente.

No momento todos containers criados são para uso em ambiente de desenvolvimento.

> ## ❗ Atenção
>
> ⚠ O repositório deve ser clonado em um Linux
>
> Para desenvolvimento com `React` ou `React Native`, existe uma incompatibilidade entre Linux e Windows que não permite o funcionamento do `hot-reload`, ou seja, cada vez que for preciso visualizar uma modificação será necessário reiniciar a aplicação manualmente.
>
> Caso você utilize Windows, faça a instalação de alguma distribuição Linux para ser usada através do WSL, recomendamos o [Ubuntu](https://www.microsoft.com/pt-br/p/ubuntu/9nblggh4msv6?activetab=pivot:overviewtab).

## Subindo containers

Estando na raiz do repositório executar o comando:

```bash
docker-compose up -d
```

### Acessando o aplicativo

Antes de acessar o aplicativo confirme que ele já foi iniciado, para isso,  utilize o comando:

```bash
docker-compose logs mobile
```

Caso esteja sendo exibido um QRCode, o aplicativo já pode ser acessado, mas, como ele esta sendo executado dentro do container, o IP que o QRCode utiliza é referente a rede interna do Docker.

O IP correto é o da máquina, se estiver usando Linux diretamente utilize o comando:

```bash
ifconfig
```

Agora se estiver usando Linux através do WSL, utilize diretamente no Windows o comando:

```bash
ipconfig
```

Após obter o IP correto, é necessário adicionar ele ao clipboard do dispositivo, para isso digite em algum lugar do dispositivo `exp://<seuIP>:19000`, substitua `<seuIP>` pelo IP obtido e copie, após copiar, acesse o aplicativo `Expo`.

![Clipboard Expo](https://github.com/NathanReis/FTT-TCC/blob/images/expo/Clipboard.png)