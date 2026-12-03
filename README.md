# Como se agrupam os municípios do Nordeste?

Projeto final da disciplina **Aprendizado Não-Supervisionado (2026.2)**.

> **Pergunta norteadora:** como se agrupam os municípios do Nordeste de acordo com indicadores demográficos e socioeconômicos?

**Resposta em uma frase:** os 1.794 municípios formam um **contínuo**, sem grupos nitidamente separados. Dentro dele, quatro perfis ajudam a descrever a região, e um pequeno subgrupo da fronteira agrícola se destaca.

📄 [Slides em PDF](apresentacao/apresentacao.pdf) · 📓 [01 Coleta](notebooks/01_coleta_dados.ipynb) · 📓 [02 Análise e agrupamento](notebooks/02_agrupamento_municipios.ipynb)

## Integrantes

| Nome | GitHub |
|---|---|
| DANILO ARAUJO DE MORAES | @moraesadanilo |
| JOÃO PEDRO DE SOUZA CORINGA | @Devjotapedro |
| SUELTON MIGUEL DA SILVA | @sueltom |

## Sumário

1. [Problema](#1-problema)
2. [Dataset](#2-dataset)
3. [Passo a passo da análise](#3-passo-a-passo-da-análise)
4. [Métodos e hiperparâmetros](#4-métodos-e-hiperparâmetros)
5. [Resultados](#5-resultados)
6. [Limitações](#6-limitações)
7. [Como executar](#7-como-executar)
8. [Organização do repositório](#8-organização-do-repositório)

## 1. Problema

Políticas públicas costumam tratar o Nordeste como um bloco, ou dividi-lo por estado. Investigamos se os dados sugerem outra divisão: municípios parecidos em economia, trabalho, demografia, educação e saneamento, estejam onde estiverem.


## 2. Dataset

Montado pelo grupo a partir das APIs públicas do IBGE (Agregados v3, Localidades v1 e Malhas v3).

| Item | Descrição |
|---|---|
| Amostras | 1.794 municípios, dos 9 estados |
| Atributos | 20 numéricos contínuos, dos quais 18 entram no agrupamento |
| Rótulos | Não há rótulo de perfil. UF e regiões servem só para a avaliação externa |
| Fontes | Censo 2010 e 2022, PIB dos Municípios 2021, CEMPRE 2021 |
| Ausentes | Nenhum |

| Tema | Atributos |
|---|---|
| Economia | PIB e impostos per capita (log), participação de agro, indústria, serviços e administração pública |
| Trabalho | salário médio, emprego formal, ocupação formal* |
| Demografia | densidade (log), crescimento anual, urbanização, envelhecimento, dependência, crianças de 5 a 14, idosos* |
| Educação e saneamento | alfabetização, rede de água, rede de esgoto, coleta de lixo |

\* Retirados por redundância (correlação acima de 0,95 com outro atributo).

**Correções feitas na revisão da coleta.** A primeira versão trocava as tabelas de água (6803) e esgoto (6805), somava categorias com suas subcategorias (gerando percentuais acima de 100%) e misturava níveis da classificação de idade. O notebook 01 corrige os três pontos e tem testes automáticos para que não voltem.

## 3. Passo a passo da análise

| Passo | O que é feito | Onde |
|---|---|---|
| 1 | Coleta, integração e auditoria dos dados do IBGE | notebook 01 |
| 2 | Análise exploratória: assimetria e redundância | notebook 02, passos 1 e 2 |
| 3 | Pré-processamento: 18 atributos, `log(1+x)` e `StandardScaler` | notebook 02, passo 3 |
| 4 | PCA (representação), t-SNE e UMAP (visualização) | notebook 02, passo 4 |
| 5 | K-Means, hierárquico, GMM e DBSCAN na mesma representação | notebook 02, passo 5 |
| 6 | Comparação, linha de base sem grupos e robustez | notebook 02, passo 6 |
| 7 | Interpretação dos grupos, dos atípicos e da ilhota do UMAP | notebook 02, passo 7 |
| 8 | Comparação com as divisões oficiais | notebook 02, passo 8 |
| 9 | Conclusão e limitações | notebook 02, passo 9 |

## 4. Métodos e hiperparâmetros

Todos os algoritmos usam a mesma entrada: **10 componentes do PCA** (90,7% da variância).

| Método | Família | O que foi variado | Escolha e motivo |
|---|---|---|---|
| K-Means | centroides | k de 2 a 10, 10 sementes, `n_init` | k=4 e `n_init=50`: máximo local da silhueta e ARI entre sementes de 0,95 (com `n_init=1` era 0,62) |
| Hierárquico | conectividade | 4 ligações, k de 2 a 10 | Ward: `average` e `single` põem quase tudo em um grupo |
| GMM | probabilístico | 4 covariâncias, k de 1 a 10 | `full` com k=4: menor BIC |
| DBSCAN | densidade | `eps` de 1,2 a 4,0 e `min_samples` 5, 10, 20, 40 | `eps=2,8`, `min_samples=10`: usado para achar atípicos |
| t-SNE | visualização | perplexidade 10, 30, 50 e 2 sementes | só visualização |
| UMAP | visualização | `n_neighbors` 5, 15, 50 e `min_dist` 0 e 0,3 | visualização e teste de sensibilidade |

Métricas: silhueta, Davies-Bouldin, DBCV (implementado no notebook), BIC, ARI, AMI e *trustworthiness*.

## 5. Resultados

### Comparação

| Método | Grupos | Silhueta ↑ | Davies-Bouldin ↓ | DBCV ↑ | ARI com K-Means k=4 |
|---|---|---|---|---|---|
| K-Means k=2 | 2 | **0,257** | **1,57** | −0,63 | 0,28 |
| **K-Means k=4** | 4 | 0,159 | 1,81 | −0,62 | 1,00 |
| Ward k=4 | 4 | 0,122 | 2,19 | −0,58 | 0,33 |
| GMM k=4 | 4 | 0,080 | 2,37 | −0,57 | 0,31 |
| DBSCAN | 1 + 77 atípicos | não se aplica | não se aplica | não se aplica | 0,03 |

### Os quatro perfis

| Grupo | Municípios | Características |
|---|---|---|
| 0 · Rurais jovens e vulneráveis | 472 | 45% urbanos, mais crianças, 10% com rede de esgoto, dependência do setor público |
| 1 · Pequenos e envelhecidos | 817 | mais idosos, dependência do setor público, saneamento melhor que o do grupo 0 |
| 2 · Polos urbanos e de serviços | 267 | 83% urbanos, 87% alfabetizados, maior emprego formal, as nove capitais |
| 3 · Agro e indústria | 238 | maior PIB per capita, indicadores sociais apenas próximos da média, grupo mais difuso |

![Mapa dos quatro perfis](figuras/mapa.png)

### Conclusões

- **Contínuo, não ilhas.** O DBSCAN encontra uma massa única, e a silhueta em k=4 (0,16) supera por pouco a de dados sem grupos (máximo de 0,13).
- **k=4 é uma tipologia descritiva**, apoiada pelo BIC, pela estabilidade e pela interpretação. A divisão estatisticamente mais forte é k=2.
- **Subgrupo mais nítido:** 27 municípios da fronteira agrícola (sul do MA e do PI e oeste da BA), recuperados também por K-Means k=10 e Ward.
- **Os perfis não repetem os estados** (ARI de 0,06), mas a proporção varia: 75% do Maranhão está no grupo 0.

## 6. Limitações

Anos diferentes (2021 e 2022), só emprego formal, PIB que não equivale a renda, participações setoriais que somam 100%, médias que escondem desigualdade interna e **sensibilidade à escolha dos atributos**: mantendo as duas variáveis redundantes, o ARI com a partição principal cai para 0,41.

## 7. Como executar

**Pré-requisito:** [uv](https://docs.astral.sh/uv/), que instala o Python (3.14 ou superior) e as dependências fixadas em `uv.lock`.

```bash
git clone https://github.com/moraesadanilo/agrupamento_ibge_nordeste.git
cd agrupamento_ibge_nordeste
uv sync
uv run jupyter lab
```

1. *(Opcional, precisa de internet)* `notebooks/01_coleta_dados.ipynb` baixa os dados de novo. O CSV e a malha já estão em `data/`.
2. `notebooks/02_agrupamento_municipios.ipynb` refaz toda a análise. Use **Restart & Run All**; leva cerca de 5 a 10 minutos.

A semente base é 23. Pequenas diferenças podem surgir entre versões de bibliotecas e sistemas operacionais.

## 8. Organização do repositório

```
├── notebooks/
│   ├── 01_coleta_dados.ipynb            coleta, integração e auditoria
│   └── 02_agrupamento_municipios.ipynb  análise completa (relatório executável)
├── data/
│   ├── municipios_nordeste_ibge.csv     dataset final
│   └── malha_nordeste.geojson           polígonos, só para o mapa
├── figuras/                             geradas pelo notebook 02
├── apresentacao/                        slides em PDF e fonte HTML
├── pyproject.toml
└── uv.lock
```
