
# Resultados e Discussão

## 1. Visão geral

Esta etapa apresenta os resultados obtidos na avaliação dos modelos de previsão aplicados à série temporal do indicador médio de entrega do comércio eletrônico brasileiro, construída a partir da base pública da Olist.

O objetivo foi comparar o desempenho de diferentes abordagens de previsão, utilizando um período de teste separado cronologicamente dos dados de treinamento.

## 2. Divisão dos dados

A série utilizada na modelagem foi composta por 602 observações diárias, compreendidas entre 05/01/2017 e 29/08/2018.

A divisão foi realizada respeitando a ordem temporal dos dados:

| Conjunto | Quantidade de observações |
|---|---:|
| Treinamento | 481 |
| Teste | 121 |

O treinamento foi utilizado para ajustar os modelos, enquanto o teste permitiu avaliar a capacidade de previsão em um período posterior, sem utilizar informações futuras durante o ajuste.

A data inicial do período de teste foi 01/05/2018.

## 3. Resultados dos modelos

Foram avaliados quatro resultados de modelagem: Naive, SARIMA, Prophet original e Prophet ajustado.

As métricas utilizadas foram MAE e RMSE. Em ambas, valores menores representam melhor desempenho preditivo.

| Modelo | MAE | RMSE |
|---|---:|---:|
| Naive | 4,5847 | 5,7251 |
| Prophet ajustado | 4,7022 | 6,7412 |
| SARIMA | 7,6238 | 9,0359 |
| Prophet original | 10,1699 | 12,4203 |

## 4. Interpretação dos resultados

### 4.1 Modelo Naive

O modelo Naive apresentou o melhor desempenho entre as abordagens avaliadas, alcançando MAE de 4,5847 e RMSE de 5,7251.

Esse resultado indica que a utilização do último valor observado como referência para as previsões foi suficiente para obter erros menores do que os modelos mais complexos neste experimento.

É importante destacar que a estratégia utilizada consiste em repetir o último valor da série de treinamento ao longo de todo o horizonte de previsão.

### 4.2 Modelo Prophet ajustado

O Prophet ajustado apresentou MAE de 4,7022 e RMSE de 6,7412, ficando próximo ao desempenho do modelo Naive.

A configuração foi ajustada com a retirada da sazonalidade anual, mantendo a sazonalidade semanal.

Essa alteração foi realizada porque a série histórica possui menos de dois anos de observações, o que limita a quantidade de ciclos anuais disponíveis para identificar um padrão consistente.

Embora o Prophet ajustado não tenha superado o Naive, apresentou desempenho consideravelmente melhor que a configuração original.

### 4.3 Modelo SARIMA

O modelo SARIMA apresentou MAE de 7,6238 e RMSE de 9,0359.

Apesar de incorporar componentes autorregressivos e sazonais, seu desempenho foi inferior ao dos modelos Naive e Prophet ajustado.

Esse resultado demonstra que a utilização de uma estrutura estatística mais complexa não garante, necessariamente, maior precisão nas previsões.

### 4.4 Prophet original

A configuração original do Prophet apresentou MAE de 10,1699 e RMSE de 12,4203, sendo o pior resultado entre os modelos avaliados.

A inclusão da sazonalidade anual pode ter prejudicado a previsão devido ao período histórico relativamente curto.

A comparação com a configuração ajustada reforça a importância de avaliar a adequação dos componentes sazonais às características e à extensão dos dados disponíveis.

## 5. Comparação dos modelos

O modelo Naive obteve os menores valores de MAE e RMSE, sendo a melhor abordagem neste experimento.

O Prophet ajustado apresentou resultados próximos ao baseline, indicando que a retirada da sazonalidade anual contribuiu para melhorar seu desempenho.

O SARIMA e o Prophet original apresentaram erros superiores, demonstrando que suas configurações avaliadas não foram tão adequadas ao comportamento da série no período de teste.

Os resultados evidenciam a importância de utilizar um modelo de referência simples antes de adotar métodos mais complexos. A comparação também demonstra que a escolha do modelo deve considerar as características dos dados, o horizonte de previsão e o desempenho efetivamente observado.

## 6. Limitações do estudo

Algumas limitações devem ser consideradas na interpretação dos resultados:

- O conjunto de dados possui um período histórico limitado, especialmente para a identificação de sazonalidade anual.
- A série foi construída a partir da média diária do indicador, podendo ocultar variações existentes entre pedidos individuais.
- O modelo Naive utilizado repete o último valor observado durante todo o horizonte de teste.
- O SARIMA foi avaliado com uma configuração específica, sem uma busca extensa por parâmetros.
- O Prophet foi avaliado em duas configurações, mas outras combinações de parâmetros poderiam apresentar resultados diferentes.
- Os resultados representam o comportamento do conjunto de dados analisado e não devem ser generalizados automaticamente para todas as operações de comércio eletrônico.

## 7. Conclusão

O projeto permitiu desenvolver uma análise temporal do indicador médio de entrega de pedidos do comércio eletrônico brasileiro, desde a preparação dos dados até a avaliação de modelos de previsão.

A análise exploratória identificou dependência temporal entre as observações e forneceu evidências de estacionariedade por meio do teste ADF.

Na etapa de modelagem, o modelo Naive apresentou o melhor desempenho, com MAE de 4,5847 e RMSE de 5,7251. O Prophet ajustado obteve resultados próximos, enquanto o SARIMA e o Prophet original apresentaram erros maiores.

Conclui-se que, para a série e o período de teste avaliados, a abordagem mais simples foi a que apresentou maior precisão. O resultado reforça que modelos complexos devem ser comparados com baselines e que sua adoção precisa ser justificada pelo ganho efetivo de desempenho.

Como possibilidade de continuidade, recomenda-se testar outras configurações dos modelos, ampliar o período de observação quando houver dados disponíveis e investigar variáveis adicionais que possam contribuir para explicar as variações do indicador.

## 8. Reprodutibilidade

Os procedimentos de preparação, análise exploratória, modelagem e avaliação estão documentados no notebook disponibilizado no repositório GitHub do projeto.

A execução do notebook permite acompanhar as etapas desenvolvidas e reproduzir os resultados apresentados, respeitando as dependências e a disponibilidade da base de dados utilizada.

