# Documentação comandos Alexa

## Abrir skill
**Comando**: Alexa, abrir despensa virtual

### Ao iniciar a skill da Alexa, ela irá recepcionar com duas possíveis mensagens:
* Olá, você não possui produtos que vencem essa semana, gostaria de saber os próximos produtos a vencer?
* Olá, você possui x produtos que vencem essa semana, gostaria de saber quais são?

Para ambas perguntas, você pode responder com `sim` ou `não`. Caso a resposta seja `sim`, ela irá dizer quais são os produtos e suas respectivas datas de validade.

Feito isso, ela irá suspender a skill.

***

## Comandos diretos
Para usar os comandos diretos, ou seja, que não são respostas as perguntas feitas pela Alexa como no caso acima, é necessário utilizar um prefixo para invocar a skill.

***

## Comando para verificar disponibilidade de algum produto em sua despensa
**Comando:** Pergunte a despensa virtual se tem {nome do produto}

## Comando para descobrir produtos próximos de vencer
**Comando:** Pergunte a despensa virtual quais produtos mais próximos de vencer

## Comando para descobrir produtos que vencem essa semana
**Comando:** Pergunte a despensa virtual quais produtos vencem essa semana

## Comando para alterar status de algum produto para "Aberto"
* **Comando:** Peça para a despensa virtual abrir um {nomeProduto} que vence em {validade}
* **Comando:** Peça para a despensa virtual abrir o produto {nomeProduto} que vence em  {validade}
* Exemplo: Peça para a despensa virtual abrir uma coca que vence em 25 de junho de 2022 (Caso você possua mais de um produto com "Coca" no nome,
é necessário especificar com o mesmo nome que foi cadastrado, por exemplo: "Coca cola 2 litros", "Coca cola 350ml".

## Comando para alterar status de algum produto para "Consumido"
* **Comando:** Peça para a despensa virtual consumir um {nomeProduto} que vence em {validade}
* **Comando:** Peça para a despensa virtual consumir o produto {nomeProduto} que vence em  {validade}
* Exemplo: Peça para a despensa virtual consumir uma coca que vence em 25 de junho de 2022 (Caso você possua mais de um produto com "Coca" no nome,
é necessário especificar com o mesmo nome que foi cadastrado, por exemplo: "Coca cola 2 litros", "Coca cola 350ml".
