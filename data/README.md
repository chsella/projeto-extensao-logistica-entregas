# Dados do Projeto de Extensão — Logística de Entregas

## 1. Fonte dos dados

O projeto utiliza o conjunto de dados público **Brazilian E-Commerce Public Dataset by Olist**, disponibilizado na plataforma Kaggle.

Fonte: https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

Os dados representam operações históricas de comércio eletrônico brasileiro.

## 2. Bases de dados utilizadas

| Arquivo | Descrição |
|---|---|
| olist_orders_dataset.csv | Pedidos, status e datas logísticas |
| olist_customers_dataset.csv | Identificação e localização dos clientes |
| olist_order_items_dataset.csv | Itens, produtos, vendedores e fretes |
| olist_order_payments_dataset.csv | Informações de pagamento |
| olist_order_reviews_dataset.csv | Avaliações dos clientes |
| olist_products_dataset.csv | Características dos produtos |
| olist_sellers_dataset.csv | Identificação e localização dos vendedores |
| olist_geolocation_dataset.csv | Informações geográficas |
| product_category_name_translation.csv | Tradução das categorias de produtos |

As nove bases foram submetidas à auditoria de qualidade dos dados.

## 3. Indicadores de desempenho logístico

O principal indicador utilizado foi o cumprimento do prazo estimado de entrega.

A classificação foi realizada mediante a comparação entre a data e hora efetiva da entrega e a data e hora estimada.

Também foi realizada uma análise complementar considerando somente os dias do calendário.

## 4. Variáveis analisadas

- Identificação e status dos pedidos.
- Datas de compra, aprovação, envio e entrega.
- Prazo estimado de entrega.
- Tempo de preparação e transporte.
- Localização dos clientes e vendedores.
- Valor dos produtos e do frete.
- Valor dos pagamentos.
- Quantidade de itens e vendedores.
- Ocorrência e duração dos atrasos.
- Indicadores temporais e geográficos.

As categorias dos produtos e as avaliações dos clientes foram contempladas na auditoria inicial, mas não foram aprofundadas na análise de desempenho logístico.

## 5. Tratamento dos dados

Foram realizadas as seguintes atividades:

- Identificação de valores ausentes.
- Verificação dos tipos das variáveis.
- Identificação de registros duplicados.
- Auditoria de inconsistências temporais.
- Conversão das variáveis de data.
- Integração das bases de dados.
- Agregação dos itens e pagamentos por pedido.
- Criação de indicadores logísticos.
- Análise de valores extremos pelo método IQR.
- Análise de sensibilidade.
- Validação da integridade da base analítica.

A integração principal preservou a granularidade de um registro por pedido.

## 6. Resultados consolidados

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
| Atraso médio entre pedidos atrasados | 9
