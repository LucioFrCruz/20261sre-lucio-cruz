# Problema — ETL de Pedidos Olist

## Contexto
O negócio Olist precisa processar aproximadamente 100 mil pedidos originados de diversos marketplaces diariamente. Esses dados devem ser carregados em um banco de dados analítico (Postgres) para alimentar dashboards (Grafana). A escala e a importância dos dados exigem um processo de ETL extremamente confiável, operando em ambiente AWS Learner Lab, onde a integridade da informação é a prioridade máxima.

## Pergunta Orientadora
**O que o sistema precisa garantir para que o negócio confie nos números do dashboard?**

## Stakeholders
- **Executivos e Gestores de Negócio:** Consumidores finais dos dashboards que dependem da acurácia dos dados.
- **Time de Engenharia de Dados:** Desenvolvedores dos pipelines Python.
- **Time de SRE / Operações:** Responsáveis pela observabilidade e resiliência (Postgres/Grafana).
- **Marketplaces Parceiros:** Provedores dos dados brutos.

## Fluxos Críticos
1. **Ingestão de Dados Brutos:** Captura segura dos ~100k pedidos diários para o S3.
2. **Transformação e Normalização:** Processamento Python garantindo regras de negócio.
3. **Carga no Postgres:** Transferência dos dados processados para a camada analítica.
4. **Validação e Reconciliação:** Confronto de métricas entre origem (S3) e destino (Postgres).
5. **Atualização do Grafana:** Visualização do estado mais recente dos dados validados.

## Modos de Falha Conhecidos
- **Duplicação de Dados:** Re-execuções injetando registros repetidos no Postgres.
- **Perda Parcial (Silent Dropping):** Registros corrompidos descartados sem alerta.
- **Falha Silenciosa:** Pipeline reporta sucesso com contagem de dados divergente.
- **Indisponibilidade de Downstream:** Postgres fora do ar interrompendo a carga sem retentativas.
- **Stale Data:** Dashboard exibindo dados D-1 sem sinalização de atraso no processamento.

## Propriedades Emergentes Alvo (Requisitos Não Funcionais)
- **RNF-01 (Idempotência):** 100% de precisão em re-execuções. O sistema não deve criar duplicatas se o mesmo lote for processado N vezes.
- **RNF-02 (Observabilidade):** 100% dos jobs devem emitir logs e métricas de progresso para monitoramento em tempo real.
- **RNF-03 (Resiliência):** Processar pelo menos 99% do lote em caso de falhas em registros individuais, movendo erros para uma Dead Letter Queue (DLQ).
- **RNF-04 (Reconciliação Automática):** Divergência zero (0) entre contagem/soma da origem e destino ao final da janela de processamento diária.
- **RNF-05 (Integridade):** Garantia de que nenhum dado seja alterado indevidamente durante a transformação (Data Lineage).

## Riscos Sistêmicos
1. **Divergência de Dados entre Origem e Destino:** Risco de decisões de negócio baseadas em números inflados ou incompletos.
2. **Exaustão de Recursos no Learner Lab:** Limites de cota AWS impedindo a conclusão do processamento de 100k registros.
3. **Persistência de Falhas Silenciosas:** Acúmulo de erros de transformação que não interrompem o processo, mas corrompem a série histórica.

## Ambiguidades e Questões em Aberto
1. **Definição de "Sucesso":** O dashboard deve travar ou exibir um aviso caso a reconciliação (RNF-04) falhe?
2. **Volume Exato:** Os 100k pedidos chegam em um único arquivo ou múltiplos chunks ao longo do dia?

## Premissas
- O ambiente de execução será restrito ao AWS Learner Lab (us-east-1).
- O armazenamento persistente analítico será uma instância RDS Postgres ou similar.
- Toda a configuração sensível será gerida via SSM Parameter Store (conforme AGENTS.md).
