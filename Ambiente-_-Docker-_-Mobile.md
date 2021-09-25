# Acessar o aplicativo

O `Expo` fornece um QR Code onde basta escaner com o aplicativo deles para acessar seu aplicativo, mas com a aplicação sendo executada dentro do container, o IP que o QR Code irá fornecer é referente a rede interna dos containers.

Para acessar o nosso aplicativo sem fazer a leitura do QR Code, é preciso executar os seguintes passos.

> ### Observações
> 
> 1. Para utilizar os comandos do `docker-compose` é necessário estar na pasta referente ao primeiro clone feito, pois ele utiliza o arquivo [docker-compose.yaml](https://github.com/NathanReis/FTT-TCC/blob/environment-docker/docker-compose.yaml) como referência.
> 
> 2. Pode ser que ao utilizar os comandos de erro de falta de permissão, caso isso ocorra adicione `sudo` antes de todos os comandos.
> 
> 3. Esta página considera que você já passou pela [principais comandos](https://github.com/NathanReis/FTT-TCC/wiki/Ambiente-_-Docker-_-Comandos).

## Passo 1:

Confirme que a aplicação já foi iniciada.

```bash
docker-compose logs mobile
```

Se aparecer um QR Code no terminal, significa que já está funcionando, caso contrário, aguarde um pouco e repita este passo.

## Passo 2:

Descubra qual o IP de sua máquina.

Caso esteja utilizando Linux como SO base, ou seja, o sistema operacional que está sendo executado na sua máquina.

```bash
ifconfig
```

Caso esteja utilizando Windows como SO base, ou seja, o sistema operacional que está sendo executado na sua máquina.

```powershell
ipconfig
```

## Passo 3:

Digite a URL `exp://<seu_IP>:19000` no dispositivo, substitua o trecho `<seu_IP>` e em seguida copie todo este conteúdo.

Deste forma a URL será adicionada na área de transferência do dispositivo, também chamada de `clipboard`.

## Passo 4:

Acesse o aplicativo `Expo` e aguarde até que ele reconheça a URL que você enviou para o `clipboard`.

![Clipboard Expo](https://github.com/NathanReis/FTT-TCC/blob/images/expo/Clipboard.png)

Após clicar em abrir você acessará o nosso aplicativo.

---

Estes passos precisam ser executados em duas ocasiões:

1. Na primeira vez que acessar nosso aplicativo

2. Toda vez que mudar o IP da sua máquina

Nas demais não será necessário pois fica salvo no `Expo` todos aplicativos que você abriu e a URL necessária para acessa-lo.