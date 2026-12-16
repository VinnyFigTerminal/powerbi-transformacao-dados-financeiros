# Transformação de dados financeiros no Power BI

Projeto Power BI em formato `.pbip` que transforma a tabela `financials` do Financial Sample em um esquema estrela para analisar vendas, lucro e unidades vendidas.

## Abrir o projeto

Clone ou baixe o repositório inteiro e mantenha juntas as duas pastas do projeto. Abra `FinancialSample.pbip` no Power BI Desktop atualizado e selecione **Página Inicial > Atualizar** para carregar a amostra. Se o Power BI solicitar credenciais para a fonte Web, selecione **Anônimo**. As páginas **Vendas** e **Transformações** mostram os indicadores e as etapas do processo.

[Fonte oficial do Financial Sample](https://learn.microsoft.com/pt-br/power-bi/create-reports/sample-financial-download)

## Etapas da transformação

| Etapa | Consulta ou tabela | Implementação |
| --- | --- | --- |
| 1. Importar e tipar | `Financials_origem` | Lê a tabela Excel pela URL oficial. Apara espaços dos cabeçalhos e dos campos de texto, inclusive do cabeçalho original de `Sales`. Converte valores monetários para decimal fixo, unidades para decimal, inteiros e datas para os tipos correspondentes. A consulta de origem fica sem carga no modelo. |
| 2. Agrupar por produto | `D_Produtos` | Agrupa por produto, calcula a média de unidades, a média e a mediana de vendas, além do maior e do menor valor de venda. Ordena os produtos e gera `ProdutoID` com um índice. As estatísticas descrevem toda a amostra por produto e são recalculadas na atualização. |
| 3. Separar perfis | `D_Produtos_Detalhes` | Mantém produto, faixa de desconto, preço de venda, unidades e custo de fabricação. Remove combinações duplicadas, ordena e atribui `PerfilID`. |
| 4. Separar descontos | `D_Descontos` | Mantém uma linha por combinação distinta de faixa e valor de desconto. Ordena e atribui `DescontoID`. O valor na dimensão serve para filtragem. O valor na fato pode ser somado. |
| 5. Separar contexto de vendas | `D_Detalhes` | Mantém combinações únicas de país e segmento. Ordena e atribui `DetalheID`. |
| 6. Construir a fato | `F_Vendas` | Cria `VendaID`, faz junções externas à esquerda com as dimensões e expande as chaves. Reorganiza colunas para manter chaves, data, unidades, preços e valores financeiros. Cada linha representa um registro da amostra. Preço unitário fica sem agregação padrão. |
| 7. Criar o calendário | `D_Calendário` | Usa `CALENDAR` em DAX para gerar uma linha por dia, cobrindo anos completos entre a primeira e a última venda. Deriva ano, número do mês, mês e ano-mês. O nome do mês é ordenado pelo número. |
| 8. Configurar relações e medidas | Modelo e relatório | Conecta as cinco dimensões à fato com relações de 1 para muitos e filtro em direção única. As medidas usam `SUM` para vendas líquidas, lucro e unidades e `COUNTROWS` para registros. |

## Esquema estrela

~~~mermaid
erDiagram
    D_Produtos ||--o{ F_Vendas : ProdutoID
    D_Produtos_Detalhes ||--o{ F_Vendas : PerfilID
    D_Descontos ||--o{ F_Vendas : DescontoID
    D_Detalhes ||--o{ F_Vendas : DetalheID
    D_Calendario ||--o{ F_Vendas : Data
~~~

## Conferência dos dados

A amostra tem **700 registros**, com datas de vendas de **01/09/2013 a 01/12/2014**. A dimensão de calendário cobre de **01/01/2013 a 31/12/2014**. Sem filtros, a amostra soma **118.726.350,26** em vendas líquidas e **16.893.702,26** em lucro.
