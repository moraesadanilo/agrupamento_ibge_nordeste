# Perfis socioeconômicos dos municípios do Nordeste: agrupamento não-supervisionado

Projeto final da disciplina **Aprendizado Não-Supervisionado (2026.2)**.

📄 [Slides da Apresentação (PDF)](apresentacao/apresentacao.pdf) · 📓 [01. Coleta e Auditoria](notebooks/01_coleta_dados.ipynb) · 📓 [02. Análise e Agrupamento](notebooks/02_agrupamento_municipios.ipynb)

---

## Autores

| Nome | GitHub |
| :--- | :--- |
| Danilo Araujo de Moraes | [@moraesadanilo](https://github.com/moraesadanilo) |
| João Pedro de Souza Coringa | [@Devjotapedro](https://github.com/Devjotapedro) |
| Suelton Miguel da Silva | [@sueltom](https://github.com/sueltom) |

## Sumário

1. [Problema e pergunta norteadora](#1-problema-e-pergunta-norteadora)
2. [Dataset](#2-dataset)
3. [Pipeline da análise](#3-pipeline-da-análise)
4. [Métodos e hiperparâmetros](#4-métodos-e-hiperparâmetros)
5. [Resultados e conclusões](#5-resultados-e-conclusões)
6. [Limitações](#6-limitações)
7. [Como executar](#7-como-executar)
8. [Organização do repositório](#8-organização-do-repositório)

---

## 1. Problema e pergunta norteadora

Este trabalho investiga a estrutura socioeconômica e demográfica dos **1.794 municípios da Região Nordeste do Brasil** por meio de técnicas de aprendizado de máquina não-supervisionado, avaliando em que medida os padrões encontrados refletem ou transcendem as divisões geográficas oficiais do IBGE (Unidades da Federação).

> **Pergunta norteadora:** Como se agrupam os municípios do Nordeste de acordo com indicadores demográficos e socioeconômicos?

**Resposta em uma frase:** Os 1.794 municípios formam um **contínuo**, sem grupos nitidamente isolados; dentro desse espectro, **quatro perfis** descrevem bem a heterogeneidade regional, destacando-se um pequeno subgrupo na fronteira agrícola.

## 2. Dataset

Construído pelo grupo a partir das APIs públicas do IBGE (*Agregados v3*, *Localidades v1* e *Malhas v3*).

### Visão Geral
| Item | Descrição |
| :--- | :--- |
| **Amostras** | 1.794 municípios (todos os 9 estados do Nordeste) |
| **Atributos** | 20 numéricos contínuos (18 utilizados na modelagem) |
| **Rótulos** | Não há rótulo de perfil; UF e regiões servem apenas para avaliação externa |
| **Fontes** | Censo Demográfico (2010 e 2022), PIB dos Municípios (2021) e CEMPRE (2021) |
| **Dados ausentes** | Nenhum |

### Variáveis por Dimensão
| Tema | Atributos |
| :--- | :--- |
| **Economia** | PIB per capita (log), impostos per capita (log), participação de agropecuária, indústria, serviços e administração pública |
| **Trabalho** | Salário médio, emprego formal, ocupação formal\* |
| **Demografia** | Densidade demográfica (log), taxa de crescimento anual, urbanização, índice de envelhecimento, razão de dependência, proporção de crianças (5 a 14 anos) e idosos\* |
| **Educação e Saneamento** | Taxa de alfabetização, acesso à rede de água, rede de esgoto e coleta de lixo |

*\*Removidos antes do agrupamento por apresentarem redundância (correlação $> 0,95$ com outro atributo).*

> **Nota sobre auditoria de dados:** Na revisão da coleta, corrigimos três inconsistências da versão inicial: a inversão entre as tabelas de água (`6803`) e esgoto (`6805`), a soma duplicada de categorias com subcategorias (que gerava percentuais $> 100\%$) e a mistura de níveis na classificação etária. O `notebook 01` implementa essas correções junto a testes automatizados de integridade.

## 3. Pipeline da análise

| Etapa | Descrição | Localização |
| :--- | :--- | :--- |
| **1. Coleta** | Extração via API, integração e auditoria automatizada dos dados do IBGE | `notebook 01` |
| **2. Exploração** | Análise exploratória de assimetria, distribuição e redundância | `notebook 02` (passos 1 e 2) |
| **3. Pré-processamento** | Seleção de 18 atributos, transformação `log(1+x)` e padronização (`StandardScaler`) | `notebook 02` (passo 3) |
| **4. Redução de Dimensionalidade** | PCA (representação para modelagem), t-SNE e UMAP (visualização) | `notebook 02` (passo 4) |
| **5. Modelagem** | Execução de K-Means, Hierárquico, GMM e DBSCAN sobre a mesma base PCA | `notebook 02` (passo 5) |
| **6. Comparação entre clusters** | Comparação de métricas | `notebook 02` (passo 6) |
| **7. Interpretação** | Caracterização dos perfis, análise de *outliers* e investigação da ilhota no UMAP | `notebook 02` (passo 7) |
| **8. Avaliação Externa** | Confronto entre os agrupamentos obtidos e as divisões políticas oficiais | `notebook 02` (passo 8) |
| **9. Síntese** | Discussão das conclusões e limitações metodológicas | `notebook 02` (passo 9) |

## 4. Métodos e hiperparâmetros

Todos os algoritmos de agrupamento foram treinados sobre a mesma representação: **os 10 primeiros componentes principais (PCA)**, que retêm **90,7%** da variância total.

| Método | Família | Espaço de Busca | Escolha e Justificativa |
| :--- | :--- | :--- | :--- |
| **K-Means** | Centroides | $k \in [2, 10]$, 10 sementes, `n_init` | **$k=4$, `n_init=50`:** máximo local da silhueta e alta estabilidade (ARI de 0,95 entre sementes, contra 0,62 com `n_init=1`). |
| **Hierárquico** | Conectividade | 4 critérios de ligação, $k \in [2, 10]$ | **Ward ($k=4$):** ligações *single* e *average* concentram quase todos os municípios em um único grupo. |
| **GMM** | Probabilístico | 4 tipos de covariância, $k \in [1, 10]$ | **Covariância `full`, $k=4$:** atingiu o menor valor de BIC. |
| **DBSCAN** | Densidade | `eps` $\in [1,2; 4,0]$, `min_samples` $\in \{5, 10, 20, 40\}$ | **`eps=2,8`, `min_samples=10`:** utilizado especificamente para detecção de municípios atípicos (*outliers*). |
| **t-SNE** | Visualização | Perplexidade $\in \{10, 30, 50\}$, 2 sementes | Uso exclusivo para projeção visual 2D. |
| **UMAP** | Visualização | `n_neighbors` $\in \{5, 15, 50\}$, `min_dist` $\in \{0; 0,3\}$ | Projeção visual 2D e análise de sensibilidade de vizinhança. |

**Métricas avaliadas:** Silhueta, Davies-Bouldin, DBCV (implementado manualmente no notebook), BIC, ARI, AMI e *trustworthiness*.

## 5. Resultados e conclusões

### Comparação entre modelos

| Método | Grupos | Silhueta (↑) | Davies-Bouldin (↓) | DBCV (↑) | ARI vs. K-Means ($k=4$) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| K-Means ($k=2$) | 2 | **0,257** | **1,57** | −0,63 | 0,28 |
| **K-Means ($k=4$)** | **4** | **0,159** | **1,81** | **−0,62** | **1,00** |
| Ward ($k=4$) | 4 | 0,122 | 2,19 | −0,58 | 0,33 |
| GMM ($k=4$) | 4 | 0,080 | 2,37 | −0,57 | 0,31 |
| DBSCAN | 1 + 77 atípicos | — | — | — | 0,03 |

### Os quatro perfis identificados (K-Means, $k=4$)

| Perfil | Municípios | Características Principais |
| :--- | :---: | :--- |
| **0 · Rurais jovens e vulneráveis** | 472 | Baixa urbanização (45%), maior proporção de crianças, saneamento precário (apenas 10% com rede de esgoto) e forte dependência do setor público. |
| **1 · Pequenos e envelhecidos** | 817 | Maior proporção de idosos, alta dependência da administração pública, mas com infraestrutura de saneamento superior à do Grupo 0. |
| **2 · Polos urbanos e de serviços** | 267 | Alta urbanização (83%), maior taxa de alfabetização (87%), maior formalização do trabalho e presença de todas as nove capitais estaduais. |
| **3 · Agro e indústria** | 238 | Maior PIB per capita da região, mas com indicadores sociais próximos à média nordestina; configura o grupo mais heterogêneo/difuso. |

![Mapa dos quatro perfis](figuras/mapa.png)

### Principais conclusões

* **Estrutura contínua, não ilhas isoladas:** O DBSCAN agrupa quase todo o Nordeste em uma massa única, e a silhueta em $k=4$ ($0,16$) supera apenas marginalmente a linha de base de dados aleatórios sem estrutura de grupos (máximo de $0,13$).
* **Valor descritivo do $k=4$:** Embora $k=2$ apresente a divisão estatisticamente mais forte (separando polos estruturados do restante), $k=4$ oferece a melhor tipologia interpretativa, respaldada pelo critério BIC e pela estabilidade das partições.
* **Enclave da fronteira agrícola:** O subgrupo mais coeso e nítido identificado na análise reúne **27 municípios do MATOPIBA** (sul do Maranhão e Piauí, e oeste da Bahia), estrutura recuperada consistentemente pelo UMAP, Ward e K-Means ($k=10$).
* **Independência das fronteiras estaduais:** Os perfis socioeconômicos não reproduzem as divisões políticas dos estados ($\text{ARI} = 0,06$), embora existam fortes concentrações regionais — a exemplo do Maranhão, que tem 75% de seus municípios classificados no Grupo 0.

## 6. Limitações

* **Defasagem temporal:** Combinação de indicadores de anos distintos (Censo 2022 vs. PIB e CEMPRE 2021).
* **Recorte do mercado de trabalho:** Considera apenas vínculos formais, omitindo a informalidade relevante na região.
* **Natureza das variáveis:** O PIB per capita municipal não reflete necessariamente a renda apropriada pela população local; além disso, as participações setoriais somam 100%, introduzindo colinearidade composicional.
* **Agregação municipal:** Médias municipais ocultam desigualdades intraurbanas severas.
* **Sensibilidade à seleção de atributos:** A inclusão das duas variáveis redundantes removidas no pré-processamento faz o ARI em relação à partição principal cair para **0,41**.

## 7. Como executar

**Pré-requisito:** Ter o gerenciador [uv](https://docs.astral.sh/uv/) instalado (ele gerencia automaticamente o Python $\ge 3.14$ e as dependências travadas em `uv.lock`).

```bash
# 1. Clone o repositório
git clone [https://github.com/moraesadanilo/agrupamento_ibge_nordeste.git](https://github.com/moraesadanilo/agrupamento_ibge_nordeste.git)
cd agrupamento_ibge_nordeste

# 2. Instale as dependências e inicie o JupyterLab
uv sync
uv run jupyter lab
