# Bases de Dados Originais — Olist

## Fonte dos dados

Brazilian E-Commerce Public Dataset by Olist.

Disponível em:
https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

## Arquivos utilizados no projeto

| Arquivo | Registros originais | Disponibilidade |
|---|---:|---|
| olist_orders_dataset.csv | 99.441 | Repositório |
| olist_customers_dataset.csv | 99.441 | Repositório |
| olist_order_items_dataset.csv | 112.650 | Repositório |
| olist_order_payments_dataset.csv | 103.886 | Repositório |
| olist_order_reviews_dataset.csv | 99.224 | Repositório |
| olist_products_dataset.csv | 32.951 | Repositório |
| olist_sellers_dataset.csv | 3.095 | Repositório |
| olist_geolocation_dataset.csv | 1.000.163 | Kaggle |
| product_category_name_translation.csv | 71 | Repositório |

## Base de geolocalização

O arquivo `olist_geolocation_dataset.csv` não foi disponibilizado diretamente neste repositório devido ao seu tamanho e ao limite de upload pela interface web do GitHub.

Para obtê-lo:

1. Acessar a página oficial do conjunto de dados no Kaggle.
2. Realizar o download do conjunto de dados.
3. Extrair o arquivo `olist_geolocation_dataset.csv`.
4. Armazená-lo na pasta local `data/raw` ou selecioná-lo durante o carregamento dos arquivos no Google Colab.

## Qualidade dos dados

As nove bases foram submetidas à auditoria inicial, contemplando:

- Quantidade de registros e variáveis.
- Tipos de dados.
- Valores ausentes.
- Registros duplicados.
- Integridade das chaves.
- Consistência das informações.

Na base de geolocalização, foram identificados 261.831 registros duplicados. Após sua remoção, permaneceram 738.332 registros.

Essa base não foi integrada diretamente à base analítica principal, evitando a multiplicação indevida de registros por pedido.

## Reprodução da análise

Para executar integralmente o notebook final, é necessário possuir os nove arquivos CSV originais.

O notebook realiza o tratamento, a integração e a geração das bases processadas, tabelas de resultados e gráficos.

Os arquivos originais devem ser preservados sem alterações manuais.

## Créditos

Os dados pertencem ao conjunto de dados disponibilizado pela Olist e são utilizados neste projeto para fins acadêmicos, observando os termos de utilização da fonte original.

