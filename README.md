# Teste para Homologação
### Nestjs + Vue

Teste técnico: um servidor NestJS busca na [NewsAPI](https://newsapi.org) (`/v2/everything`, busca "Apple", ordenada por popularidade) e entrega os artigos numa página Handlebars (`views/index.hbs`), montada no navegador com Vue 3 e Bootstrap 5 via CDN. A página tem um filtro para escolher as colunas exibidas.

## Recap (2023)

- **11/04/2023**: commit único com o servidor NestJS, a rota `GET /` que chama a NewsAPI e a página com Vue.
- **Estado:** parado, sem commits desde 11/04/2023.

## Stack

- **NestJS 9** (`@nestjs/platform-express`) · TypeScript 4.9 · axios
- Views em **Handlebars** (`hbs`) · Vue 3 e Bootstrap 5 carregados por CDN na página
- A chave da NewsAPI vem de `NEWSAPIKEY` (lida por `process.env`)

## Dependencies: 
- nodejs && (yarn || npm|| pnpm) && bootstrap

## Como testar?
- Clonar repositorio
- instalar as dependencias com Yarn, NPM, PNPM

```ssh 
$ yarn # ou npm install
$ yarn start:dev # ou npm run start:dev
```
* Acessar: http://localhost:3000

Outros scripts do `package.json`: `yarn build` (compila em `dist/`), `yarn start:prod` (roda `dist/main`) e `yarn lint`. O `jest` está configurado, mas o repositório não tem testes.

Histórico: [CHANGELOG.md](CHANGELOG.md).

## Caveats
- API Key está publicamente no .env
- Por ser um teste, o .env não está no .gitignore
- Existe um filtro para alterar a exibição das colunas
- Usei Handlebars (.hbs) para renderizar o html, mas poderia ser outros (e.g. Jade/PUG)
- Usei Vuejs clientside/dev
- Tentei ser o mais simples possível

