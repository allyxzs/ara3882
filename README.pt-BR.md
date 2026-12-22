# Treinador de Prática com Documentos · ARA 3882

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="Treinador de Prática com Documentos logo">

**Treinador prático de documentos acessíveis com exercícios progressivos e feedback imediato.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Treinador prático de documentos acessíveis com exercícios progressivos e feedback imediato. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Prática curta e frequente vence sessões longas e raras em habilidades de acessibilidade.
- Feedback imediato funciona melhor quando nomeia o passo exato a ajustar.
- Suba a dificuldade só depois do nível atual ficar confortável duas vezes seguidas.
- Pratique também no ambiente real: a habilidade transfere quando o contexto combina.

![Print da interface](assets/print.png)

## Como rodar

Você precisa do [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:38820> — EN by default, PT/ES in the selector (preference saved).

## Exemplo real (demo determinística)

Entradas (see `exemplo/entrada.json`):

- **Sessões de prática por semana** = `5.0`
- **Minutos por sessão** = `31.0`
- **Exercícios por sessão** = `8.0`
- **Taxa de acerto até aqui (%)** = `70.0`

Saídas:

- **Minutos de prática por semana**: `155.0`
- **Exercícios por semana**: `40.0`
- **Exercícios com acerto por semana**: `28.0`
- **Sessões em 4 semanas**: `20.0`

```console
$ ./bin/ara3882 demo
Document Practice Trainer
{"agent": "ara3882", "name": "Document Practice Trainer", "inputs": [5.0, 31.0, 8.0, 70.0], "result": [155.0, 40.0, 28.0, 20.0]}
$ ./bin/ara3882 calculate 5.0 31.0 8.0 70.0 3
```

![Figura principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3882","port":38820}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus números nunca saem desta máquina.

## Limites honestos

Auxílio de planejamento e prática, não auditoria profissional de acessibilidade nem aconselhamento de saúde: cada número é digitado por você, a demo é determinística offline e nenhuma tecnologia assistiva, leitor de tela, legendagem ou serviço de Libras roda dentro deste agente. Acessibilidade real se verifica com pessoas com deficiência usando a própria tecnologia; deveres legais (por exemplo alegações de conformidade WCAG ou a lei local de acessibilidade) pedem profissionais qualificados e fontes oficiais.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo, variante, validação, página trilíngue, exemplo de acessibilidade - skip link, foco visível, aria-live, movimento reduzido, textos alternativos - READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (38xx · Accessibility, Inclusion & Independent Living).
