# Projeto de Extensão — Logística de Entregas

## Análise de desempenho logístico e identificação de fatores associados a atrasos em entregas

**Universidade Presbiteriana Mackenzie**

**Curso:** Ciência de Dados

**Aluna:** Ingryd Cristine Hidalgo Sella

**RA:** 10424934

---

## 1. Contextualização

O crescimento do comércio eletrônico brasileiro trouxe novos desafios relacionados à eficiência logística, ao cumprimento dos prazos de entrega e à experiência dos consumidores.

Este projeto utiliza dados públicos da Olist, plataforma brasileira de comércio eletrônico, para investigar padrões e características associados aos atrasos nas entregas.

A proposta consiste na aplicação de técnicas de Ciência de Dados para transformar registros operacionais em informações relevantes para o acompanhamento do desempenho logístico e o apoio à tomada de decisão.

## 2. Problema de pesquisa

Como a análise de dados pode auxiliar na identificação de fatores associados aos atrasos nas entregas e contribuir para o acompanhamento do desempenho logístico?

### Lacuna identificada

O acompanhamento isolado da quantidade de pedidos entregues não permite compreender adequadamente as diferenças de desempenho entre regiões, vendedores, períodos e características operacionais.

Dessa forma, torna-se necessário integrar diferentes fontes de dados e desenvolver indicadores que permitam identificar padrões, períodos críticos e oportunidades de melhoria.

## 3. Objetivos

### Objetivo geral

Analisar o desempenho logístico das entregas realizadas no contexto do comércio eletrônico brasileiro, identificando características associadas ao cumprimento e descumprimento dos prazos estimados.

### Objetivos específicos

- Organizar e integrar as bases de dados disponíveis.
- Avaliar a qualidade e a consistência dos registros.
- Desenvolver indicadores de desempenho logístico.
- Identificar valores extremos e inconsistências.
- Investigar diferenças geográficas nas entregas.
- Avaliar o desempenho dos vendedores.
- Comparar entregas interestaduais e intraestaduais.
- Investigar a relação entre frete e atrasos.
- Identificar períodos críticos da operação logística.
- Propor recomendações fundamentadas nos resultados.

## 4. Fonte dos dados

Foi utilizado o conjunto de dados público Brazilian E-Commerce Public Dataset by Olist.

Fonte: https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

| Base de dados | Registros originais |
|---|---:|
| Orders | 99.441 |
| Customers | 99.441 |
| Order Items | 112.650 |
| Order Payments | 103.886 |
| Order Reviews | 99.224 |
| Products | 32.951 |
| Sellers | 3.095 |
| Geolocation | 1.000.163 |
| Category Translation | 71 |

As nove bases foram submetidas à auditoria inicial de qualidade dos dados.

A integração principal utilizou informações de pedidos, clientes, itens e pagamentos, preservando a granularidade de um registro por pedido. Informações dos vendedores foram utilizadas em análises complementares.

## 5. Tecnologias utilizadas

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook
- GitHub

## 6. Metodologia

O desenvolvimento do projeto foi organizado nas seguintes etapas:

1. Carregamento e auditoria das nove bases.
2. Levantamento de metadados.
3. Identificação de valores ausentes e duplicidades.
4. Tratamento e integração dos dados.
5. Estatísticas descritivas.
6. Análise de outliers pelo método IQR.
7. Desenvolvimento de indicadores logísticos.
8. Análise geográfica.
9. Análise de vendedores e rotas.
10. Análise do valor do frete.
11. Análise temporal e sazonalidade.
12. Consolidação e exportação dos resultados.

Foram utilizadas medidas de tendência central, dispersão, quartis, percentis, distribuições de frequência e correlações de Pearson e Spearman.

Também foram realizadas análises de sensibilidade para avaliar a influência de valores extremos e dos critérios de classificação de atrasos.

## 7. Indicadores consolidados

| Indicador | Resultado |
|---|---:|
| Pedidos originais | 99.441 |
| Pedidos válidos analisados | 96.470 |
| Variáveis da base analítica final | 36 |
| Pedidos atrasados | 7.826 |
| Pedidos no prazo ou antecipados | 88.644 |
| Taxa de atraso | 8,11% |
| Taxa de cumprimento do prazo | 91,89% |
| Taxa de atraso por dia de calendário | 6,77% |
| Tempo médio de entrega | 12,56 dias |
| Tempo mediano de entrega | 10,22 dias |
| Prazo médio prometido | 23,74 dias |
| Atraso médio entre pedidos atrasados | 9,55 dias |
| Frete médio | R$ 22,79 |
| Unidades federativas analisadas | 27 |
| Meses observados | 23 |

O período de compra dos pedidos analisados compreende setembro de 2016 a agosto de 2018.

### Critérios de classificação

O indicador principal considera a diferença entre a data e hora efetiva da entrega e a data e hora estimada.

Como análise complementar, foi utilizado o critério de dias do calendário, que desconsidera diferenças de horário dentro da mesma data.

A utilização dos dois critérios permitiu avaliar a sensibilidade do indicador de atraso.

## 8. Principais resultados da análise exploratória

### 8.1. Cumprimento dos prazos

Dos 96.470 pedidos analisados, 88.644 foram entregues no prazo ou antecipadamente, enquanto 7.826 apresentaram atrasos pelo critério principal.

Embora a maior parte das entregas tenha cumprido o prazo, os pedidos atrasados apresentaram atraso médio de 9,55 dias.

### 8.2. Etapas do processo logístico

| Indicador | Pedidos no prazo | Pedidos atrasados |
|---|---:|---:|
| Tempo médio de entrega | 10,88 dias | 31,52 dias |
| Tempo médio de preparação | 2,63 dias | 5,35 dias |
| Tempo médio de transporte | 7,89 dias | 25,68 dias |

A etapa de transporte apresentou a maior diferença absoluta de duração entre os pedidos atrasados e aqueles entregues no prazo.

Esse resultado indica a importância do acompanhamento das diferentes etapas operacionais, considerando que os indicadores possuem quantidades distintas de registros válidos.

### 8.3. Desempenho geográfico

| Região | Taxa de atraso |
|---|---:|
| Nordeste | 14,33% |
| Norte | 9,80% |
| Centro-Oeste | 7,97% |
| Sudeste | 7,45% |
| Sul | 7,05% |

O Nordeste apresentou a maior taxa regional de atraso.

Entre os estados com pelo menos 100 pedidos analisados, Alagoas apresentou a maior taxa, atingindo 23,93%.

São Paulo e Rio de Janeiro concentraram conjuntamente aproximadamente 51,76% dos pedidos atrasados.

Os resultados demonstram a importância de avaliar simultaneamente a taxa de atraso e o volume absoluto de ocorrências.

### 8.4. Vendedores e rotas

Foram identificados 2.970 vendedores associados aos pedidos analisados.

A análise por vendedor utilizou pares únicos de pedido e vendedor, evitando a multiplicação de registros decorrente de pedidos com múltiplos itens.

Os 100 vendedores com maior quantidade de ocorrências concentraram aproximadamente 49,67% das associações entre pedidos atrasados e vendedores.

Na análise restrita aos pedidos com vendedor único, foram identificadas diferenças entre operações interestaduais e intraestaduais.

| Tipo de operação | Taxa de atraso | Tempo médio de entrega |
|---|---:|---:|
| Mesmo estado | 6,13% | 7,97 dias |
| Interestadual | 9,37% | 15,21 dias |

As operações interestaduais apresentaram maior duração média e maior taxa de atraso.

### 8.5. Valor do frete

O valor médio do frete foi de R$ 22,79, com mediana de R$ 17,17.

| Faixa de frete | Taxa de atraso |
|---|---:|
| Até R$ 10 | 6,22% |
| R$ 10 a R$ 20 | 7,78% |
| R$ 20 a R$ 30 | 9,06% |
| R$ 30 a R$ 50 | 9,25% |
| R$ 50 a R$ 100 | 9,64% |
| Acima de R$ 100 | 11,12% |

Apesar das diferenças entre as faixas, a correlação de Spearman entre o valor do frete e a ocorrência de atrasos foi de apenas 0,0439.

Portanto, o valor do frete não deve ser utilizado isoladamente como explicação para o descumprimento dos prazos.

### 8.6. Evolução temporal

Março de 2018 apresentou a maior taxa mensal de atraso entre os meses elegíveis, atingindo 21,36%.

Os meses de novembro de 2017, fevereiro de 2018 e março de 2018 concentraram aproximadamente 45,83% dos atrasos identificados.

A correlação de Spearman entre o volume mensal de pedidos entregues e a taxa de atraso foi de 0,6766, considerando 21 meses elegíveis.

### 8.7. Estudo de caso — Black Friday de 2017

| Indicador | Semana anterior | Janela Black Friday | Semana posterior |
|---|---:|---:|---:|
| Pedidos analisados | 1.382 | 3.356 | 1.789 |
| Pedidos atrasados | 197 | 676 | 226 |
| Taxa de atraso | 14,25% | 20,14% | 12,63% |

A janela de sete dias iniciada em 24 de novembro de 2017 apresentou crescimento de aproximadamente 142,84% no volume de pedidos analisados em relação à semana anterior.

Simultaneamente, a taxa de atraso aumentou 5,89 pontos percentuais.

Os resultados reforçam a relevância do planejamento da capacidade operacional em períodos promocionais, sem estabelecer uma relação causal.

## 9. Storytelling — Dos dados à tomada de decisão

A análise começou com 99.441 pedidos registrados na base original. Após o tratamento e a validação dos dados, foram selecionados 96.470 pedidos entregues com informações adequadas para a avaliação logística.

Inicialmente, a taxa geral de cumprimento do prazo de 91,89% indicou que a maioria das entregas apresentou desempenho satisfatório.

Entretanto, o aprofundamento da análise revelou que os atrasos não estavam distribuídos uniformemente.

As diferenças entre regiões, vendedores e operações interestaduais demonstraram que o desempenho logístico precisa ser acompanhado de forma segmentada.

A comparação das etapas operacionais identificou diferenças expressivas nos tempos de preparação e, principalmente, de transporte dos pedidos atrasados.

A investigação do frete demonstrou que custos mais elevados estão associados a entregas mais demoradas, mas possuem associação individual muito fraca com a ocorrência de atrasos.

A análise temporal identificou períodos críticos e demonstrou que maiores volumes mensais de pedidos entregues estiveram associados a maiores taxas de atraso.

Também foi observado que a redução do tempo médio de entrega não necessariamente representou uma melhoria no cumprimento dos prazos, evidenciando a importância de acompanhar os prazos prometidos aos consumidores.

Assim, o projeto demonstra como a integração de dados e a construção de indicadores podem contribuir para uma visão mais abrangente do desempenho logístico.

## 10. Recomendações

Com base nos resultados, são propostas as seguintes ações:

- Monitorar continuamente a taxa e o volume de atrasos.
- Acompanhar separadamente os tempos de preparação e transporte.
- Priorizar a investigação de regiões e operações com desempenho crítico.
- Desenvolver indicadores de acompanhamento por vendedor.
- Avaliar a adequação dos prazos prometidos aos consumidores.
- Planejar antecipadamente a capacidade logística em períodos promocionais.
- Utilizar o valor do frete como indicador complementar.
- Desenvolver mecanismos de alerta para desvios operacionais.
- Acompanhar a evolução temporal dos indicadores.

As recomendações representam oportunidades de melhoria identificadas a partir dos dados, não intervenções implementadas ou avaliadas na organização.

## 11. Resultados e evidências

O projeto produziu:

- 68 tabelas de resultados em formato CSV.
- 48 gráficos em formato PNG.
- 4 bases de dados processadas.
- 1 base analítica final com 96.470 pedidos e 36 variáveis.
- Notebook com as etapas da análise.
- Relatório acadêmico final em Word e PDF.

A base analítica final está incluída entre as quatro bases processadas.

### Acesso aos materiais

- [Notebooks da análise](notebooks/)
- [Documentação acadêmica](docs/)
- [Relatório final em PDF](docs/Relatorio_Final_Logistica_Olist.pdf)
- [Relatório final em Word](docs/Relatorio_Final_Logistica_Olist.docx)
- [Tabelas de resultados](resultados/)
- [Gráficos da análise exploratória](resultados/graficos/)
- [Indicadores consolidados](resultados/67_resumo_indicadores_finais.csv)
- [Documentação dos dados](data/README.md)
- [Bases originais](data/raw/)
- [Documentação das bases processadas](data/processed/)

## 12. Organização do repositório

| Pasta ou arquivo | Finalidade |
|---|---|
| data/raw/ | Bases originais e instruções de obtenção |
| data/processed/ | Documentação das bases processadas |
| docs/ | Relatórios e documentação acadêmica |
| notebooks/ | Notebooks de análise |
| resultados/ | Tabelas e indicadores |
| resultados/graficos/ | Visualizações produzidas |
| src/ | Códigos complementares |
| requirements.txt | Dependências do projeto |
| .gitignore | Controle de arquivos não versionados |
| README.md | Apresentação geral do projeto |

Os arquivos de etapas anteriores foram preservados para manter o histórico do desenvolvimento acadêmico.

## 13. Como reproduzir a análise

1. Baixar os nove arquivos CSV originais da Olist pelo Kaggle.
2. Acessar a pasta notebooks deste repositório.
3. Abrir o notebook final `01_Analise_Logistica_Olist_Final_ipynb.ipynb` no Google Colab.
4. Executar as células sequencialmente.
5. Selecionar os nove arquivos originais quando solicitado.
6. Aguardar o processamento e a geração dos indicadores.
7. Realizar o download do pacote final de resultados.

As versões das bibliotecas utilizadas estão documentadas no arquivo requirements.txt.

A base de geolocalização deve ser obtida diretamente na fonte original devido ao seu tamanho.

As bases processadas podem ser geradas novamente pelo notebook.

## 14. Limitações

- Os dados possuem natureza histórica e observacional.
- A análise não estabelece relações de causalidade.
- Não houve acesso a sistemas internos ou informações confidenciais da organização.
- Não estão disponíveis todas as informações sobre transportadoras, capacidade operacional e eventos externos.
- A cobertura temporal parcial limita comparações anuais e conclusões sobre sazonalidade recorrente.
- Grupos com poucos registros exigem cautela na interpretação.
- Categorias de produtos e avaliações dos clientes foram auditadas, mas não aprofundadas na análise de atrasos.

## 15. Conclusão

O projeto demonstrou a aplicação de técnicas de Ciência de Dados à investigação do desempenho logístico no comércio eletrônico brasileiro.

A integração das bases, a análise exploratória e o desenvolvimento de indicadores permitiram identificar padrões relevantes relacionados aos atrasos nas entregas.

Os resultados reforçam a importância de uma abordagem multidimensional, considerando aspectos geográficos, operacionais, temporais e comerciais.

A proposta analítica pode contribuir para o acompanhamento do desempenho logístico e para a identificação de oportunidades de melhoria nos processos de entrega.

## 16. Apresentação final

A apresentação acadêmica reúne a contextualização do problema, a metodologia, a análise exploratória, os principais resultados, o storytelling e as recomendações relacionadas ao desempenho logístico das entregas.

### Vídeo da apresentação

[![Assista à apresentação final](https://img.youtube.com/vi/aU0TtgXzj2A/0.jpg)](https://youtu.be/aU0TtgXzj2A)

[Assistir à apresentação completa no YouTube](https://youtu.be/aU0TtgXzj2A)

### Materiais da apresentação

- [Apresentação em PowerPoint](apresentacao/Apresentacao_Final_Logistica_Olist.pptx)
- [Apresentação em PDF](apresentacao/Apresentacao_Final_Logistica_Olist.pdf)
- [Roteiro da apresentação](apresentacao/Roteiro_Video_Logistica_Olist.pdf)

## 17. Referências

OLIST. Brazilian E-Commerce Public Dataset by Olist. Kaggle.

https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

Python: https://www.python.org/

Pandas: https://pandas.pydata.org/

NumPy: https://numpy.org/

Matplotlib: https://matplotlib.org/

Seaborn: https://seaborn.pydata.org/

SciPy: https://scipy.org/

Google Colab: https://colab.research.google.com/

---

**Universidade Presbiteriana Mackenzie**

**Ciência de Dados — Projeto de Extensão**

Projeto desenvolvido para fins acadêmicos.
