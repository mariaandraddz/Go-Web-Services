# Go-Web-Services

### Métodos HTTP
- GET -
- POST -
- PUT -
- DELETE -


### Preparação de Declarações vs Consultas Diretamente Executantes (Prepare() vs Exec()/Query())
- **DB.Exec()** (quando criamos as tabelas)
- **Prepare()+ stmt.Exec()** (quando inserimos dados no banco de dados)
- **DB.Query()** (quando buscamos dados do banco de dados)
- Usando **Prepare()** é opcional! Mas por que é interessante utilizar? Prepara uma instrução SQL - isso pode levar a um melhor desempenho se a mesma instrução for executada várias vezes (potencialmente com dados diferentes para seus placeholders)
- a declaração preparada não for fechada **(stmt.Close()**
----
Feito com carinho por <a href="https://www.linkedin.com/in/mariaeduardaandradee/">Maria Eduarda</a> 🐈
