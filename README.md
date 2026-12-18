# Análise Comercial Executiva — AdventureWorks (Power BI & SQL)

Projeto de **Business Intelligence** desenvolvido para apoiar a tomada de decisão estratégica da diretoria comercial da *AdventureWorks*, analisando o desempenho de vendas no triênio **2011–2013** a partir da base relacional corporativa **AdventureWorks2022**.

---

## 🎯 Perguntas de Negócio

1. As vendas apresentaram crescimento em receita ao longo dos anos analisados?
2. Quais foram os principais territórios em termos de faturamento?
3. Quais produtos tiveram o maior valor vendido?

---

## 📊 Principais Insights e Resultados

- **Evolução de Vendas (2011–2013):** Trajetória consistente de crescimento em receita e volume transacional ao longo do período, com forte aceleração a partir de meados de 2012 e pico histórico em 2013.
- **Principais Territórios:** Concentração expressiva na América do Norte, liderada por **Southwest** (`20,2 Mi`), seguida por **Canada** (`14,0 Mi`) e **Northwest** (`13,1 Mi`). Fora da América do Norte, o principal destaque é **Australia** (`7,9 Mi`).
- **Produtos Líderes em Faturamento:** As bicicletas de alta performance concentram a maior fatia da receita — especialmente as linhas **Mountain-200** (como *Mountain-200 Black, 38* com `3,38 Mi` e *Mountain-200 Black, 42* com `3,10 Mi`) e **Road-250 / Road-150**.

### Visão Geral do Dashboard
![Dashboard AdventureWorks](img/dashboard_visao_geral.png)

---

## 🏗️ Arquitetura e Modelagem de Dados

A solução foi conectada via **DirectQuery** ao **SQL Server**, selecionando estritamente as 4 tabelas essenciais para manter o modelo leve e performático:
- `Sales.SalesTerritory`
- `Sales.SalesOrderHeader`
- `Sales.SalesOrderDetail`
- `Production.Product`

![Modelo de Dados](img/modelo_dados.png)

---

## 🧮 Medidas DAX Implementadas

```dax
Receita Total = SUM('Sales SalesOrderDetail'[LineTotal])

Quantidade Vendida = SUM('Sales SalesOrderDetail'[OrderQty])

Total Pedidos = DISTINCTCOUNT('Sales SalesOrderHeader'[SalesOrderID])
