# Requisitos Funcionais — ETL de Pedidos Olist

Este documento especifica as funcionalidades necessárias para o sistema de ETL de pedidos do Olist, conforme modelado no `spec/00_problem.md`. O objetivo é garantir que cada fluxo crítico seja suportado por requisitos testáveis e centrados no ator.

## Detalhamento dos Requisitos

### RF-01: Ingestão Programada do S3
- **ID**: RF-01
- **Descrição**: Quando o agendador disparar (previsto para 03h), o sistema deve extrair o arquivo CSV diário do Amazon S3.
- **Ator**: Agendador
- **Prioridade**: Must

### RF-02: Normalização de Dados de Marketplace
- **ID**: RF-02
- **Descrição**: Quando os dados brutos forem lidos, o sistema deve converter tipos de dados e padronizar o schema para o formato analítico.
- **Ator**: ETL
- **Prioridade**: Must

### RF-03: Validação e Quarentena de Registros
- **ID**: RF-03
- **Descrição**: Quando um registro falhar em regras de integridade ou tipos, o sistema deve mover este registro para uma tabela de quarentena (Dead Letter Queue).
- **Ator**: ETL
- **Prioridade**: Must

### RF-04: Carga de Dados Analíticos (Dimensional)
- **ID**: RF-04
- **Descrição**: Quando os dados forem transformados e validados, o sistema deve persistir as informações no banco de dados Postgres seguindo o modelo dimensional definido.
- **Ator**: Postgres
- **Prioridade**: Must

### RF-05: Garantia de Idempotência
- **ID**: RF-05
- **Descrição**: Quando o pipeline for re-executado para uma mesma data, o sistema deve sobrescrever ou ignorar registros existentes para evitar duplicidade.
- **Ator**: ETL
- **Prioridade**: Must

### RF-06: Reconciliação Automatizada (Origem vs Destino)
- **ID**: RF-06
- **Descrição**: Quando a carga no Postgres for concluída, o sistema deve comparar os totais de registros e somas financeiras entre o CSV (S3) e a tabela final.
- **Ator**: ETL
- **Prioridade**: Must

### RF-07: Visualização de KPIs Executivos
- **ID**: RF-07
- **Descrição**: Quando os dados estiverem disponíveis no Postgres, o sistema deve atualizar os dashboards de crescimento e operação.
- **Ator**: Grafana
- **Prioridade**: Must

### RF-08: Alerta de Falha Crítica
- **ID**: RF-08
- **Descrição**: Quando o pipeline encontrar um erro crítico ou falha na reconciliação, o sistema deve registrar um alerta para o time de SRE.
- **Ator**: ETL
- **Prioridade**: Should

### RF-09: Auditoria de Processamento
- **ID**: RF-09
- **Descrição**: Quando um lote for processado, o sistema deve registrar o status, tempo de execução e volume de dados em uma tabela de auditoria.
- **Ator**: ETL
- **Prioridade**: Should

### RF-10: Purga de Arquivos Temporários
- **ID**: RF-10
- **Descrição**: Quando a reconciliação for bem-sucedida, o sistema deve remover os arquivos temporários de processamento local para liberar espaço.
- **Ator**: ETL
- **Prioridade**: Could

## Tabela Resumo (MoSCoW)

| ID | Requisito | Ator | Prioridade |
|:---|:---|:---|:---|
| RF-01 | Ingestão programada do S3 | Agendador | Must |
| RF-02 | Normalização de dados | ETL | Must |
| RF-03 | Validação e Quarentena | ETL | Must |
| RF-04 | Carga no Postgres (Dimensional) | Postgres | Must |
| RF-05 | Garantia de Idempotência | ETL | Must |
| RF-06 | Reconciliação Automatizada | ETL | Must |
| RF-07 | Visualização de KPIs | Grafana | Must |
| RF-08 | Alerta de Falha Crítica | ETL | Should |
| RF-09 | Auditoria de Processamento | ETL | Should |
| RF-10 | Purga de Temporários | ETL | Could |
