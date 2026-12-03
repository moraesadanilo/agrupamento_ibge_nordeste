# Perfis socioeconômicos dos municípios do Nordeste: agrupamento não-supervisionado

Projeto final da disciplina **Aprendizado Não-Supervisionado (2026.2)**.


## Integrantes

| Nome | GitHub |
|---|---|
| DANILO ARAUJO DE MORAES | [@usuario] |
| JOÃO PEDRO DE SOUZA CORINGA | [@usuario] |
| SUELTON MIGUEL DA SILVA | [@usuario] |



## Sumário

1. [Problema e pergunta de pesquisa](#1-problema-e-pergunta-de-pesquisa)
2. [Dataset](#2-Dataset-e-coleta-de-dados)
3. [Métodos comparados]()
4. [Resultados principais]()
5. [Conclusões]()
6. [Como executar](#6-como-executar)


---

## 1. Problema e pergunta de pesquisa

Este trabalho investiga a estrutura socioeconômica e demográfica dos **1.794 municípios da Região Nordeste do Brasil** por meio de técnicas de aprendizado de máquina não-supervisionado.

Os 1.794 municípios do Nordeste brasileiro diferem em economia, demografia e infraestrutura, mas agrupam-se naturalmente segundo as divisões geográficas oficiais do IBGE (Unidades da Federação).


**Pergunta investigada.**

> Como se agrupam os minicípios do Nordeste de acordo como características socioeconomicas e demográficas e não segundo as divisões geográficas oficiais do IBGE (Unidades da Federação)?



## 2. Dataset e coleta de dados

Os dados foram coletados diretamente via **API de Agregados (v3)** e **API de Localidades (v1)** do IBGE, consolidando indicadores do **Censo Demográfico 2010/2022**, **PIB dos Municípios** e **Cadastro Central de Empresas (CEMPRE)**.

* **Amostras:** 1.794 municípios (100% dos municípios dos 9 estados do Nordeste: AL, BA, CE, MA, PB, PE, PI, RN e SE).
* **Atributos:** 23 variáveis numéricas contínuas relativas/normalizadas (eliminando viés de escala populacional absoluta) + 5 metadados identificadores/geográficos.




## 6. Como executar

**Pré-requisitos:** Python 3.10+.

```bash
git clone https://github.com/moraesadanilo/agrupamento_ibge_nordeste.git
cd agrupamento_ibge_nordeste

python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate

pip install numpy pandas matplotlib seaborn scipy scikit-learn umap-learn jupyter

jupyter notebook modelagem_agrupamento.ipynb
```

Rode as células em ordem (**Kernel → Restart & Run All**). O notebook lê `data/municipios_nordeste_ibge.csv`.

**Google Colab:** clique no botão no topo deste README. O notebook já traz as células (comentadas) de clonagem do repositório  *REVERTER PARA BLOCO DE COD*.

**Reprodutibilidade:** semente base = 23 em PCA, t-SNE, UMAP, K-Means e GMM. O tempo total de execução é de [PREENCHER] minutos. O t-SNE com `method="exact"` é a etapa mais lenta.