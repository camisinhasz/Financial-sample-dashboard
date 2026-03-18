# Relatório Power BI — Financial Sample

Projeto desenvolvido como desafio da DIO (Formação Power BI Analyst), replicando as páginas de relatório trabalhadas em aula e criando a terceira página proposta como desafio.

---

## Estrutura do relatório

O arquivo `Financial_Sample_Dashboard.xlsx` contém quatro abas:

**financials**
Dataset base com 3.600 registros simulando o Financial Sample da Microsoft. Campos: Segment, Country, Product, Discount Band, Units Sold, Manufacturing Price, Sale Price, Gross Sales, Discounts, Sales, COGS, Profit, Date, Month Number, Month Name, Year.

**Relatório - Pág 1** *(réplica da aula)*
- 4 KPI cards: Vendas Totais, Lucro Total, Unidades Vendidas, Margem Média
- Gráfico de barras: Vendas por País
- Gráfico de pizza: Lucro por Segmento
- Gráfico de linha: Evolução mensal de vendas — 2014

**Relatório - Pág 2** *(réplica da aula)*
- Gráfico de colunas: Vendas por Produto
- Gráfico de colunas: Lucro por Produto
- Gráfico de pizza: Vendas por Faixa de Desconto

**Relatório - Pág 3** *(desafio)*
Composta pelos três visuais solicitados:

| Visual | Descrição |
|---|---|
| Mapa 1 | Soma de Sales e Unidades Vendidas por País |
| Mapa 2 | Soma de Lucro (Profit) por País |
| Pizza | Lucro por Segmento (com % e valor) |

> Os visuais de mapa interativo são nativos do Power BI Desktop. Nesta versão Excel estão os equivalentes em gráfico de barras horizontais + tabelas de dados, prontos para importação no Power BI.

---

## Campos utilizados nos visuais

| Visual | Campos |
|---|---|
| Mapa 1 | Country (localização), Sales (tamanho bolha), Units Sold (dica de ferramenta) |
| Mapa 2 | Country (localização), Profit (cor/tamanho) |
| Pizza | Segment (legenda), Profit (valor) |

---

## Dataset

Baseado no **Financial Sample** da Microsoft, utilizado na formação Power BI Analyst da DIO.
Repositório original: https://github.com/julianazanelatto/power_bi_analyst

---

## Como usar no Power BI Desktop

1. Abra o Power BI Desktop
2. Importe o arquivo `Financial_Sample_Dashboard.xlsx`, aba `financials`
3. Crie as três páginas conforme descrito acima
4. Para a Página 3: use o visual **Mapa** (ou **Mapa Preenchido**) com Country no campo Location
5. Publique no Power BI Service e compartilhe como suplemento no PowerPoint

---

## Tecnologias

- Microsoft Excel / Power BI Desktop
- Python + openpyxl (geração do dataset e gráficos auxiliares)
- pandas (agregações e pivôs)
