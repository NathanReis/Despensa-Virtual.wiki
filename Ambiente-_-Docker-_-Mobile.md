# Abrir aplicativo

Antes de acessar nosso aplicativo, confirme que ele já foi iniciado, para isso, utilize o comando:

```bash
docker-compose logs mobile
```

Caso esteja sendo exibido um QRCode, nosso aplicativo já pode ser acessado, mas, como ele esta sendo executado dentro do container, o IP que o QRCode utiliza é referente a rede interna do Docker.

O IP correto é o da máquina, se estiver usando Linux diretamente, utilize o comando:

```bash
ifconfig
```

Mas, se estiver usando Linux através do WSL, utilize diretamente no Windows o comando:

```bash
ipconfig
```

Após obter o IP correto, é necessário adicionar ele ao clipboard do dispositivo, para isso digite em algum lugar do dispositivo `exp://<seuIP>:19000`, substitua `<seuIP>` pelo IP obtido e copie, após copiar, acesse o aplicativo `Expo`.

![Clipboard Expo](https://github.com/NathanReis/FTT-TCC/blob/images/expo/Clipboard.png)

Após clicar em abrir você acessará o nosso aplicativo.