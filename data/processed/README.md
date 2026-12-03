# Bases de Dados Processadas

## Objetivo

Esta pasta é destinada ao armazenamento das bases de dados tratadas e integradas durante a análise exploratória do Projeto de Extensão sobre desempenho logístico da Olist.

## Arquivos gerados

| Arquivo | Descrição |
|---|---|
| base_integrada.csv | Integração das bases de pedidos, clientes, itens e pagamentos |
| base_analise.csv | Pedidos entregues com datas válidas e indicadores de atraso |
| base_kpis.csv | Base enriquecida com indicadores de desempenho logístico |
| base_analitica_final.csv | Base consolidada com indicadores logísticos, geográficos e temporais |

## Características da base analítica final

- 96.470 pedidos válidos.
- 96.470 identificadores únicos de pedidos.
- 36 variáveis.
- 7.826 pedidos atrasados.
- 88.644 pedidos entregues no prazo ou antecipadamente.
- Taxa de atraso de 8,11%.
- Taxa de atraso por dia de calendário de 6,77%.
- Cobertura das 27 unidades federativas brasileiras.

## Metodologia de processamento

O tratamento dos dados contemplou:

- Conversão e validação das variáveis temporais.
- Auditoria de valores ausentes e duplicidades.
- Integração das tabelas.
- Agregação dos itens e pagamentos por pedido.
- Preservação da granularidade de um registro por pedido.
- Criação de indicadores de desempenho logístico.
- Análise de inconsistências e valores extremos.
- Validação da integridade da base final.

## Reprodução das bases processadas

Os arquivos CSV processados não foram incluídos diretamente no repositório devido ao seu volume e à possibilidade de reprodução pelo notebook.

Para gerar os arquivos:

1. Obter os nove arquivos originais da Olist.
2. Acessar o notebook final disponível na pasta notebooks.
3. Executar sequencialmente as células no Google Colab.
4. Aguardar a geração automática das bases processadas.
5. Realizar o download do pacote final de resultados.

## Evidências complementares

As 68 tabelas de resultados e os 48 gráficos produzidos durante a análise exploratória estão disponíveis na pasta resultados do repositório.

## Limitações

Os dados possuem natureza histórica e observacional. Os indicadores permitem identificar padrões e associações, mas não estabelecer relações causais.

Universidade Presbiteriana Mackenzie — Ciência de Dados — Projeto de Extensão.
