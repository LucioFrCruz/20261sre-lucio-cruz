# Arquitetura do Sistema — ETL Olist SRE

Este documento descreve a arquitetura do pipeline de ETL utilizando o framework RM-ODP, garantindo o alinhamento com os requisitos funcionais e não funcionais, respeitando as restrições do AWS Academy Learner Lab.

## 1. Enterprise Viewpoint
Focado nos objetivos de negócio e stakeholders.
- **Objetivo**: Processar 100k pedidos/dia com integridade garantida para dashboards de suporte à decisão.
- **Processo**: Ingestão agendada -> Transformação resiliente -> Carga auditada -> Visualização de KPIs.
- **Mapeamento de Requisitos**:
    - **RFs**: RF-01, RF-02, RF-03, RF-04, RF-05, RF-06, RF-07, RF-08, RF-09, RF-10.
    - **RNFs**: RNF-01, RNF-02, RNF-03, RNF-04, RNF-05, RNF-06, RNF-07, RNF-08, RNF-09.

## 2. Information Viewpoint
Focado no fluxo e modelo de dados.
- **Modelo de Dados**:
    - **Bronze (Landing)**: CSVs brutos no S3.
    - **Silver (Processing)**: Dados normalizados e limpos (DataFrames Python).
    - **Gold (Analytics)**: Modelo Dimensional (Star Schema) no Postgres.
    - **Quarentena**: Tabela de erros com metadados de falha.
- **Audit Lineage**: Logs de reconciliação vinculando arquivos de origem aos lotes carregados.
- **Atende**: RF-02, RF-03, RF-04, RF-06, RF-09, RNF-01, RNF-06, RNF-07.

## 3. Computational Viewpoint
Focado na decomposição funcional e interfaces.
- **Componente: Ingestor**: Interface com S3 para download e check de existência. Atende: RF-01, RNF-02.
- **Componente: Transformer**: Lógica de limpeza, tipagem e validação de schema. Atende: RF-02, RF-03, RNF-05, RNF-07.
- **Componente: Loader**: Interface de escrita idempotente no Postgres (UPSERT). Atende: RF-04, RF-05, RF-06, RNF-01, RNF-03.
- **Componente: Auditor (Reconciliation)**: Script de validação final e alertas. Atende: RF-06, RF-08, RNF-06.

## 4. Engineering Viewpoint
Focado na infraestrutura física e distribuição.
- **Compute**: Instância EC2 t3.medium rodando scripts Python via Cron. Atende: RF-01, RNF-03, RNF-09.
- **Storage**: S3 para arquivos brutos. Atende: RF-01, RF-10, RNF-02, RNF-08.
- **Database**: RDS Postgres para o Data Warehouse analítico. Atende: RF-04, RNF-01, RNF-06.
- **Security**: IAM Roles e SSM Parameter Store. Atende: RNF-04, RNF-08.

## 5. Technology Viewpoint
Focado nas tecnologias específicas.
- **Linguagem**: Python 3.x (Pandas/SQLAlchemy). Atende: RF-02, RF-03, RNF-05.
- **Orquestração**: Crontab Linux. Atende: RF-01, RNF-02.
- **Banco de Dados**: PostgreSQL 14+. Atende: RF-04, RNF-01.
- **Visualização**: Grafana. Atende: RF-07, RNF-02.

---

## Architecture Decision Records (ADRs)

### ADR-01: Uso de Python em EC2 vs AWS Glue
- **Contexto**: O AWS Glue não está habilitado no Learner Lab e o Redshift é custoso/restrito.
- **Decisão**: Utilizar scripts Python (Pandas) rodando em uma instância EC2.
- **Consequência**: Maior controle sobre o código e custo zero extra, mas exige gestão manual de infraestrutura (EC2/Cron).

### ADR-02: RDS Postgres como Banco Analítico
- **Contexto**: Necessidade de um banco dimensional que suporte UPSERTs e seja integrável ao Grafana.
- **Decisão**: Usar o RDS Postgres em vez de ferramentas OLAP pesadas.
- **Consequência**: Atendimento à restrição do Learner Lab e suporte nativo a SQL.

### ADR-03: Gestão de Segredos via SSM Parameter Store
- **Contexto**: RNF-04 proíbe segredos em código.
- **Decisão**: Utilizar o SSM Parameter Store (String/SecureString) para credenciais de banco.
- **Consequência**: Segurança garantida e integração nativa com Boto3.

---

## Mapeamento de Componentes vs Requisitos (Traceability Matrix)

| Componente | RFs Atendidos | RNFs Atendidos |
|:---|:---|:---|
| EC2 (Compute) | RF-01, RF-02, RF-03, RF-05, RF-06, RF-08, RF-09 | RNF-03, RNF-05, RNF-07, RNF-09 |
| S3 (Storage) | RF-01, RF-10 | RNF-02, RNF-08 |
| RDS Postgres (DB) | RF-04 | RNF-01, RNF-06 |
| SSM Param Store | - | RNF-04 |
| Grafana Dashboard | RF-07 | RNF-02 |
| IAM Roles | - | RNF-08 |

**Notas de Revisão**:
- Todos os RFs (RF-01 a RF-10) estão mapeados.
- Todos os RNFs (RNF-01 a RNF-09) estão mapeados.
- O componente **EBS** foi removido por não possuir vínculo direto com requisitos específicos não atendidos pelos demais.
- O componente **IAM Roles** foi explicitado para atender ao RNF-08 (Portabilidade/Learner Lab).
