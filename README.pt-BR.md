# 🔁 ARA 5247 · Cronista · Feiras de Troca

[![CI](https://github.com/allyxzs/ara5247/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5247/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5247/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5247/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5247/)

## Sobre
Agent local-first e trilíngue para **Feiras de Troca** no papel de **Cronista**. Conduza o dia: roteiro, boas-vindas e plano B.

- 🔁 Primeiros passos em feiras de troca
- 🔁 Rotina de feiras de troca
- 🔁 Erros comuns em feiras de troca
- 🔁 Revisão de feiras de troca

## Print
![ARA 5247 screenshot](docs/screenshot.png)

## Demonstração
![ARA 5247 demo](docs/demo.gif)

## Como usar
Abra a página ao vivo, escolha English, Português ou Español (a escolha fica salva) e use as ferramentas da página. Suas entradas são salvas automaticamente neste navegador.

## Privacidade e limites
Tudo roda localmente: os dados ficam no seu navegador (localStorage), sem contas e sem rastreamento. Ferramenta educativa: orientações gerais, sem substituir normas e serviços oficiais.

## Desenvolvimento
Crystal is the primary language: the tested core lives in `src/ara5247.cr` with specs in `spec/ara5247_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
