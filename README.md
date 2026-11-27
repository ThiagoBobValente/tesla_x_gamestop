# 📈 Extração e Visualização de Dados Financeiros: Tesla e GameStop

## 📌 Sobre o Projeto

Este projeto tem como objetivo aplicar técnicas de extração, manipulação e visualização de dados financeiros utilizando Python.

O estudo concentra-se em duas empresas de capital aberto: **Tesla (TSLA)** e **GameStop (GME)**.

Através da biblioteca `yfinance`, são extraídos dados históricos dos preços das ações. Além disso, utilizando técnicas de Web Scraping com `Requests` e `BeautifulSoup`, são coletadas informações sobre a receita trimestral das duas empresas.

Após a extração e preparação dos dados, são desenvolvidos gráficos interativos utilizando Plotly, permitindo visualizar e comparar a evolução histórica dos preços das ações e das receitas empresariais.

O projeto faz parte de um exercício prático de análise de dados desenvolvido no contexto do IBM Developer Skills Network.

## 🎯 Objetivos

- Extrair dados históricos de ações utilizando a biblioteca yfinance.
- Aplicar técnicas de Web Scraping para coletar informações financeiras.
- Utilizar Pandas para organizar e manipular conjuntos de dados.
- Extrair informações de tabelas HTML utilizando BeautifulSoup.
- Preparar e limpar dados financeiros para análise.
- Desenvolver visualizações interativas utilizando Plotly.
- Analisar a evolução histórica dos preços das ações e das receitas trimestrais.

## 🛠️ Tecnologias e Bibliotecas

| Tecnologia | Finalidade |
|---|---|
| Python | Linguagem de programação principal. |
| Pandas | Manipulação, limpeza e organização dos dados. |
| yfinance | Extração de dados históricos do mercado financeiro. |
| Requests | Realização de requisições HTTP para obtenção de páginas web. |
| BeautifulSoup | Extração de informações de documentos HTML. |
| Plotly | Criação de gráficos interativos. |
| Plotly Graph Objects | Construção e personalização das visualizações. |

## 📊 Empresas Analisadas

### 1. Tesla (TSLA)

A primeira etapa consiste na extração dos dados históricos das ações da Tesla utilizando a biblioteca `yfinance`.

São coletadas informações como:

- Data da negociação.
- Preço de abertura (Open).
- Preço máximo (High).
- Preço mínimo (Low).
- Preço de fechamento (Close).
- Volume negociado (Volume).
- Dividendos (Dividends).
- Desdobramentos de ações (Stock Splits).

Também são coletados dados da receita trimestral da empresa por meio de Web Scraping.

### 2. GameStop (GME)

A segunda etapa segue uma abordagem semelhante, utilizando o símbolo de negociação GME para extrair os dados históricos das ações da GameStop.

Além dos dados de mercado, são coletadas informações sobre a receita trimestral da empresa, permitindo construir uma visualização conjunta dos indicadores financeiros.

## 🔎 Metodologia

O desenvolvimento do projeto foi dividido em seis etapas principais:

### Etapa 1 — Extração dos dados históricos da Tesla

Utilização da biblioteca `yfinance` para obter o histórico de negociação das ações da Tesla.

Os dados são armazenados em um DataFrame Pandas e organizados para facilitar sua análise.

### Etapa 2 — Web Scraping da receita da Tesla

Utilização das bibliotecas `Requests` e `BeautifulSoup` para acessar e extrair os dados de receita trimestral disponíveis em uma página HTML.

Os dados são organizados em um DataFrame contendo duas colunas:

- Date
- Revenue

Também é realizada a limpeza dos valores financeiros, removendo símbolos monetários e separadores de milhares.

### Etapa 3 — Extração dos dados históricos da GameStop

Aplicação da biblioteca `yfinance` para obter o histórico de preços das ações da GameStop.

Os dados são armazenados e organizados utilizando Pandas.

### Etapa 4 — Web Scraping da receita da GameStop

Extração dos dados de receita trimestral da GameStop utilizando `Requests` e `BeautifulSoup`.

As informações são organizadas em um DataFrame e passam por um processo de limpeza e preparação.

### Etapa 5 — Visualização dos dados da Tesla

Utilização da função `make_graph()` para construir um gráfico com duas visualizações:

- Histórico do preço das ações da Tesla.
- Histórico da receita trimestral da Tesla.

### Etapa 6 — Visualização dos dados da GameStop

Aplicação da mesma função para visualizar conjuntamente a evolução dos preços das ações e da receita trimestral da GameStop.

As visualizações apresentam dados até junho de 2021.

## 📈 Visualizações

A função `make_graph()` utiliza Plotly para construir gráficos com dois painéis:

**Gráfico superior: Historical Share Price**

Apresenta a evolução histórica do preço de fechamento das ações.

**Gráfico inferior: Historical Revenue**

Apresenta a evolução histórica da receita trimestral da empresa.

Essa abordagem permite observar os indicadores financeiros em uma mesma visualização e compreender melhor suas trajetórias ao longo do tempo.

## 🚀 Como Executar o Projeto

### 1. Clone o repositório

```bash
git clone https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO.git
```

### 2. Acesse a pasta do projeto

```bash
cd NOME-DO-REPOSITORIO
```

### 3. Instale as dependências

```bash
pip install pandas yfinance requests beautifulsoup4 plotly
```

### 4. Execute o notebook

Abra o arquivo `.ipynb` utilizando Jupyter Notebook, JupyterLab ou Google Colab.

Execute as células sequencialmente para realizar a extração, preparação e visualização dos dados.

## 📚 Principais Aprendizados

O desenvolvimento deste projeto proporcionou experiência prática com diferentes etapas do processo de análise de dados:

- Extração de dados financeiros através de APIs e bibliotecas Python.
- Web Scraping para coleta de informações em páginas HTML.
- Manipulação e transformação de dados utilizando Pandas.
- Limpeza e preparação de dados para análise.
- Criação de gráficos interativos com Plotly.
- Construção de funções reutilizáveis para visualização de dados.
- Integração de diferentes fontes de dados em um mesmo projeto.

## 🔮 Possíveis Melhorias Futuras

Como oportunidades de evolução, o projeto poderá receber novas funcionalidades:

- Atualização automática dos dados financeiros.
- Comparação direta entre Tesla e GameStop.
- Análise de indicadores financeiros adicionais.
- Identificação de tendências nos preços das ações.
- Desenvolvimento de um dashboard interativo com Streamlit.
- Implementação de análises exploratórias de dados (EDA).
- Inclusão de indicadores estatísticos e financeiros.

## 👨‍💻 Autor

Projeto desenvolvido como parte dos estudos práticos em Python, Ciência de Dados, extração de dados e visualização de informações financeiras.

**Objetivo:** desenvolver competências em Data Science através da aplicação prática de técnicas de coleta, manipulação, tratamento e visualização de dados.

---

⭐ Se este projeto foi útil ou interessante, considere deixar uma estrela no repositório!
