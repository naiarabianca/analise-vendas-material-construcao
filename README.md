# Análise de vendas de outubro: loja de material de construção

Primeiro projeto de portfólio em análise de dados, feito em Excel com uma base **fictícia** de 30 vendas de uma loja de material de construção.



## Perguntas que o projeto responde

### 1\. De onde vêm os valores não recebidos?

* Do faturamento de **R$ 11.016,80**, **19,9%** (R$ 2.187,60) ainda não foi recebido: R$ 1.368,00 pendentes e R$ 819,60 atrasados.
* **84,02%** desse valor está em vendas por **boleto** (R$ 1.838,10).
* Olhando dentro de cada forma de pagamento, **91,09%** do valor vendido por boleto está pendente ou atrasado. No cartão de crédito, são 9,40%. Pix, dinheiro e cartão de débito não têm valores em aberto.
* Todo o valor **atrasado** vem de vendas por boleto.



### 2\. Quais produtos sustentam o faturamento e quais não?

* **7 produtos** (de 29 que venderam) concentram 50% do faturamento, e **16 produtos** concentram 75% (curva ABC / Pareto).
* A categoria que mais faturou foi **Revestimentos** (20,97%). A que menos faturou foi **Acabamento** (2,42%).
* O produto **MAT022 (Interruptor simples)** não teve nenhuma venda em outubro e mantém 80 unidades em estoque (mínimo de 20), o que representa **R$ 632,00 parados**.



## Ferramentas e funções utilizadas

* **Tabelas estruturadas** do Excel para organizar as bases de produtos e vendas.
* **Funções:** `SOMA`, `SOMASE`, `SOMASES`, `CONT.SES`, `CONT.VALORES`, `PROCV` e `PROCX` (busca de preço, categoria e dados de estoque no cadastro).
* **Tabelas dinâmicas** para resumir faturamento e quantidade por produto e por categoria.
* **Cálculos de análise:** participação (%), percentual acumulado (curva ABC) e valor parado em estoque (estoque atual x valor unitário).
* **Gráficos:** barras, barras empilhadas, pizza e gráfico combinado (colunas + linha em eixo secundário) para o Pareto.
* **Dashboard** com cartões de indicadores, gráficos e textos de conclusão.



## Estrutura do arquivo

|Aba|Conteúdo|
|-|-|
|`cadastro\\\_produtos`|30 produtos, com preço, estoque e fornecedor|
|`vendas\\\_outubro`|30 pedidos de outubro/2026|
|`Análise\\\_Financeira`|Recebido x não recebido por forma de pagamento|
|`Análise\\\_prod\\\_categoria`|Curva ABC de produtos, categorias e produto sem venda|
|Dashboard|Visão final com as conclusões|

## Limitações

* A base tem apenas 30 pedidos de um único mês, então os resultados valem para **outubro, nesta base**, e não devem ser generalizados.
* Cada cliente aparece uma vez e cada pedido tem um produto, por isso não foi feita análise de recorrência de clientes.
* No cartão de crédito, o valor "pendente" pode corresponder a prazo de repasse da operadora, e não a inadimplência. A base não permite confirmar.



## Autora

\[Naiara Bianca] · \[https://www.linkedin.com/in/naiarabianca/]

