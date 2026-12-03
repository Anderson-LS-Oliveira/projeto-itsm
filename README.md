# ITSM – Bronze, Banco de Destino e Dashboard

## Sobre o projeto

O projeto extrai dados de chamados de TI de um banco de origem, guarda os arquivos no Azure Data Lake (camada Bronze), carrega os dados em um banco Azure SQL e apresenta os indicadores em um dashboard.

## Como funciona

```text
SQL Server (origem) -> extração -> Bronze (CSV) -> carga diária -> Azure SQL -> dashboard
```

1. O script de extração lê as 10 tabelas do banco de origem e salva um CSV de cada uma no Bronze, no caminho `itsm/<entidade>/ano=AAAA/mes=MM/dia=DD/`.
2. Uma Azure Function lê o CSV mais recente de cada tabela e carrega no banco de destino, todos os dias às 06:00 UTC (03:00 em Brasília). A carga atualiza os registros existentes e insere os novos, sem duplicar.
3. Outra rota da Azure Function consulta o banco de destino e exibe os indicadores no dashboard.

A extração é executada manualmente.

## Tecnologias utilizadas

- Python
- SQL Server e Azure SQL Database
- Azure Data Lake
- Azure Functions
- HTML, CSS e JavaScript
- Git e GitHub

## Estrutura do projeto

```text
extracao/     Script de extração para o Bronze
banco/        Script de criação das tabelas
funcao/       Azure Function (carga, indicadores e dashboard)
evidencias/   Prints e resultados
```

## Indicadores

| Indicador | Como é calculado |
|---|---|
| Total de chamados | Quantidade de chamados |
| Chamados por analista | Contagem por analista atual |
| Chamados por mês | Contagem pelo mês de criação |
| Chamados por prioridade | Contagem por prioridade |
| Chamados por status | Contagem por status atual |
| Chamados por fila | Contagem por fila atual |
| Tempo médio de resolução | Média, em horas, entre criação e resolução dos chamados resolvidos |
| Chamados com SLA estourado | Chamados com ao menos um SLA estourado, em quantidade e percentual |
| Satisfação por analista (CSAT) | Média das notas de 1 a 5 e quantidade de avaliações |

Chamados sem analista ou sem fila aparecem como "Sem analista" e "Sem fila".

## Dashboard

A Azure Function tem duas rotas:

- `/api/indicadores`: executa as consultas no banco de destino e devolve os resultados em JSON;
- `/api/dashboard`: exibe a página que lê esse JSON e monta os cartões, gráficos e a tabela.

![Dashboard ITSM](evidencias/dashboard1.png)
![Dashboard ITSM](evidencias/dashboard2.png)

## Variáveis de ambiente

As conexões são configuradas por variáveis de ambiente, sem senhas no código.

| Variável | Usada em |
|---|---|
| `SQL_CONN_STR`, `AZURE_STORAGE_CONNECTION_STRING` | Extração |
| `SQL_DEST_CONN_STR` | Criação das tabelas |
| `HOST`, `DATABASE`, `USER`, `PASSWORD`, `BRONZE_STORAGE_CONNECTION_STRING` | Azure Function |

## Como executar

1. Instalar o Python e o ODBC Driver 18 for SQL Server.
2. Instalar as bibliotecas: `pip install -r funcao/requirements.txt`
3. Configurar as variáveis de ambiente.
4. Criar as tabelas (uma vez): `python banco/run_ddl.py`
5. Executar a extração: `python extracao/extract_bronze.py`
6. Publicar a Azure Function a partir da pasta `funcao/`. A carga passa a rodar sozinha, e o dashboard fica em `https://<endereço-da-function-app>/api/dashboard`.

## Resultado

Registros carregados no banco de destino:

| Tabela | Registros |
|---|---:|
| categoria | 11 |
| cliente_organizacao | 8 |
| fila | 10 |
| sla | 9 |
| analista | 20 |
| solicitante | 20 |
| chamado | 225 |
| chamado_sla | 225 |
| chamado_status_historico | 400 |
| csat_avaliacao | 26 |