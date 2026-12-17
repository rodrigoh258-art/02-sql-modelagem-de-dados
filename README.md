# SQL e Modelagem de Dados

Estudos da disciplina de SQL para Ciência de Dados da minha Pós-Graduação em Data Science e IA, praticando no Google BigQuery com o dataset público TheLook eCommerce.

## O que já aprendi

### Módulo 1 — Fundamentos
- Por que bancos de dados existem, banco relacional, chave primária (PK) e chave estrangeira (FK)
- Modelagem conceitual, lógica e física, cardinalidade
- Normalização (1FN, 2FN, 3FN)
- Modelagem dimensional: fato, dimensão, star schema e snowflake
- Data Warehouse x Data Lake, BigQuery como warehouse

### Módulo 2 — Consultas
- SELECT e FROM
- WHERE e operadores, tratando NULL
- DISTINCT, ORDER BY e LIMIT
- Agregações: COUNT, SUM, AVG, MIN, MAX e AS
- GROUP BY
- HAVING: filtrando grupos depois de agrupar
- JOIN: INNER e LEFT, casando PK com FK no ON

## Exemplo de consulta que já sei fazer

```sql
SELECT u.first_name, o.order_id
FROM `bigquery-public-data.thelook_ecommerce.users` AS u
    JOIN `bigquery-public-data.thelook_ecommerce.orders` AS o
    ON u.id = o.user_id
LIMIT 10;
```

## Próximos passos
- Subqueries
- CTEs
- Funções de texto e data
- Window functions
- Otimização de consultas
- Projeto Capstone de detecção de fraude

Um dia de cada vez, aprendendo e construindo.
