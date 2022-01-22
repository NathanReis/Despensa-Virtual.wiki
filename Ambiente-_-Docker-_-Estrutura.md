# Criar estrutura

A estrutura das branches será a seguinte:

> environment-docker
> 
> > api
> >
> > mobile
> >
> > ocr

Siga os passos seguintes para montar a estrutura mostrada acima.

Obs.: A estrutura apresentada utiliza o nome das branches como referências, mas os passos poderão utilizar outros nomes de pastas para facilitar o uso.

## Passo 1:

Clone o repositório.

```bash
git clone https://github.com/NathanReis/FTT-TCC.git
```

## Passo 2:

Acesse a pasta do repositório clonado.

```bash
cd FTT-TCC
```

## Passo 3:

Altere a branch `main` pela `environment-docker`.

```bash
git checkout environment-docker
```

## Passo 4:

Clone o repositório, desta vez passando o nome da pasta que será criada como `api`.

```bash
git clone https://github.com/NathanReis/FTT-TCC.git api
```

## Passo 5:

Acesse a pasta do repositório clonado.

```bash
cd api
```

## Passo 6:

Altere a branch `main` pela `api`.

```bash
git checkout api
```

## Passo 7:

Criar arquivo `.env` com base no `.env.example` e preencher as variáveis de ambiente necessárias.

```bash
cp .env.example .env
```

## Passo 8:

Retorne a pasta referente ao primeiro clone.

```bash
cd ..
```

## Passo 9:

Clone o repositório, desta vez passando o nome da pasta que será criada como `mobile`.

```bash
git clone https://github.com/NathanReis/FTT-TCC.git mobile
```

## Passo 10:

Acesse a pasta do repositório clonado.

```bash
cd mobile
```

## Passo 11:

Altere a branch `main` pela `mobile`.

```bash
git checkout mobile
```

## Passo 12:

Retorne a pasta referente ao primeiro clone.

```bash
cd ..
```

## Passo 13:

Clone o repositório, desta vez passando o nome da pasta que será criada como `ocr`.

```bash
git clone https://github.com/NathanReis/FTT-TCC.git ocr
```

## Passo 14:

Acesse a pasta do repositório clonado.

```bash
cd ocr
```

## Passo 15:

Altere a branch `main` pela `ocr`.

```bash
git checkout ocr
```

## Passo 16:

Criar arquivo `.env` com base no `.env.example` e preencher as variáveis de ambiente necessárias.

```bash
cp .env.example .env
```

---

Pronto, sua estrutura esta finalizada e pronta para ser utilizada com o Docker.

[Clique aqui](https://github.com/NathanReis/FTT-TCC/wiki/Ambiente-_-Docker-_-Comandos) para ver os principais comandos.