# Guia de Teatro de Bonecos · ARA 4753

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4753/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4753/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Guia de Teatro de Bonecos logo">

**Guia interativo de teatro de bonecos com orientações educativas, mitos e verdades e perguntas frequentes.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Guia interativo de teatro de bonecos com orientações educativas, mitos e verdades e perguntas frequentes. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Ensine o primeiro passo jogável, não a peça inteira: quem chega aprende fazendo uma cena bem feita, com o guia aberto ao lado do palco.
- O boneco é honesto sobre a mão: ensaie respiração, linha de olhar e quietude, e deixe movimentos pequenos lerem maiores que os grandes.
- Progresso é informação, não pressão: uma semana de ensaio mais lenta é dado para o plano, e descanso e aquecimento vêm antes da pressa para a estreia.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre suas produções ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:47530> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Temas a aprender (bonecos e cenas)** = `32.0`
- **Temas já cobertos** = `8.0`
- **Temas por semana** = `1.0`
- **Semanas de estudo** = `6.0`

Saídas:

- **Temas restantes**: `24.0`
- **Necessário por semana**: `4.0`
- **Projeção de cobertos**: `14.0`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara4753 demo
Puppet Theatre Guide
{"agent": "ara4753", "name": "Puppet Theatre Guide", "inputs": [32.0, 8.0, 1.0, 6.0], "result": [24.0, 4.0, 14.0, 25.0]}
$ ./bin/ara4753 calculate 32.0 8.0 1.0 6.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara4753","port":47530}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus dados de palco nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho. Peças e textos protegidos só aparecem em trechos curtos com crédito; confira os direitos de encenação antes de montar qualquer obra que não seja sua. O boneco é honesto sobre a mão: ensaie respiração, linha de olhar e quietude, e deixe movimentos pequenos lerem maiores que os grandes.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (47xx · Teatro, Palco & Performance).
