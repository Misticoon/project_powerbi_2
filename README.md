# Department Report | Power BI + PostgreSQL

Projeto de estudo da formação **Power BI Analyst** da [DIO](https://www.dio.me/), feito para o desafio **"Processando e Transformando Dados com Power BI"**.

A ideia é praticar o caminho completo dos dados: criar um banco SQL, conectá-lo ao Power BI, tratar as tabelas no Power Query e montar um relatório simples.

**Ferramentas:** Power BI Desktop, Power Query e PostgreSQL.

## O relatório

O arquivo `desafio_dio.pbix` tem uma página, chamada **Department Report**, com dados fictícios de uma pequena empresa: 8 empregados, 3 departamentos e 6 projetos.

| Visual | O que mostra |
| --- | --- |
| Cartão | Total de horas trabalhadas nos projetos (275) |
| Cartão | Soma dos salários (281.000) |
| Barras | Salário por empregado |
| Rosca | Quantidade de projetos por localização |
| Colunas | Quantidade de departamentos por localização |
| Pizza | Número de empregados por gerente |
| Treemap | Horas trabalhadas por projeto |

## O banco de dados

O script [`script_bd_constraints.sql`](Desafio%20de%20Projeto/script_bd_constraints.sql) cria a fonte de dados do relatório no PostgreSQL. Ele monta o schema `company_constraints`, com as restrições (chaves primárias, chaves estrangeiras e validações), e insere os dados.

| Tabela | Conteúdo |
| --- | --- |
| `employee` | Empregados, salários e gerentes |
| `departament` | Departamentos e seus gerentes |
| `dept_locations` | Localizações dos departamentos |
| `project` | Projetos, localização e departamento responsável |
| `works_on` | Horas de cada empregado em cada projeto |
| `dependent` | Dependentes dos empregados |

> O nome `departament` está escrito assim desde o material original. Ele foi mantido porque o relatório depende dele.

Os outros dois scripts são o material de base do desafio, em **MySQL**. Eles ficam aqui como referência e não são necessários para o relatório.

## Transformações no Power Query

- Remoção das colunas de metadados e das que não seriam usadas.
- Renomeação das colunas para português.
- Ajuste dos tipos de dados, como salário em formato de moeda.
- Tradução dos tipos de dependente (`Son`, `Daughter` e `Spouse`).
- Preenchimento do gerente vazio (`NULL`) com `888665555`, o número do próprio empregado que não tem gerente.
- Mescla de `dept_locations` com `departament`, juntando o nome do departamento e a localização.
- Mescla de `employee` com `departament` e agrupamento para contar os empregados por gerente.

**Por que mesclar, e não acrescentar?** Porque o objetivo é relacionar registros de tabelas diferentes por uma coluna em comum, como um `JOIN` no SQL. Acrescentar apenas empilharia as linhas, como um `UNION ALL`.

## Estrutura do repositório

```text
.
├── Desafio de Projeto/
│   ├── script_bd_constraints.sql             # Banco usado no relatório (PostgreSQL)
│   ├── script_bd_company.sql                 # Material de base: criação das tabelas (MySQL)
│   └── insercao_de_dados_e_queries_sql.sql   # Material de base: dados e consultas (MySQL)
├── desafio_dio.pbix                          # Relatório do Power BI
├── .gitignore
└── README.md
```

## Como abrir

1. Instale o [Power BI Desktop](https://www.microsoft.com/pt-br/power-platform/products/power-bi/desktop) (Windows).
2. Baixe o repositório em **Code > Download ZIP** ou clone:

   ```bash
   git clone https://github.com/Misticoon/project_powerbi_2.git
   ```

3. Abra o arquivo `desafio_dio.pbix`.

Os dados já estão salvos no arquivo, então **não é preciso ter o banco para visualizar o relatório**.

### Atualizar os dados (opcional)

O relatório busca os dados em `localhost`, no banco `postgres`. Para usar o botão **Atualizar**:

1. Instale o PostgreSQL.
2. Execute o script no banco `postgres`, pelo pgAdmin ou pelo terminal:

   ```bash
   psql -U postgres -d postgres -f "Desafio de Projeto/script_bd_constraints.sql"
   ```

3. No Power BI, clique em **Atualizar** e informe o usuário e a senha do seu PostgreSQL.
