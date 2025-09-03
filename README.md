# Análise de Viabilidade para Extração de Petróleo - OilyGiant

### Visão Geral do Projeto

Este projeto foi desenvolvido para a empresa de mineração OilyGiant com o objetivo de identificar a região mais lucrativa para a perfuração de 200 novos poços de petróleo. A análise se baseia em dados geológicos de três regiões distintas, com um orçamento total de desenvolvimento de $100 milhões.

O desafio principal foi construir um modelo de Regressão Linear para prever o volume de reservas de cada poço e, em seguida, aplicar uma análise de risco utilizando a técnica de Bootstrapping para selecionar a região que oferece o maior retorno financeiro com um risco de prejuízo inferior a 2.5%.

### Dados Utilizados

Foram fornecidos três conjuntos de dados, um para cada região (geo_data_0.csv, geo_data_1.csv, geo_data_2.csv), contendo as seguintes informações:

* id: identificador único do poço de petróleo.

* f0, f1, f2: três características geológicas relevantes para a previsão.

* product: volume de reservas no poço (em milhares de barris) - nossa variável alvo.

A análise exploratória inicial confirmou a excelente qualidade dos dados, sem valores ausentes ou duplicados.

### Metodologia

O projeto foi estruturado nas seguintes etapas:

**3.1 Análise Exploratória de Dados (EDA)**
* Distribuição das Variáveis: Histogramas foram gerados para visualizar a distribuição das características e do volume de produto em cada região.

* Análise de Correlação: Mapas de calor foram utilizados para identificar a correlação entre as características e a variável alvo.

**Principais Descobertas:**

* As Regiões 0 e 2 apresentaram distribuições de dados relativamente normais.

* A Região 1 mostrou um comportamento atípico, com uma correlação linear quase perfeita (0.99) entre a característica f2 e o product, indicando um forte poder preditivo.

**3.2 Modelagem de Regressão Linear**
* Para cada região, os dados foram divididos em conjuntos de treinamento (75%) e validação (25%).

* Um modelo de Regressão Linear foi treinado para prever o product com base nas características f0, f1 e f2.

* Os modelos foram avaliados pela métrica Raiz do Erro Quadrático Médio (REQM):

  * **Região 0: REQM = 37.76**

  * **Região 1: REQM = 0.89 (extremamente baixo, como esperado pela alta correlação)**

  * **Região 2: REQM = 40.15**

**3.3 Análise de Lucro e Risco**
* Cálculo de Viabilidade: Com um custo de $500.000 por poço e uma receita de $4.500 por cada mil barris, o volume mínimo de reservas para evitar prejuízo em um poço é de 111.11 mil barris.

* **Função de Lucro:** Foi criada uma função para selecionar os 200 poços com as maiores previsões de volume e calcular o lucro real com base no volume verdadeiro desses poços.

* **Bootstrapping:** Para uma análise de risco robusta, a técnica de Bootstrapping foi aplicada com 1.000 amostras para cada região. Isso permitiu estimar:

  * O lucro médio esperado.

  * Um intervalo de confiança de 95% para o lucro.

  * A probabilidade (risco) de o projeto gerar prejuízo.

### Resultados

A análise de Bootstrapping gerou os seguintes resultados para a seleção dos 200 melhores poços em cada região:

 | Métrica                         | Região 0            | Região 1            | Região 2             |
|:--------------------------------|:--------------------|:--------------------|:---------------------|
| **Lucro Médio Estimado** | $6.06 milhões       | **$6.65 milhões** | $5.85 milhões        |
| **Intervalo de Confiança 95%** | [$0.10M, $12.46M]   | **[$1.81M, $12.06M]** | [$-0.01M, $12.12M]   |
| **Risco de Prejuízo** | 2.50%               | **0.20%** | 2.60%                |


### Conclusão e Recomendação

A análise de risco foi o fator decisivo. O critério da empresa era aceitar apenas projetos com risco de prejuízo inferior a 2.5%.

A Região 0 (risco de 2.50%) e a Região 2 (risco de 2.60%) foram descartadas, pois seus riscos atingiram ou excederam o limite aceitável.

A Região 1 foi a única que atendeu ao critério, com um risco de prejuízo de apenas 0.20%. Além disso, apresentou o maior lucro médio entre as candidatas.

Recomendação: A REGIÃO 1 é a mais indicada para o investimento em perfuração de novos poços de petróleo, pois oferece o maior potencial de lucro com o menor risco de prejuízo, alinhando-se perfeitamente com os critérios de viabilidade da OilyGiant.

### Tecnologias Utilizadas

* Python 3

* Pandas: Para manipulação e análise de dados.

* Scikit-learn: Para treinamento e avaliação do modelo de Regressão Linear.

* NumPy: Para cálculos numéricos e a técnica de Bootstrapping.

* Matplotlib & Seaborn: Para a criação de visualizações gráficas.

* Jupyter Notebook: Como ambiente de desenvolvimento para a análise.
