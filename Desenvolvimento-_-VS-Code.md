É recomendado utilizar o editor de código [VS Code](https://code.visualstudio.com) por ser uma ferramenta muito poderosa.

## Extensões

Algumas extensões que podem auxiliar durante o desenvolvimento.

### Aparência

- [Material Icon Theme](https://marketplace.visualstudio.com/items?itemName=PKief.material-icon-theme): Altera os ícones de arquivos e diretórios tornando-os mais fáceis de serem identificados além de permitir customiza-los.
- [Power Mode](https://marketplace.visualstudio.com/items?itemName=hoovercj.vscode-power-mode): Adiciona efeitos a cada tecla clicada, permite um incrível aumento de produtividade 👀.

### Docker

- [Docker](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-docker): Possibilita a gestão de containers pelo VS Code e também adiciona auto completar para arquivos `Dockerfile` e `docker-compose.yaml`.

### Estilo de código

- [EditorConfig for VS Code](https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig): Permite definir configurações básicas para formatação de arquivos com base em seus nomes e extensões. Estas configurações são reconhecidas em diversos editores de código e IDEs.

### Idioma

- [Code Spell Checker](https://marketplace.visualstudio.com/items?itemName=streetsidesoftware.code-spell-checker): Indica quais palavras estão escritas erradas com base no Inglês.
- [Portuguese (Brazil) Language Pack for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=MS-CEINTL.vscode-language-pack-pt-BR): Altera o idioma do VS Code para Português - Brasil.

### JavaScript/TypeScript

- [CodeMetrics](https://marketplace.visualstudio.com/items?itemName=kisstkondoros.vscode-codemetrics): Exibe a complexidade ciclomática de funções, métodos e classes.

## Configurações

Configurações independentes de extensões instaladas.

Para utilizá-las, digite `Ctrl + Shift + P` e procure por `Settings (JSON)`.

```json
"editor.formatOnSave": true,
"editor.rulers": [
  {
    "color": "#FFFF00",
    "column": 80
  },
  {
    "color": "#FF0000",
    "column": 120
  }
],
"editor.trimAutoWhitespace": true,
"editor.wordWrap": "wordWrapColumn",
"editor.wordWrapColumn": 120,
"editor.wrappingIndent": "same",
"files.encoding": "utf8",
"files.eol": "\n",
"files.insertFinalNewline": true,
"files.trimFinalNewlines": true,
"files.trimTrailingWhitespace": true
```

### Material Icon Theme

```json
"workbench.iconTheme": "material-icon-theme"
```

### Power Mode

O atributo `powermode.presets` possuí diversas opções de valor, utilize `Ctrl + Space` para serem exibidas.

```json
"powermode.enabled": true,
"powermode.presets": "flames"
```
