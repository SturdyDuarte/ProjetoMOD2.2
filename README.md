# Projeto MOD 2.2

Projeto acadêmico de modelagem e manipulação de dados para o gerenciamento de uma horta escolar vinculada a uma escola técnica.

O banco de dados registra voluntários, plantas, canteiros, cultivos, colheitas e doações realizadas a instituições.

## Funcionalidades

- Cadastro de voluntários e suas funções na horta.
- Controle das plantas cultivadas e de seus tipos.
- Organização dos canteiros por localização e dimensões.
- Registro dos plantios realizados por cada voluntário.
- Registro das colheitas e das respectivas quantidades.
- Controle das doações feitas a instituições.
- Consultas para análise de cultivos, colheitas e doações.

## Modelo do banco

![Diagrama conceitual e lógico](Diagrama%28conceitual%20e%20l%C3%B3gico%29.png)

O banco principal é o `ESCOLA_TECNICA` e contém sete entidades:

| Entidade | Responsabilidade |
|---|---|
| `Voluntario` | Dados pessoais, turno e série dos participantes |
| `Planta` | Nome científico, nome comum e tipo da planta |
| `Canteiro` | Nome, localização e dimensões da área de cultivo |
| `Cultivo` | Relação entre voluntário, canteiro e planta cultivada |
| `Colheita` | Quantidade colhida de uma planta em determinado canteiro |
| `Instituicao` | Dados das instituições receptoras |
| `Doacao` | Relação entre uma colheita e uma instituição |

## Tecnologias

- **Banco de dados:** MySQL
- **Linguagem:** SQL
- **Ferramentas sugeridas:** MySQL Workbench, DBeaver ou MySQL CLI

## Estrutura do repositório

```text
ProjetoMOD2.2/
├── CriaçãoDB.sql
├── AdiçãoColunas.sql
├── Inserção1.sql
├── Inserção2.sql
├── Consultas.sql
├── Diagrama(conceitual e lógico).png
└── README.md
```

## Como executar

### 1. Pré-requisitos

- MySQL instalado e em execução.
- Permissão para criar bancos de dados.
- Um cliente SQL, como MySQL Workbench, DBeaver ou terminal.

### 2. Criação do banco

Abra o arquivo `CriaçãoDB.sql` e execute seu conteúdo integralmente. Ele cria o banco `ESCOLA_TECNICA` e todas as tabelas principais.

### 3. Inclusão das colunas adicionais

Execute `AdiçãoColunas.sql` para adicionar:

- `Funcao` à tabela `Voluntario`.
- `Nome` à tabela `Canteiro`.

### 4. Inserção dos dados

Execute os arquivos de dados nesta ordem:

1. `Inserção1.sql`
2. `Inserção2.sql`

Os arquivos incluem exemplos de voluntários, plantas, canteiros, cultivos, colheitas e doações.

### 5. Execução das consultas

Abra `Consultas.sql` para executar as consultas disponíveis. Elas demonstram o uso de `JOIN`, `LEFT JOIN`, `COUNT`, `SUM`, `ORDER BY`, `GROUP BY` e funções de agregação.

## Ordem recomendada no MySQL CLI

Caso prefira executar os scripts pelo terminal, estando dentro da pasta do projeto:

```bash
mysql -u root -p < "CriaçãoDB.sql"
mysql -u root -p ESCOLA_TECNICA < "AdiçãoColunas.sql"
mysql -u root -p ESCOLA_TECNICA < "Inserção1.sql"
mysql -u root -p ESCOLA_TECNICA < "Inserção2.sql"
mysql -u root -p ESCOLA_TECNICA < "Consultas.sql"
```

Substitua `root` pelo usuário do MySQL que tiver acesso ao banco.

## Exemplos de consultas

Listar os cultivos realizados em cada canteiro:

```sql
SELECT
    c.Nome AS 'Canteiro',
    p.NomeComum AS 'Planta',
    cu.DataCultivo AS 'Data do plantio'
FROM Cultivo cu
JOIN Canteiro c ON cu.IdCanteiro = c.IdCanteiro
JOIN Planta p ON cu.IdPlanta = p.IdPlanta;
```

Listar as doações e as instituições beneficiadas:

```sql
SELECT
    i.Nome AS 'Instituição',
    d.QuantidadeDoada AS 'Quantidade',
    d.DataDoacao AS 'Data da doação'
FROM Doacao d
JOIN Instituicao i ON d.IdInstituicao = i.IdInstituicao;
```

## Observações

- A quantidade armazenada em colheitas e doações é um campo textual, pois pode conter unidades diferentes, como `kg` e `maços`.
- Alguns registros e comentários indicam cenários que podem não produzir resultados, como a consulta de datas inexistentes ou canteiros sem colheita.
- Os scripts são pensados para serem executados na ordem apresentada para evitar erros de dependência entre tabelas e dados.

## Licença

Este projeto foi desenvolvido para fins acadêmicos. A licença pode ser definida pelo responsável pelo repositório antes de uso ou distribuição externa.