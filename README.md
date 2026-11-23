
# SQL Compiler Front End

## Overview

This project is a Python-based SQL compiler front end that transforms SQL scripts into structured representations through lexical analysis, parsing, and Abstract Syntax Tree (AST) construction.

Instead of treating SQL scripts as plain text, the project analyzes their structure and represents statements, expressions, and other SQL constructs as an indented AST. This makes it easier to inspect how SQL statements are organized and understand the main stages of a compiler front end.

The project focuses on parsing and structural representation. It does **not** execute SQL queries, connect to a database, or generate executable code.

## Features

The lexer and parser support a range of SQL and T-SQL-style constructs, including:

### Data Manipulation (DML)
- `SELECT`, `INSERT`, `UPDATE`, and `DELETE`
- Filtering and conditions using `WHERE`
- Grouping and aggregation using `GROUP BY` and `HAVING`
- Sorting and pagination using `ORDER BY`, `LIMIT`, and `OFFSET`
- Joins, including `INNER`, `LEFT`, `RIGHT`, and `FULL` joins
- Subqueries, Common Table Expressions (CTEs), and `UNION`

### Data Definition (DDL)
- `CREATE TABLE`
- `ALTER TABLE` with column and constraint operations
- `DROP TABLE`, `DROP VIEW`, and `DROP INDEX`
- `TRUNCATE TABLE`
- Column definitions, data types, and constraints such as primary keys, foreign keys, unique constraints, and defaults

### Expressions and Procedural Constructs
- Arithmetic, comparison, and logical operators
- String and numeric literals
- `CASE`, `WHEN`, and `THEN` expressions
- Functions such as `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `COALESCE`, and `CAST`
- Variable declarations and assignments
- Conditional and control-flow statements such as `IF`, `ELSE`, and `WHILE`
- Cursor operations, including `DECLARE`, `OPEN`, `FETCH`, `CLOSE`, and `DEALLOCATE`
- T-SQL-style statements such as `EXEC`, `PRINT`, `USE`, and `GO`
- SQL comments and different identifier forms

The AST visitor converts recognized parse-tree structures into dedicated AST node classes, which can print a readable, hierarchical representation.

> The supported syntax is limited to the constructs defined in the project grammars and implemented in the AST visitor. It is not a complete implementation of SQL or any single SQL dialect.

## How It Works

The project follows a four-stage processing pipeline:

1. **Lexical Analysis:** `SqlLexer.g4` defines the token rules. The generated `SqlLexer.py` reads SQL input and converts it into a stream of tokens.
2. **Parsing:** `SqlParser.g4` defines the grammar rules. The generated `SqlParser.py` analyzes the token stream and builds a parse tree.
3. **AST Construction:** `ASTBuilderVisitor` traverses the parse tree and creates the corresponding AST nodes.
4. **AST Output:** The AST node classes print the resulting structure as an indented tree.

The main demonstration is implemented in `ast_main.py`. It includes built-in SQL examples and demonstrates the complete lexer-to-AST pipeline, including syntax-error reporting through a custom ANTLR error listener.

## Technologies

- **Python 3** — Main programming language for the demonstration and AST implementation.
- **ANTLR 4** — Grammar definition, lexical analysis, and parsing.
- **ANTLR Python Runtime 4.13.2** — Runtime dependency required by the generated Python lexer and parser.
- **Abstract Syntax Tree (AST)** — Tree-based representation of parsed SQL statements.

The generated Python files identify ANTLR version `4.13.2`. The repository does not currently include a `requirements.txt`, `pyproject.toml`, or a declared minimum Python version.

## Requirements

- Python 3
- pip
- Internet connection for installing the ANTLR Python runtime

The generated lexer and parser are already included in the repository, so the ANTLR code-generation tool and Java are not required for normal execution.

## Installation

Clone the repository:

```bash
git clone https://github.com/fourth-year-team/sql_compiler.git
cd sql_compiler
```

### Create a virtual environment (recommended)

```bash
python -m venv .venv
```

Activate it on Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

On Linux or macOS:

```bash
source .venv/bin/activate
```

### Install the required runtime

```bash
python -m pip install --upgrade pip
python -m pip install antlr4-python3-runtime==4.13.2
```

No environment variables, API keys, or database credentials are required.

## Running the Demonstrations

Run the complete lexer, parser, and AST demonstration:

```bash
python ast_main.py
```

This script processes its built-in SQL examples, displays the tokens, generates parse trees, constructs AST nodes, and prints the resulting AST.

### Run the Parser Examples

```bash
python test-parser.py
```

This script runs predefined SQL examples through the parser and prints their parse-tree structures. It also reports syntax errors when they occur.

### Run the Lexer Demonstration

```bash
python test-lexer.py
```

This script tokenizes the currently enabled SQL examples and prints each token's type and value.

### Sample SQL File

The repository also includes:

```text
testing.sql
```

This file contains sample SQL statements for inspecting the grammar and testing SQL inputs. The demonstration scripts currently use their own embedded examples rather than loading this file automatically.

## Project Structure

```text
sql_compiler/
│
├── SqlLexer.g4              # Lexer grammar definition
├── SqlParser.g4             # Parser grammar definition
│
├── SqlLexer.py              # Generated Python lexer
├── SqlParser.py             # Generated Python parser
├── SqlParserVisitor.py      # Generated visitor base class
├── SqlParserListener.py     # Generated listener class
│
├── ast_builder.py            # Parse-tree-to-AST visitor
├── ast_nodes.py              # AST node definitions and tree printing
├── ast_main.py               # Complete lexer-to-AST demonstration
│
├── test-lexer.py             # Lexer demonstration
├── test-parser.py            # Parser examples
├── testing.sql               # Sample SQL script
│
├── SqlLexer.interp            # ANTLR lexer intermediate data
├── SqlLexer.tokens            # Generated lexer token definitions
├── SqlParser.interp           # ANTLR parser intermediate data
├── SqlParser.tokens           # Generated parser token definitions
│
├── .antlr/                    # Additional ANTLR-generated artifacts
├── SQL_Compiler/              # Git metadata/configuration files only
│
├── SQL-Compiler-output.md     # Project export output
└── SQL-Compiler-output.txt    # Project export output
```

## Limitations

- The project focuses on lexical analysis, parsing, and AST construction; it does not execute SQL statements.
- It does not connect to a database or generate executable SQL or machine code.
- SQL dialect support is limited to the syntax represented in the grammar and AST implementation.
- The grammar and AST visitor are maintained separately, so adding new syntax may require updates to both.
- No semantic analysis, database schema validation, or query optimization stage is implemented.
- The repository does not currently include a dependency manifest or a declared Python version.
- The parser scripts provide predefined examples, but there is no configured automated testing framework or comprehensive project-specific test suite.
