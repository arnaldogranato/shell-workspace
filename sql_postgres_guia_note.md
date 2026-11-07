# Guia Rápido: PostgreSQL, Terminal e JSONB

## Acessando o psql

Para acessar o `psql` (ferramenta de administração do PostgreSQL), execute:

```bash
psql -U nomeuser nomebanco
```

Substitua `nomeuser` pelo nome do usuário e `nomebanco` pelo nome do banco de dados. O processo é semelhante no Windows e em outros sistemas operacionais.

### Parâmetros de conexão

```bash
psql -h host -p port -U user -W
```

| Parâmetro | Descrição                    |
|-----------|------------------------------|
| `-h`      | Host                         |
| `-p`      | Porta                        |
| `-U`      | Usuário                      |
| `-W`      | Solicita senha interativamente |

### Conexão via Terminal (Docker / Remoto)

* **Conectando a um servidor/host remoto (`bd`):**

```bash
psql -h bd -d nomebanco -c "SELECT ..."
```

* **Conectando dentro de um container Docker:**
```bash
docker exec -it nome_container psql -U usuario -d nome_banco -c "SELECT ..."
```
---

## Obter Ajuda

| Comando          | Descrição                                      |
|------------------|------------------------------------------------|
| `comando --help` | Exibe a ajuda para um comando específico       |
| `man comando`    | No Unix, acessa as páginas de manual do comando |

---

## Comandos do psql

### Navegação e saída
| Comando                  | Descrição                                      |
|--------------------------|------------------------------------------------|
| `\q`                     | Sai do psql                                    |
| `\c nomebanco nomeuser`  | Conecta a outro banco de dados                 |
| `\i /path/script.sql`    | Importa e executa um script SQL                |
| `\timing`                | Liga/desliga o cronômetro de execução          |
| `\e`                     | Abre o editor (vi) com a última consulta       |
| `\o nomearquivo`         | Inicia/termina redirecionamento da saída       |
| `\! comando_sistema`     | Executa um comando do sistema operacional      |

### Listagem de objetos
| Comando          | Descrição                                      |
|------------------|------------------------------------------------|
| `\d`             | Lista tabelas, índices, sequências ou views    |
| `\d nometabela`  | Mostra a estrutura da tabela                   |
| `\dt`            | Lista tabelas                                  |
| `\di`            | Lista índices                                  |
| `\ds`            | Lista sequências                               |
| `\dv`            | Lista views                                    |
| `\dS`            | Lista tabelas do sistema                       |
| `\dn`            | Lista esquemas                                 |
| `\dT+`           | Lista tipos de dados com detalhes              |

### Usuários, privilégios e bancos
| Comando | Descrição                                                      |
|---------|----------------------------------------------------------------|
| `\du`   | Lista usuários                                                 |
| `\dg`   | Lista grupos                                                   |
| `\dp`   | Lista privilégios                                              |
| `\l`    | Lista todos os bancos (com donos e codificações)               |

### Ajuda e formatação
| Comando           | Descrição                                      |
|-------------------|------------------------------------------------|
| `\?`              | Ajuda geral dos comandos do psql               |
| `\h *`            | Ajuda de todos os comandos SQL                 |
| `\h comandosql`   | Ajuda específica sobre um comando SQL          |
| `\H`              | Ativa/desativa saída em HTML                   |
| `\encoding`       | Exibe a codificação atual                      |

---

## Exemplos Úteis

```sql
\h CREATE DATABASE   -- Ajuda sobre CREATE DATABASE
\h CREATE ROLE       -- Ajuda sobre CREATE ROLE
```

---

## consultas rápidas e limites (limit 1)

### buscar o primeiro registro ordenado por data (mais antigo)

```sql
select * from public_tabela where tenant = 4321 order by coluna_data asc limit 1;
```

### buscar múltiplos valores usando in:

```sql
select chave_unica, documento, transacao
from nome_tabela 
where tenant = 4321 
  and documento in ('uma_docxptodd', 'outra_docxptomm');
```

---

## consultas em campos jsonb (->>):

### nível raiz do json (ex: chave "locator"):

```sql
select coluna_id, coluna_json 
from tabela_dados_api 
where tenant = 4321 
  and json_dados ->> 'locator' = 'aaa1bb';
```

### nível aninhado no json (ex: transaction -> header -> ticket):

```sql
SELECT coluna_id, coluna_json 
FROM tabela_dados_api 
WHERE tenant = 4321 
  AND json_venda -> 'Transacao' -> 'Header' ->> 'numero' = '9570000000001';
```

---

## Exportação Segura de Dados (ETL / CSV via \copy)

### Extrair o resultado de uma query diretamente para um arquivo CSV local:

```sql
psql -h bd -d nomebanco -c "\copy (SELECT * FROM nome_tabela WHERE coluna_tenant = 4321 AND coluna_doc = 'DOCXPTO9999') TO STDOUT WITH CSV HEADER DELIMITER ';';" > extracao.csv
```

### Extraindo de dentro de um container Docker:

```sql
docker exec -it container_nome psql -U nomeusr -d nome_db -c "\copy (SELECT * FROM finance_contareferencialsped ORDER BY codigo ASC) TO STDOUT WITH CSV HEADER DELIMITER ',';" > extracao_dados.csv
```

### Gerando Relatórios em HTML

Para gerar um relatório em HTML diretamente pelo PostgreSQL:

```bash
\o relatorio.html
SELECT * FROM cep_tabela WHERE uf = 'CE';
```

Isso cria o arquivo `relatorio.html` contendo os registros retornados pela consulta.

### Executando Consultas e Salvando Resultados

Para executar uma consulta e salvar o resultado em um arquivo de texto:

```bash
psql nomebanco usuario -c "SELECT nome_coluna FROM nome_tabela WHERE ativo = 'A'" > /var/tmp/arquivo_com_resultado.txt
```

---

