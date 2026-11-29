# Análise Temporal do Indicador Médio de Entrega no Comércio Eletrônico Brasileiro

## Sobre o projeto

Projeto desenvolvido para o componente Projeto Aplicado IV, do curso de Ciência de Dados da Universidade Presbiteriana Mackenzie.

O trabalho utiliza o Brazilian E-Commerce Public Dataset by Olist para analisar o comportamento temporal do indicador médio de entrega dos pedidos e comparar modelos de previsão de séries temporais.

## Resumo

O projeto tem como objetivo analisar o comportamento temporal do indicador médio de entrega no comércio eletrônico brasileiro. Para isso, foram utilizados dados públicos da Olist, transformando registros individuais de pedidos em uma série temporal diária, agrupada pela data de compra. A metodologia contempla preparação dos dados, análise exploratória temporal, decomposição da série, teste de estacionariedade e aplicação de modelos de previsão. Foram avaliados os modelos Naive, SARIMA e Prophet, incluindo configurações ajustadas. O desempenho dos modelos foi comparado por meio das métricas MAE e RMSE.

## Objetivo

Analisar o comportamento temporal do indicador médio de entrega dos pedidos do comércio eletrônico brasileiro, utilizando dados públicos da Olist.

O projeto busca identificar padrões e tendências na diferença entre a data efetiva e a data estimada de entrega, além de aplicar e comparar modelos de séries temporais para prever o comportamento futuro desse indicador.

A proposta também busca avaliar a capacidade dos modelos de previsão em representar as variações do processo de entrega ao longo do tempo.

### Objetivos específicos

- Preparar e tratar os dados públicos da Olist.
- Construir uma série temporal diária.
- Investigar tendência, sazonalidade e resíduos.
- Avaliar a estacionariedade por meio do teste ADF.
- Analisar autocorrelação utilizando ACF e PACF.
- Aplicar modelos Naive, SARIMA e Prophet.
- Comparar os modelos utilizando MAE e RMSE.

## Indicador de entrega

O indicador foi calculado pela diferença entre a data efetiva e a data estimada de entrega:

`Indicador = Data real de entrega - Data estimada de entrega`

Interpretação:

- Valores negativos: entregas realizadas antes da data estimada.
- Valores próximos de zero: entregas próximas da data estimada.
- Valores positivos: entregas realizadas após a data estimada.

Os pedidos foram agrupados pela data de compra, calculando-se a média diária do indicador para a construção da série temporal.
Interpretação:

- Valores positivos: entregas antecipadas.
- Valores próximos de zero: entregas próximas da data estimada.
- Valores negativos: entregas realizadas após a data estimada.

Os pedidos foram agrupados pela data de compra, calculando-se a média diária do indicador.

## Metodologia

O desenvolvimento foi organizado nas seguintes etapas:

1. Coleta dos dados públicos do Brazilian E-Commerce Public Dataset by Olist.
2. Limpeza e preparação dos registros.
3. Seleção dos pedidos entregues com datas válidas.
4. Cálculo do indicador de entrega, pela diferença entre a data real e a data estimada.
5. Agrupamento dos pedidos pela data de compra, com cálculo da média diária do indicador.
6. Análise exploratória, decomposição da série temporal e avaliação de estacionariedade.
7. Análise das funções de autocorrelação (ACF) e autocorrelação parcial (PACF).
8. Divisão cronológica da série em conjuntos de treinamento e teste, preservando a ordem temporal.
9. Treinamento dos modelos Naive, SARIMA e Prophet.
10. Avaliação e comparação dos modelos utilizando as métricas MAE e RMSE.

## Modelos avaliados

- **Naive:** modelo de referência baseado no último valor observado.
- **SARIMA:** modelo estatístico que considera dependências temporais e estrutura sazonal.
- **Prophet:** modelo de previsão temporal, avaliado em configuração original e ajustada, sem sazonalidade anual.

## Resultados
## Resultados

Os modelos foram avaliados utilizando uma divisão cronológica entre treinamento e teste, com 121 observações no conjunto de teste.

A comparação apresentou os seguintes resultados:

| Modelo | MAE | RMSE |
|---|---:|---:|
| Naive | 4,5847 | 5,7251 |
| SARIMA | 7,6238 | 9,0359 |
| Prophet original | 10,1699 | 12,4203 |
| Prophet ajustado | 4,7022 | 6,7412 |

O modelo Naive apresentou o melhor desempenho, com os menores valores de MAE e RMSE. O Prophet ajustado também apresentou resultados próximos, enquanto SARIMA e Prophet original tiveram erros superiores.

O MAPE não foi utilizado como métrica principal devido à presença de valores nulos, próximos de zero ou negativos no indicador, o que dificulta sua interpretação.

## Base de dados

**Brazilian E-Commerce Public Dataset by Olist**

Conjunto de dados público contendo informações sobre pedidos, clientes, produtos, pagamentos e entregas do comércio eletrônico brasileiro.

## Tecnologias

- Python
- Pandas
- NumPy
- Matplotlib
- Statsmodels
- Scikit-learn
- Prophet
- Google Colab

## Conclusão

O projeto propõe a aplicação de técnicas de análise e previsão de séries temporais para investigar o comportamento do indicador médio de entrega dos pedidos da Olist.

A transformação dos registros individuais em uma série temporal diária permite analisar tendências, padrões e variações ao longo do período estudado.

A comparação entre os modelos Naive, SARIMA e Prophet será utilizada para avaliar o desempenho das diferentes abordagens de previsão.

Os resultados finais e a identificação do modelo com melhor desempenho serão consolidados após a execução definitiva dos modelos com o indicador de entrega corrigido.

## Autoria

Ingryd Cristine Hidalgo Sella

Curso de Ciência de Dados  
Universidade Presbiteriana Mackenzie  
Projeto Aplicado IV — 2026/02
