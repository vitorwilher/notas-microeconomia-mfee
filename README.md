# Notas de Aula de Microeconomia — MFEE / FGV-EPGE

Notas de aula da disciplina de **Microeconomia** do Mestrado e Doutorado em Economia (MFEE) da **FGV-EPGE**.

- **Professor:** Carlos Eugênio Ellery Lustosa da Costa
- **Autor das notas:** Vítor Wilher
- **Apostila (site):** https://vitorwilher.github.io/notas-microeconomia-mfee/
- **PDF direto:** [`docs/apostila.pdf`](docs/apostila.pdf)

As notas apresentam a microeconomia como **otimização aplicada**, seguindo o fio condutor **otimizar → equilibrar → avaliar**. Cada capítulo abre com a motivação econômica, enuncia hipóteses com precisão, desenvolve as derivações passo a passo (com caixas *"Ferramenta matemática"*), traz diagramas em TikZ e fecha com um **laboratório computacional em R** e exercícios.

## Conteúdo

| # | Capítulo |
|---|----------|
| — | Introdução |
| 1 | A Escolha Individual |
| 2 | O Problema do Consumidor |
| 3 | Equilíbrio Parcial |
| 4 | Equilíbrio Geral |
| 5 | A Teoria da Firma |
| 6 | A Escolha sob Incerteza e Finanças |
| 7 | Produção |
| 8 | Tópicos em Teoria da Escolha |
| 9 | Gabaritos das Listas 1 e 2 |

Cada capítulo inclui um **Laboratório computacional em R** — que ou *gera* a figura do capítulo (curvas de indiferença, caixa de Edgeworth, curvas de custo) ou *verifica numericamente* um teorema (simetria de Slutsky, identidade de Roy, lema de Shephard, WARP).

## Estrutura do repositório

```
.
├── README.md
├── docs/                              # site publicado via GitHub Pages
│   ├── index.html                     # página inicial
│   └── apostila.pdf                   # apostila compilada
└── Notas de Aula de Microeconomia/    # fontes em Quarto
    ├── index.qmd                      # documento mestre (front matter + includes)
    ├── aulas/*.qmd                    # um arquivo por capítulo
    ├── referencias.bib                # bibliografia
    └── epge.png                       # logo da capa
```

## Como compilar

Requer [Quarto](https://quarto.org), uma distribuição LaTeX com **LuaLaTeX** (ex.: TinyTeX) e **R** com os pacotes `ggplot2` e `dplyr` (motor `knitr`).

```bash
quarto render "Notas de Aula de Microeconomia/index.qmd"
```

O resultado é `Notas de Aula de Microeconomia/index.pdf`. Para atualizar o site, copie-o para `docs/apostila.pdf`.

## Créditos e direitos

Notas de estudo de autoria de **Vítor Wilher**, baseadas nos slides da disciplina (Prof. Carlos Eugênio da Costa), em **Jehle & Reny (2011)** e **Varian (2015)**.

> Este repositório **não** redistribui material de terceiros — livros-texto, slides originais do professor, listas e ementa da disciplina ficam de fora. Apenas as notas de autoria própria e o site são publicados aqui.
