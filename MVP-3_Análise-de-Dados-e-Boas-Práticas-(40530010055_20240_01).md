# MVP 3_Análise de Dados e Boas Práticas (40530010055_20240_01)
## Análise de Churn de Clientes

## Descrição Dataset
O dataset contém dados de marketing com informações sobre compras de produtos alimentícios, como vinhos, carnes, frutas, peixes, entre outros, além de características demográficas dos clientes, como renda, número de filhos, nível de educação e estado civil.

## Objetivo Dataset
As campanhas de marketing recentes não foram tão eficazes quanto se esperava. Eu preciso analisar o conjunto de dados para entender esse problema e propor soluções baseadas em dados.

## Como fazer?
Como fazer?
O foco será explorar e analisar o comportamento dos clientes para entender os padrões que influenciam o sucesso ou fracasso das campanhas e o total de gastos dos consumidores. O processo será realizado em três fases principais:

Análise Exploratória de Dados:

Explorar o conjunto de dados para verificar padrões de consumo, gastos por categoria de produto e impacto de campanhas no comportamento de compras.
Identificar variáveis que influenciam o sucesso das campanhas e o gasto total do cliente (MntTotal), como:
Renda (Income).
Número de filhos (Kidhome e Teenhome).
Número de compras em diferentes canais (NumWebPurchases, NumStorePurchases, etc.).
Verificar valores faltantes, outliers, e transformar variáveis quando necessário, para obter uma base de dados adequada para a análise.
Modelagem Estatística e Regressão:

Implementar um modelo de regressão supervisionada para prever o gasto total de um cliente (MntTotal) com base nas variáveis demográficas e de comportamento de compra.
Utilizar testes estatísticos para verificar se campanhas de marketing específicas influenciam significativamente o comportamento de compra, por exemplo:
Relação entre compras de ouro e conservadorismo dos clientes.
Impacto do status marital e nível educacional no consumo de produtos específicos, como peixe.
Avaliar o desempenho do modelo com métricas apropriadas (R², MSE, etc.) para entender quais fatores mais influenciam o gasto total.
Proposição de Soluções Baseadas em Dados:

Interpretar os resultados estatísticos e identificar fatores que afetam o sucesso das campanhas, como os canais de vendas mais utilizados, perfil de clientes mais responsivos às campanhas e categorias de produtos mais vendidas.
Soluções sugeridas podem incluir:
Foco em clientes de maior potencial de gasto (identificados pela renda ou perfil familiar).
Ajuste nas estratégias de marketing para explorar produtos com melhor performance.
Identificação de campanhas subótimas e sugestões de melhoria com base em dados demográficos e comportamento de compra.



### Nesta documentação você poderá navegar detalhadamente no pipeline,  terá acesso ao **Código Comentado**, ao  **Notebook** e **Código Completo**.<br>
 O Pipeline feito no **Databricks Community**.<br> Possui: COLETA, MODELAGEM, CARGA E ANÁLISE.<br>
***
### Veja o Notebook executado:  >>>> Clique no Link >>> [NOTEBOOK](https://databricks-prod-cloudfront.cloud.databricks.com/public/4027ec902e239c93eaaa8714f173bcfc/2119130910003572/3608314656485938/1632602246551414/latest.html)<br>
***
### No código você irá encontrar blocos com as seguintes funções: 

  1. Tratamento de ambiente e Importações Necessárias.
  2. Coleta.
  3. Esquema das tabelas.
  4. Análises de PK e FK.
  5. Distribuição de Valores Categóricos.
  6. Primeira Carga com Spark.
  7. Análise de Qualidade de Dados.
  8. JOINs.
  9. Carga Final.
  10. Análises de Cancelamento por Atributo, com display de percentual de cancelamento, com filtro e sem filtro.
  11. Análises Preditivas e ML
  12. Prever clientes com maior potencial de cancelamento usando o modelo de Árvore de Decisão
  13. Análise de Correlação (Resposta 1)
  14. Análise Temporal (Resposta 2)
  15. Análise de Distribuição de taxa de cancelamento (Resposta 1)
  16. Matriz de Confusão
  17. Curva ROC
  18. Top 10 clientes com maior probabilidade de cancelar
  19. 'SELECT' dos Top 10 Clientes



## Perguntas
 ( _As análises, respostas e soluções seguem em cada resposta respectiva._ )
### A) Quais características dos clientes estão mais associadas ao cancelamento?
[Resposta: 1](https://github.com/jcbertucci/datawarehouse-datasets/wiki/Resposta-1)
### B) As ligações ao call center tem relação com churn?
[Resposta: 2](https://github.com/jcbertucci/datawarehouse-datasets/wiki/Resposta-2)
### C) Quais Estados estão mais associados ao churn?
[Resposta: 3](https://github.com/jcbertucci/datawarehouse-datasets/wiki/Resposta-3)
### D) Qual a relação entre os motivos de cancelamento e o churn?
[Resposta: 4](https://github.com/jcbertucci/datawarehouse-datasets/wiki/Resposta-4)

## Base de Dados
#### A base de dados definida possui 5 tabelas, (1) Fato e (4) de Dimensão e foram todas alocadas no GitHub:

```https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/DimCliente.xlsx
 https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/DimAssinatura.xlsx
 https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/DimDataCallCenter.xlsx
 https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/DimEstados.xlsx
 https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/Fato_Cancelamento.xlsx
```
## Modelagem, Relacionamentos e Catálogo
[Modelagem](https://github.com/jcbertucci/datawarehouse-datasets/wiki/Modelagem,-Relacionamentos-e-Cat%C3%A1logo)
 
## ETL - código comentado
[Cod_Comentado](https://github.com/jcbertucci/datawarehouse-datasets/wiki/C%C3%B3digo-Comentado)


