 <div align="center">

# 🗄️ SQL — Database Fundamentals

**Store data. Query with purpose. Build solid foundations.**

A practical introduction to SQL and relational databases using PostgreSQL.

Um estudo prático de SQL e bancos de dados relacionais utilizando PostgreSQL.

![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-4169E1)
![Language](https://img.shields.io/badge/Language-SQL-orange)
![Status](https://img.shields.io/badge/Status-In%20Progress-yellow)
![Documentation](https://img.shields.io/badge/Documentation-Bilingual-blue)

[English](#-english) · [Português](#-português) · [Roadmap](#-roadmap) · [Project Structure](#-project-structure)

</div>

---

<details open>
<summary><h2>🇺🇸 English</h2></summary>

## About the project

This project documents my practical learning journey with SQL and PostgreSQL.

The goal is to understand how relational databases store, organize, and manipulate information through SQL commands.

The project begins with a single table and basic data operations, building a foundation for future studies involving relationships between tables and database integration with Spring Boot.

## What you will find here

- **Database structure** — create tables and define columns, data types, and constraints.
- **Data manipulation** — insert, retrieve, update, and delete records.
- **Filtering and sorting** — use conditions to retrieve specific information.
- **Text search** — search for patterns inside text columns.
- **Basic aggregation** — count records using aggregate functions.
- **Practical SQL scripts** — commands developed and tested throughout the study.

## 1. Creating a table — `CREATE TABLE`

A table stores related information in rows and columns.

```sql
CREATE TABLE rotina (
    id SERIAL PRIMARY KEY,
    titulo VARCHAR(100) NOT NULL,
    concluida BOOLEAN NOT NULL DEFAULT FALSE
);
```

### Understanding the structure

| Element | Purpose |
|---|---|
| `SERIAL` | Generates numeric IDs automatically |
| `PRIMARY KEY` | Uniquely identifies each record |
| `VARCHAR(100)` | Stores text with a maximum length of 100 characters |
| `NOT NULL` | Prevents a column from receiving `NULL` |
| `BOOLEAN` | Stores `TRUE` or `FALSE` |
| `DEFAULT FALSE` | Uses `FALSE` when no value is provided |

## 2. Inserting data — `INSERT`

The `INSERT INTO` command adds new records to a table.

```sql
INSERT INTO rotina (titulo, concluida)
VALUES ('Study SQL', FALSE);
```

When a column has an automatic or default value, it can be omitted:

```sql
INSERT INTO rotina (titulo)
VALUES ('Learn PostgreSQL');
```

In this example, PostgreSQL generates the ID and sets `concluida` to `FALSE`.

## 3. Retrieving data — `SELECT`

The `SELECT` command retrieves information from a table.

```sql
SELECT * FROM rotina;
```

The `*` represents all columns.

Specific columns can also be selected:

```sql
SELECT titulo, concluida
FROM rotina;
```

## 4. Filtering records — `WHERE`

The `WHERE` clause filters records according to a condition.

```sql
SELECT * FROM rotina
WHERE concluida = FALSE;
```

### Combining conditions with `AND`

Both conditions must be true.

```sql
SELECT * FROM rotina
WHERE concluida = FALSE
AND id > 1;
```

### Combining conditions with `OR`

At least one condition must be true.

```sql
SELECT * FROM rotina
WHERE concluida = FALSE
OR id = 2;
```

## 5. Sorting results — `ORDER BY`

The `ORDER BY` clause organizes query results.

```sql
SELECT * FROM rotina
ORDER BY id ASC;
```

- `ASC` — ascending order.
- `DESC` — descending order.

Sorting by text is also possible:

```sql
SELECT * FROM rotina
ORDER BY titulo ASC;
```

## 6. Limiting results — `LIMIT`

The `LIMIT` clause restricts the number of records returned.

```sql
SELECT * FROM rotina
ORDER BY id DESC
LIMIT 1;
```

This query returns at most one record after sorting.

## 7. Searching text — `LIKE`

The `LIKE` operator searches for text patterns.

```sql
SELECT * FROM rotina
WHERE titulo LIKE '%SQL%';
```

The `%` wildcard represents zero or more characters.

| Pattern | Meaning |
|---|---|
| `'SQL%'` | Starts with `SQL` |
| `'%SQL'` | Ends with `SQL` |
| `'%SQL%'` | Contains `SQL` |

In PostgreSQL, `LIKE` is case-sensitive. `ILIKE` performs a case-insensitive search.

```sql
SELECT * FROM rotina
WHERE titulo ILIKE '%sql%';
```

## 8. Counting records — `COUNT`

The `COUNT` function returns the number of records matching a query.

```sql
SELECT COUNT(*) FROM rotina;
```

Counting only pending tasks:

```sql
SELECT COUNT(*) FROM rotina
WHERE concluida = FALSE;
```

`COUNT(*)` counts rows; it does not return the complete records.

## 9. Updating data — `UPDATE`

The `UPDATE` command modifies existing records.

```sql
UPDATE rotina
SET concluida = TRUE
WHERE id = 1;
```

The `WHERE` clause identifies which record should be updated.

Without a `WHERE` clause, every record in the table would be updated.

## 10. Deleting data — `DELETE`

The `DELETE` command removes records from a table.

```sql
DELETE FROM rotina
WHERE id = 1;
```

The table structure remains after deleting a record.

**Important:** Always check the `WHERE` condition before executing an `UPDATE` or `DELETE`.

## Important SQL principles

- SQL commands are terminated with a semicolon (`;`).
- Text values are written using single quotes.
- `WHERE` filters records before `ORDER BY` sorts them.
- `ORDER BY` must appear before `LIMIT`.
- `DELETE` removes records; `DROP TABLE` removes the table itself.
- Primary key values should generally remain stable after creation.
- Automatic IDs should be generated by the database instead of being manually changed.

</details>

---

<details>
<summary><h2>🇧🇷 Português</h2></summary>

## Sobre o projeto

Este projeto documenta minha jornada prática de aprendizado de SQL utilizando PostgreSQL.

O objetivo é compreender como bancos de dados relacionais armazenam, organizam e manipulam informações por meio de comandos SQL.

O estudo começa com uma única tabela e operações básicas, construindo uma base para os próximos conteúdos: relacionamentos entre tabelas e integração com Spring Boot.

## O que você encontrará aqui

- **Estrutura de banco de dados** — criação de tabelas, colunas, tipos de dados e restrições.
- **Manipulação de dados** — inserir, consultar, atualizar e excluir registros.
- **Filtros e ordenação** — utilizar condições para buscar informações específicas.
- **Pesquisa textual** — encontrar padrões dentro de colunas de texto.
- **Agregação básica** — contar registros com funções de agregação.
- **Scripts SQL práticos** — comandos desenvolvidos e testados durante os estudos.

## 1. Criando uma tabela — `CREATE TABLE`

Uma tabela armazena informações relacionadas em linhas e colunas.

```sql
CREATE TABLE rotina (
    id SERIAL PRIMARY KEY,
    titulo VARCHAR(100) NOT NULL,
    concluida BOOLEAN NOT NULL DEFAULT FALSE
);
```

### Entendendo a estrutura

| Elemento | Finalidade |
|---|---|
| `SERIAL` | Gera IDs numéricos automaticamente |
| `PRIMARY KEY` | Identifica cada registro de forma única |
| `VARCHAR(100)` | Armazena texto com até 100 caracteres |
| `NOT NULL` | Impede que a coluna receba `NULL` |
| `BOOLEAN` | Armazena `TRUE` ou `FALSE` |
| `DEFAULT FALSE` | Define `FALSE` quando nenhum valor é informado |

## 2. Inserindo dados — `INSERT`

O comando `INSERT INTO` adiciona novos registros à tabela.

```sql
INSERT INTO rotina (titulo, concluida)
VALUES ('Estudar SQL', FALSE);
```

Quando uma coluna possui valor automático ou padrão, ela pode ser omitida:

```sql
INSERT INTO rotina (titulo)
VALUES ('Aprender PostgreSQL');
```

Nesse exemplo, o PostgreSQL gera o ID e define `concluida` como `FALSE`.

## 3. Consultando dados — `SELECT`

O comando `SELECT` recupera informações de uma tabela.

```sql
SELECT * FROM rotina;
```

O `*` representa todas as colunas.

Também podemos selecionar colunas específicas:

```sql
SELECT titulo, concluida
FROM rotina;
```

## 4. Filtrando registros — `WHERE`

A cláusula `WHERE` filtra registros de acordo com uma condição.

```sql
SELECT * FROM rotina
WHERE concluida = FALSE;
```

### Combinando condições com `AND`

As duas condições precisam ser verdadeiras.

```sql
SELECT * FROM rotina
WHERE concluida = FALSE
AND id > 1;
```

### Combinando condições com `OR`

Pelo menos uma condição precisa ser verdadeira.

```sql
SELECT * FROM rotina
WHERE concluida = FALSE
OR id = 2;
```

## 5. Ordenando resultados — `ORDER BY`

A cláusula `ORDER BY` organiza os resultados da consulta.

```sql
SELECT * FROM rotina
ORDER BY id ASC;
```

- `ASC` — ordem crescente.
- `DESC` — ordem decrescente.

Também é possível ordenar pelo texto:

```sql
SELECT * FROM rotina
ORDER BY titulo ASC;
```

## 6. Limitando resultados — `LIMIT`

A cláusula `LIMIT` restringe a quantidade de registros retornados.

```sql
SELECT * FROM rotina
ORDER BY id DESC
LIMIT 1;
```

Essa consulta retorna no máximo um registro após a ordenação.

## 7. Pesquisando textos — `LIKE`

O operador `LIKE` pesquisa padrões dentro de textos.

```sql
SELECT * FROM rotina
WHERE titulo LIKE '%SQL%';
```

O caractere `%` representa zero ou mais caracteres.

| Padrão | Significado |
|---|---|
| `'SQL%'` | Começa com `SQL` |
| `'%SQL'` | Termina com `SQL` |
| `'%SQL%'` | Contém `SQL` |

No PostgreSQL, `LIKE` diferencia maiúsculas de minúsculas. O `ILIKE` realiza a pesquisa sem essa diferenciação.

```sql
SELECT * FROM rotina
WHERE titulo ILIKE '%sql%';
```

## 8. Contando registros — `COUNT`

A função `COUNT` retorna a quantidade de registros que correspondem à consulta.

```sql
SELECT COUNT(*) FROM rotina;
```

Contando apenas tarefas pendentes:

```sql
SELECT COUNT(*) FROM rotina
WHERE concluida = FALSE;
```

O `COUNT(*)` conta as linhas; ele não retorna os registros completos.

## 9. Atualizando dados — `UPDATE`

O comando `UPDATE` modifica registros existentes.

```sql
UPDATE rotina
SET concluida = TRUE
WHERE id = 1;
```

A cláusula `WHERE` identifica qual registro deve ser atualizado.

Sem `WHERE`, todos os registros da tabela seriam atualizados.

## 10. Excluindo dados — `DELETE`

O comando `DELETE` remove registros de uma tabela.

```sql
DELETE FROM rotina
WHERE id = 1;
```

A estrutura da tabela permanece após a exclusão de um registro.

**Importante:** Sempre confira a condição `WHERE` antes de executar um `UPDATE` ou `DELETE`.

## Princípios importantes de SQL

- Os comandos SQL são finalizados com ponto e vírgula (`;`).
- Valores de texto são escritos entre aspas simples.
- `WHERE` filtra os registros antes de `ORDER BY` ordená-los.
- `ORDER BY` deve aparecer antes de `LIMIT`.
- `DELETE` remove registros; `DROP TABLE` remove a própria tabela.
- Os valores de chave primária geralmente devem permanecer estáveis após a criação.
- IDs automáticos devem ser gerados pelo banco, em vez de serem alterados manualmente.

</details>

---

## 🗺️ Roadmap

<a id="-roadmap"></a>

### SQL Fundamentals / Fundamentos de SQL

- [x] Understand relational databases / Entender bancos de dados relacionais
- [x] Create tables and define constraints / Criar tabelas e definir restrições
- [x] Insert and retrieve records / Inserir e consultar registros
- [x] Update and delete records / Atualizar e excluir registros
- [x] Filter data with `WHERE`, `AND`, and `OR` / Filtrar dados com `WHERE`, `AND` e `OR`
- [x] Sort query results / Ordenar resultados
- [x] Limit query results / Limitar resultados
- [x] Search text with `LIKE` / Pesquisar textos com `LIKE`
- [x] Count records with `COUNT` / Contar registros com `COUNT`
- [ ] Organize project scripts / Organizar os scripts do projeto
- [ ] Complete the project README / Finalizar o README do projeto

### Relational SQL / SQL Relacional

- [ ] Create related tables / Criar tabelas relacionadas
- [ ] Understand foreign keys / Entender chaves estrangeiras
- [ ] Query multiple tables with `JOIN` / Consultar múltiplas tabelas com `JOIN`
- [ ] Group results with `GROUP BY` / Agrupar resultados com `GROUP BY`
- [ ] Use aggregate functions / Utilizar funções de agregação

---

## 📁 Project Structure

```text
SQL/
├── README.md
├── rotina.sql
├── categorias.sql
└── fase 2.sql
```

The SQL files contain the commands and queries developed during the study.

Os arquivos `.sql` armazenam os comandos e consultas desenvolvidos durante os estudos. O banco de dados PostgreSQL é executado separadamente e mantém os dados localmente.

*Adjust the filenames in this tree to match the actual files in the repository.*

*Atualize os nomes dos arquivos nesta estrutura para corresponder aos arquivos reais do repositório.*

---

## 🧠 Philosophy

> Learn the structure. Understand the query. Respect the data.

> Aprenda a estrutura. Entenda a consulta. Respeite os dados.

<div align="center">

Made with ☕, curiosity, and consistency.

Feito com ☕, curiosidade e consistência.

</div>
