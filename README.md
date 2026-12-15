# FUNDAMENTOS DE ANÁLISE DE DADOS E INTRODUÇÃO À IA - Estatística, Gráficos e Machine Learning

Projeto desenvolvido durante o curso Fundamentos de Inteligência Artificial e Análise de Dados, do SENAI, com foco na aplicação de conceitos estatísticos, visualização de dados e introdução ao Machine Learning utilizando Python.

A atividade utiliza uma base de dados fictícia de uma loja virtual para investigar o comportamento das compras, interpretar informações por meio de gráficos e desenvolver um primeiro modelo de Inteligência Artificial capaz de estimar o valor total de uma compra.

## 🎯 Objetivo

Explorar uma base de dados de compras de uma loja virtual para aplicar conceitos estatísticos, construir visualizações e experimentar um modelo de regressão linear, buscando responder perguntas como:

- Qual categoria de produtos apresenta a maior quantidade de compras?
- Como estão distribuídos os valores das compras?
- Qual é o comportamento dos prazos de entrega?
- Existe uma relação entre a quantidade de itens e o valor total da compra?
- É possível utilizar dados de compras anteriores para prever o valor de uma nova compra?
- Como melhorar o desempenho de um modelo de Machine Learning?

## 🔍 Etapas desenvolvidas

- Exploração dos dados: importação da base, análise de dimensões, colunas e informações estatísticas.
- Estatística descritiva: cálculo de média, mediana, desvio padrão, valores mínimos e máximos.
- Análise de categorias: identificação e comparação da quantidade de compras por categoria.
- Visualização de dados: criação de gráficos para facilitar a interpretação das informações.
- Construção de gráficos: utilização de histogramas, gráficos de dispersão e gráficos de barras.
- Análise exploratória: investigação da distribuição dos valores e das relações entre variáveis.
- Primeiro modelo de Machine Learning: treinamento de um modelo de Regressão Linear para estimar o valor total das compras.
- Avaliação do modelo: utilização do MAE (Erro Absoluto Médio) para analisar a diferença entre valores previstos e reais.
- Aprimoramento do modelo: criação de novas variáveis e comparação dos resultados antes e depois das melhorias.

## 📊 Principais descobertas

A análise da base, composta por 320 compras, permitiu identificar os seguintes resultados:

| Indicador | Resultado |
|---|---:|
| Total de compras | 320 |
| Categoria com mais compras | Casa |
| Compras na categoria Casa | 91 |
| Categoria com menos compras | Livros |
| Compras na categoria Livros | 67 |
| Média do prazo de entrega | 4,65 dias |
| Mediana do prazo de entrega | 5 dias |
| Desvio padrão do prazo | 1,60 dias |

### Avaliação do modelo de Machine Learning

Foi desenvolvido um modelo de Regressão Linear para estimar o valor total das compras.

Após o treinamento e a avaliação, foram obtidos os seguintes resultados:

| Modelo | MAE |
|---|---:|
| Modelo original | R$ 41,00 |
| Modelo melhorado | R$ 0,00 |

O aprimoramento foi realizado por meio da criação de novas variáveis, separando informações relacionadas ao subtotal e ao valor do desconto.

O resultado demonstra como a escolha e a preparação das variáveis podem influenciar o desempenho de um modelo preditivo. O erro zero representa o resultado obtido nessa base e divisão de teste, não uma garantia de desempenho equivalente em novos dados.

## 🛠️ Tecnologias utilizadas

- Python
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- Google Drive

## 📚 Principais conceitos praticados

**Estatística**

- Média e mediana.
- Desvio padrão.
- Mínimo e máximo.
- Distribuição e dispersão dos dados.
- Interpretação de resultados estatísticos.

**Visualização de Dados**

- Construção de gráficos com Matplotlib.
- Visualização estatística com Seaborn.
- Gráficos de barras.
- Histogramas.
- Gráficos de dispersão.
- Personalização de títulos, eixos e paletas de cores.

**Machine Learning**

- Introdução ao aprendizado de máquina.
- Regressão Linear.
- Variáveis de entrada (X) e variável de saída (y).
- Divisão dos dados em treino e teste com `train_test_split()`.
- Treinamento de modelos com `LinearRegression()`.
- Realização de previsões com `predict()`.
- Avaliação de desempenho com `mean_absolute_error()`.
- Engenharia de atributos (Feature Engineering).
- Comparação entre modelos.

## 🎓 Sobre o desenvolvimento

Projeto desenvolvido como parte das atividades práticas do curso Fundamentos de Inteligência Artificial e Análise de Dados — SENAI.

O notebook tem finalidade educacional e utiliza dados fictícios de uma loja virtual para exercitar conceitos de estatística, visualização de dados e desenvolvimento de modelos preditivos.

## 👩‍💻 Autora

Maria Luiza Fernandes

---

⭐ Projeto desenvolvido para consolidar conhecimentos em Python, Estatística, Visualização de Dados e Inteligência Artificial.
