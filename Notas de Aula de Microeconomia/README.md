# Microeconomia — Mestrado e Doutorado FGV-EPGE (2026)

Notas de aula da disciplina de **Microeconomia** do MFEE (FGV-EPGE). Professor: **Carlos Eugênio Ellery Lustosa da Costa**. Autor das notas: **Vítor Wilher**.

Notas escritas em **Quarto** (`.qmd` → `.pdf`), organizadas **aula a aula** na ordem dos slides da disciplina, em torno do método do **individualismo metodológico**: *otimizar → equilibrar → avaliar*. O "build" do projeto é a renderização Quarto de `index.qmd`.

## Organização

As notas são compiladas por `index.qmd`, que inclui (`{{< include >}}`) os capítulos em `aulas/`, na ordem dos slides da disciplina (com "Escolha" no início, por ser pré-requisito de "Consumidor" — cadeia de dependência do Varian):

| # | Capítulo |
|---|---|
| 1 | A Escolha Individual |
| 2 | O Problema do Consumidor |
| 3 | Equilíbrio Parcial |
| 4 | Equilíbrio Geral |
| 5 | A Teoria da Firma |
| 6 | A Escolha sob Incerteza e Finanças |
| 7 | Produção |
| 8 | Tópicos em Teoria da Escolha |

O estado de escrita de cada capítulo (escrito / pendente) é mantido no `CLAUDE.md` da pasta acima.

## Convenções

- **Front matter padrão**: `format: pdf`, `pdf-engine: lualatex`, a4, 11pt, margem 2.5cm, `number-sections: true`, `lang: pt-BR`. Capa com `epge.png`.
- **LaTeX**: `amsmath,amssymb,mathtools`, `bbm`, `tikz`; comandos próprios (`\bx`, `\bp`, `\Bset`, `\pref`, `\vfun`, `\efun`, `\MRS`, …) no `include-in-header` do `index.qmd`.
- **Estrutura de capítulo**: motivação econômica → axiomas/hipóteses em caixas → derivações passo a passo → exercícios.
- **Caixas "Ferramenta matemática"**: ligam cada passo matemático ao capítulo correspondente das **Notas de Matemática** (`../../1. Matemática/Notas de Aula/`).
- **Referências**: Jehle-Reny (2011) e Varian (2015) como base; Mas-Colell (1995), Debreu (1959), Starr (2009) e clássicos em `referencias.bib`.

## Renderizar

```bash
quarto render index.qmd
```
