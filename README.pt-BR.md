# 🔬 ARA 5893 · Guia · Ciência Cidadã do Céu

[![CI](https://github.com/allyxzs/ara5893/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5893/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5893/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5893/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5893/)

## Sobre
Agent local-first e trilíngue de céu noturno para **Ciência Cidadã do Céu** no papel de **Guia**. **Função:** Organizador de campanhas de observação coletiva. Orientações educativas, mitos e verdades e perguntas frequentes.

- 🔬 Organizador de campanhas de observação coletiva
- 🔬 Ciência Cidadã do Céu: comece a olho nu antes de qualquer equipamento
- 🔬 Confira antes data, lugar, fase da Lua e condições do céu
- 🔬 Deixe os olhos se adaptarem ao escuro por 20 minutos

## Print
![ARA 5893 screenshot](docs/screenshot.png)

## Demonstração
![ARA 5893 demo](docs/demo.gif)

## Como usar
Abra a página ao vivo, escolha English, Português ou Español (a escolha fica salva) e use as ferramentas da página. Suas entradas são salvas automaticamente neste navegador.

## Privacidade, segurança e limites
Tudo roda localmente: os dados ficam no seu navegador (localStorage), sem contas e sem rastreamento. Segurança do céu: nunca olhe direto para o Sol; observação solar apenas com filtro solar certificado. Ferramenta educativa, sem substituir previsões oficiais nem orientação de observatórios.

## Desenvolvimento
Crystal is the primary language: the tested core lives in `src/ara5893.cr` with specs in `spec/ara5893_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
