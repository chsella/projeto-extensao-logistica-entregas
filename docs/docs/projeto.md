
# Documentação do Projeto

## 1. Introdução


A logística é um dos fatores fundamentais para o funcionamento do comércio eletrônico, pois influencia diretamente a experiência dos consumidores e a eficiência das operações de venda e distribuição. Nesse contexto, o acompanhamento dos prazos de entrega permite identificar padrões de desempenho e compreender o comportamento das operações ao longo do tempo.

Este projeto utiliza o Brazilian E-Commerce Public Dataset by Olist, que reúne informações de pedidos realizados em plataformas de comércio eletrônico brasileiras. A partir dos dados disponibilizados, foi desenvolvida uma análise temporal do indicador médio de entrega, considerando a diferença entre a data estimada e a data efetiva de entrega dos pedidos.

A proposta foi estruturada como um problema de previsão de séries temporais, permitindo analisar o comportamento histórico do indicador e comparar diferentes modelos de previsão.

### 1.1 Objetivo geral

Analisar o comportamento temporal do indicador médio de entrega dos pedidos do conjunto de dados Olist e avaliar modelos de previsão capazes de estimar seus valores futuros.

### 1.2 Objetivos específicos

- Realizar a coleta, integração e preparação dos dados.
- Construir uma série temporal diária a partir dos pedidos válidos.
- Investigar tendências, sazonalidade e estacionariedade.
- Analisar as funções de autocorrelação (ACF) e autocorrelação parcial (PACF).
- Implementar modelos de previsão Naive, SARIMA e Prophet.
- Comparar o desempenho dos modelos por meio das métricas MAE e RMSE.
- Identificar limitações e possibilidades de melhoria da abordagem.

### 1.3 Base de dados

Foi utilizado o Brazilian E-Commerce Public Dataset by Olist, disponibilizado publicamente na plataforma Kaggle.

O conjunto de dados contém informações sobre pedidos, clientes, vendedores, produtos, pagamentos e entregas. Para este estudo, foram utilizadas principalmente as informações relacionadas às datas de compra, à previsão de entrega e à entrega efetiva.

Foram considerados os pedidos com status de entrega concluída e com datas válidas para o cálculo do indicador.

## 2. Fundamentação teórica

### 2.1 Séries temporais

Uma série temporal consiste em um conjunto de observações organizadas cronologicamente, geralmente registradas em intervalos regulares. Sua análise permite identificar padrões de comportamento, tendências, sazonalidades e possíveis variações ao longo do tempo.

Segundo Hyndman e Athanasopoulos (2021), a análise de séries temporais constitui uma abordagem importante para compreender dados históricos e desenvolver previsões de valores futuros.

Neste projeto, os dados dos pedidos foram organizados em frequência diária, permitindo acompanhar a evolução do indicador médio de entrega ao longo do período analisado.

### 2.2 Tendência, sazonalidade e resíduos

A decomposição de uma série temporal permite separar seus principais componentes:

- **Tendência:** representa o comportamento de longo prazo da série.
- **Sazonalidade:** representa padrões que se repetem em intervalos regulares.
- **Resíduos:** correspondem às variações que não são explicadas pela tendência e pela sazonalidade.

A análise desses componentes auxilia na compreensão do comportamento dos dados e na escolha de modelos de previsão.

### 2.3 Estacionariedade

Uma série temporal é considerada estacionária quando suas propriedades estatísticas, como média e variância, permanecem relativamente constantes ao longo do tempo.

O teste de Dickey-Fuller Aumentado (ADF) foi utilizado para investigar a presença de raiz unitária. A hipótese nula do teste indica a existência de raiz unitária, enquanto a rejeição dessa hipótese fornece evidências de estacionariedade.

A estacionariedade é especialmente relevante para a aplicação de modelos estatísticos de séries temporais, como o SARIMA.

### 2.4 Modelos de previsão

Foram utilizados três métodos de previsão:

**Modelo Naive**

O modelo Naive utiliza o último valor observado na série de treinamento como previsão para os períodos seguintes. Trata-se de uma referência simples, utilizada como baseline para avaliar se modelos mais complexos apresentam ganhos de desempenho.

**SARIMA**

O modelo Seasonal Autoregressive Integrated Moving Average combina componentes autorregressivos, diferenciação e médias móveis, incluindo componentes sazonais. É utilizado para modelar dependências temporais e padrões recorrentes em séries temporais.

**Prophet**

O Prophet é um método de previsão desenvolvido para trabalhar com séries temporais que podem apresentar tendências e padrões sazonais. O modelo permite configurar os componentes utilizados na previsão, incluindo a sazonalidade semanal e anual.

Neste estudo, foram avaliadas duas configurações do Prophet: uma original, com sazonalidade semanal e anual, e outra ajustada, sem sazonalidade anual.

### 2.5 Métricas de avaliação

A comparação dos modelos foi realizada utilizando duas métricas:

- **MAE (Mean Absolute Error):** calcula a média dos erros absolutos entre os valores previstos e observados.
- **RMSE (Root Mean Squared Error):** calcula a raiz quadrada da média dos erros quadráticos, atribuindo maior peso a erros de maior magnitude.

O MAPE não foi adotado como métrica principal porque o indicador analisado pode assumir valores negativos, iguais a zero ou próximos de zero, situações nas quais essa métrica pode apresentar resultados indefinidos ou distorcidos.

## 3. Diagrama da solução

O fluxo de desenvolvimento do projeto pode ser representado pelas seguintes etapas:

```mermaid
flowchart TD
    A[Base de dados Olist] --> B[Coleta e integração]
    B --> C[Limpeza e tratamento dos dados]
    C --> D[Seleção dos pedidos válidos]
    D --> E[Cálculo do indicador de entrega]
    E --> F[Agregação diária]
    F --> G[Análise exploratória]
    G --> H[Decomposição e teste ADF]
    H --> I[Análise ACF e PACF]
    I --> J[Divisão cronológica]
    J --> K[Modelo Naive]
    J --> L[Modelo SARIMA]
    J --> M[Modelos Prophet]
    K --> N[Avaliação MAE e RMSE]
    L --> N
    M --> N
    N --> O[Comparação e interpretação]
```

## 4. Análise exploratória e pré-processamento

Inicialmente, foram realizadas a leitura e a integração das tabelas disponibilizadas pelo conjunto de dados Olist.

Após o tratamento das informações, foram selecionados os pedidos com status de entrega concluída e com datas válidas de compra, previsão e entrega efetiva.

O indicador utilizado foi calculado pela seguinte expressão:

**Indicador de entrega = Data estimada de entrega − Data real de entrega**

A interpretação do indicador considera:

- Valores positivos: entrega realizada antes da data estimada.
- Valores próximos de zero: entrega próxima da data estimada.
- Valores negativos: entrega realizada após a data estimada.

Posteriormente, os valores foram agregados por data de compra, utilizando a média diária do indicador. Dessa forma, foi construída uma série temporal com frequência diária.

A base inicial de pedidos possuía 99.441 registros. Após os critérios de seleção e validação das informações, foram utilizados 96.470 pedidos válidos.

A série temporal foi preparada para a etapa de modelagem, considerando 602 observações diárias no período de 05/01/2017 a 29/08/2018.

### 4.1 Decomposição da série temporal

Foi aplicada a decomposição aditiva com período sazonal de sete dias, buscando identificar possíveis padrões semanais.

Os resultados indicaram maior influência do componente de tendência em comparação à sazonalidade semanal. Os resíduos demonstraram a presença de variações não explicadas pelos componentes de tendência e sazonalidade.

### 4.2 Teste de estacionariedade

Foi aplicado o teste ADF (Augmented Dickey-Fuller), que apresentou estatística de -4,177886 e p-valor de 0,000718.

Considerando o nível de significância de 5%, o resultado permite rejeitar a hipótese nula de presença de raiz unitária, fornecendo evidências de estacionariedade da série analisada.

### 4.3 ACF e PACF

As funções de autocorrelação (ACF) e autocorrelação parcial (PACF) foram utilizadas para investigar a dependência entre as observações ao longo do tempo.

Os resultados demonstraram forte autocorrelação nos primeiros intervalos, indicando dependência temporal entre os valores consecutivos da série.

## 5. Estratégia de modelagem

Para preservar a ordem cronológica das observações e evitar o uso de informações futuras durante o treinamento, foi realizada uma divisão temporal dos dados.

- **Treinamento:** 481 observações.
- **Teste:** 121 observações.
- **Início do período de teste:** 01/05/2018.

Foram avaliados os modelos Naive, SARIMA e Prophet, incluindo duas configurações deste último.

O modelo Naive foi utilizado como referência de desempenho. O SARIMA foi configurado com componentes autorregressivos e sazonais semanais. Já o Prophet foi avaliado inicialmente com sazonalidades semanal e anual e, posteriormente, com a retirada da sazonalidade anual.

A configuração ajustada do Prophet foi adotada considerando o tamanho limitado da série histórica, que poderia dificultar a identificação de padrões anuais consistentes.

A avaliação foi realizada sobre o mesmo período de teste, permitindo uma comparação entre os resultados dos modelos.

## Referências

BOX, George E. P.; JENKINS, Gwilym M.; REINSEL, Gregory C.; LJUNG, Greta M. **Time Series Analysis: Forecasting and Control**. 5. ed. Hoboken: Wiley, 2015.

HYNDMAN, Rob J.; ATHANASOPOULOS, George. **Forecasting: Principles and Practice**. 3. ed. Melbourne: OTexts, 2021. Disponível em: https://otexts.com/fpp3/. Acesso em: 29 nov. 2026.

TAYLOR, Sean J.; LETHAM, Benjamin. Forecasting at scale. **The American Statistician**, v. 72, n. 1, p. 37-45, 2018.

OLIST. **Brazilian E-Commerce Public Dataset by Olist**. Kaggle. Disponível em: https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce. Acesso em: 29 nov. 2026.

