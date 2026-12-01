
# Projeto Mini-mundo: Sistema de Gerenciamento de Biblioteca

## Descrição
Este projeto implementa a camada de persistência de dados de um **Sistema de Gerenciamento de Biblioteca** em banco de dados relacional (MySQL). O modelo lógico contempla o controle completo de acervo, catalogação de obras e autores, gestão de exemplares físicos, cadastro de leitores, controle de colaboradores/cargos e o fluxo transacional de empréstimos e devoluções.

### Estrutura do Banco de Dados (`minimundo_biblioteca`)
O esquema relacional é composto por 9 tabelas integradas por chaves primárias (`PK`) e estrangeiras (`FK`):
* **Entidades Independentes:** `LEITOR`, `CARGO`, `CATEGORIA`, `AUTOR`
* **Entidades Dependentes:** `FUNCIONARIO`, `OBRA`, `EXEMPLAR`, `EMPRESTIMO`
* **Entidade Associativa (N:N):** `OBRA_AUTOR`

---

## Pré-requisitos e Configuração do Ambiente
Para executar e avaliar os scripts deste projeto, certifique-se de possuir:
1. **SGBD:** MySQL Server (versão 8.0 ou superior).
2. **Ferramenta de Gerenciamento:** MySQL Workbench (ou cliente SQL compatível).
3. **Configuração Local:** Conexão ativa configurada na porta padrão `3306` com permissões para criação de esquemas (`CREATE DATABASE`), tabelas (`DDL`) e manipulação de registros (`DML`).
4. **Codificação:** Suporte ao conjunto de caracteres `utf8mb4` para preservação de acentuação em português.

---

## Ordem Recomendada de Execução dos Scripts
Para respeitar a integridade referencial e as dependências entre chaves estrangeiras (`FK`), os scripts devem ser executados rigorosamente na seguinte sequência:

1. **`01_ddl_criacao_tabelas.sql` (Estrutura):**
   * Cria o banco de dados `minimundo_biblioteca` e todas as 9 tabelas na ordem hierárquica (independentes primeiro, seguidas das dependentes e associativas).
2. **`02_dml_povoamento_insert.sql` (Carga Inicial):**
   * Insere os registros iniciais em `CARGO`, `CATEGORIA`, `AUTOR` e `LEITOR`, avançando para `FUNCIONARIO`, `OBRA`, `OBRA_AUTOR`, `EXEMPLAR` e, por fim, `EMPRESTIMO`.
3. **`03_dml_consultas_select.sql` (Validação e Relatórios):**
   * Executa consultas exploratórias utilizando `INNER JOIN`, filtros (`WHERE`), ordenação (`ORDER BY`) e limitação (`LIMIT`) para validar os relacionamentos entre leitores, obras, exemplares e empréstimos.
4. **`04_dml_atualizacao_update.sql` (Manutenção de Dados):**
   * Realiza atualizações pontuais condicionadas pela cláusula `WHERE` (baixa de devolução de empréstimos, atualização do estado de conservação/disponibilidade de exemplares e regularização de leitores).
5. **`05_dml_exclusao_delete.sql` (Limpeza Segura):**
   * Remove registros específicos de forma segura utilizando `WHERE`, respeitando as regras de restrição de chave estrangeira (`ON DELETE RESTRICT`) para evitar inconsistências no histórico do acervo.
```[cite: 6, 7, 8]
