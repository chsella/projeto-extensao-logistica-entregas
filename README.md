# Análise Temporal do Indicador Médio de Entrega no Comércio Eletrônico Brasileiro

## Sobre o projeto

Projeto desenvolvido para o componente Projeto Aplicado IV, do curso de Ciência de Dados da Universidade Presbiteriana Mackenzie.

O trabalho utiliza o Brazilian E-Commerce Public Dataset by Olist para analisar o comportamento temporal do indicador médio de entrega dos pedidos e comparar modelos de previsão de séries temporais.

## Resumo

O projeto tem como objetivo analisar o comportamento temporal do indicador médio de entrega no comércio eletrônico brasileiro. Para isso, foram utilizados dados públicos da Olist, transformando registros individuais de pedidos em uma série temporal diária, agrupada pela data de compra. A metodologia contempla preparação dos dados, análise exploratória temporal, decomposição da série, teste de estacionariedade e aplicação de modelos de previsão. Foram avaliados os modelos Naive, SARIMA e Prophet, incluindo uma configuração ajustada do Prophet sem sazonalidade anual. Os resultados foram comparados por meio das métricas MAE e RMSE. O modelo Naive apresentou o melhor desempenho, com MAE de 4,5847 e RMSE de 5,7251, seguido pelo Prophet ajustado.

## Objetivo

Analisar a evolução temporal do indicador médio de entrega dos pedidos e avaliar a capacidade de diferentes modelos de séries temporais em prever seu comportamento.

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

1. Coleta dos dados públicos da Olist.
2. Limpeza e preparação dos registros.
3. Seleção dos pedidos entregues com datas válidas.
4. Construção da série temporal diária.
5. Análise exploratória e decomposição temporal.
6. Teste de estacionariedade e análise ACF/PACF.
7. Treinamento dos modelos de previsão.
8. Avaliação e comparação dos resultados.

## Modelos avaliados

- **Naive:** modelo de referência baseado no último valor observado.
- **SARIMA:** modelo estatístico que considera dependências temporais e estrutura sazonal.
- **Prophet:** modelo de previsão temporal, avaliado em configuração original e ajustada, sem sazonalidade anual.

## Resultados

| Modelo | MAE | RMSE |
|---|---:|---:|
| Naive | 4,5847 | 5,7251 |
| Prophet ajustado | 4,7022 | 6,7412 |
| SARIMA | 7,6238 | 9,0359 |
| Prophet original | 10,1699 | 12,4203 |

O modelo Naive apresentou os menores valores de MAE e RMSE entre as configurações avaliadas. O Prophet ajustado apresentou desempenho próximo, enquanto o SARIMA e o Prophet original tiveram erros superiores.

O MAPE não foi utilizado como métrica principal devido à possibilidade de valores nulos, próximos de zero ou negativos no indicador, o que compromete sua interpretação.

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

## Autoria

Ingryd Cristine Hidalgo Sella

Curso de Ciência de Dados  
Universidade Presbiteriana Mackenzie  
Projeto Aplicado IV — 2026/02
