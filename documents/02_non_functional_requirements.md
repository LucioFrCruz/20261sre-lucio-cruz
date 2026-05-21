# Requisitos Não Funcionais — ETL de Pedidos Olist

Este documento especifica as propriedades emergentes e restrições de qualidade do sistema de ETL, baseando-se nos padrões da ISO 25010 e nos objetivos de confiabilidade definidos no problema.

## 1. Confiabilidade (Reliability)

### RNF-01: Idempotência de Processamento
- **ID**: RNF-01
- **Descrição**: O sistema deve garantir que múltiplas execuções do mesmo lote não gerem duplicatas.
- **SLI**: Percentual de registros duplicados no Postgres por lote.
- **SLO**: 0% de duplicatas em 100% das re-execuções.
- **Fonte**: Auditoria de registros (Postgres).
- **Prioridade**: Must

### RNF-02: Disponibilidade do Pipeline
- **ID**: RNF-02
- **Descrição**: O pipeline deve completar sua execução diária dentro da janela operacional.
- **SLI**: Uptime do agendador e conectividade com S3/Postgres.
- **SLO**: 99.9% de disponibilidade mensal.
- **Fonte**: Logs do CloudWatch / Health Checks.
- **Prioridade**: Must

## 2. Eficiência de Desempenho (Performance Efficiency)

### RNF-03: Tempo de Processamento (Latência)
- **ID**: RNF-03
- **Descrição**: O processamento dos ~100k registros deve ser concluído rapidamente para garantir dados frescos no dashboard.
- **SLI**: Tempo total de execução (do disparo do agendador à carga final).
- **SLO**: < 60 minutos para um lote de 100k registros.
- **Fonte**: Logs de auditoria de processamento.
- **Prioridade**: Should

## 3. Segurança (Security)

### RNF-04: Proteção de Dados Sensíveis
- **ID**: RNF-04
- **Descrição**: Nenhuma credencial ou segredo (DB Password, API Keys) deve estar presente no código fonte.
- **SLI**: Quantidade de segredos expostos em texto claro no código ou logs.
- **SLO**: Zero (0) segredos expostos.
- **Fonte**: SSM Parameter Store / Varredura de Segurança (git-secrets).
- **Prioridade**: Must

## 4. Operabilidade (Maintainability & Operability)

### RNF-05: Observabilidade e Rastreabilidade
- **ID**: RNF-05
- **Descrição**: Todo erro de processamento deve ser rastreável até o registro de origem.
- **SLI**: Percentual de falhas de pipeline com log de erro descritivo e ID do registro.
- **SLO**: 100% das falhas registradas com contexto.
- **Fonte**: Logs estruturados (Python Logging).
- **Prioridade**: Must

## 5. Integridade e Auditabilidade (Functional Suitability)

### RNF-06: Acurácia da Reconciliação
- **ID**: RNF-06
- **Descrição**: A divergência entre o volume de entrada (S3) e saída (Postgres) deve ser nula.
- **SLI**: Diferença absoluta entre contagem de linhas (S3 count - Postgres count).
- **SLO**: Diferença = 0 para lotes validados.
- **Fonte**: Relatório de Reconciliação (RF-06).
- **Prioridade**: Must

## 6. Tolerância a Falhas (Reliability - Fault Tolerance)

### RNF-07: Resiliência a Registros Malformados
- **ID**: RNF-07
- **Descrição**: O pipeline não deve abortar por causa de falhas em registros individuais (poison pills).
- **SLI**: Percentual de registros processados (sucesso + quarentena) vs total de entrada.
- **SLO**: 100% de vazão (nenhum registro "desaparece").
- **Fonte**: Contadores de DLQ vs Tabelas Finais.
- **Prioridade**: Must

## 7. Portabilidade (Portability)

### RNF-08: Compatibilidade com Ambiente AWS Academy
- **ID**: RNF-08
- **Descrição**: O código deve ser compatível com as restrições de permissão do IAM Role do AWS Academy Learner Lab.
- **SLI**: Taxa de erros de permissão "Access Denied" em serviços permitidos.
- **SLO**: 0 erros de permissão após configuração inicial.
- **Fonte**: AWS CloudTrail / CloudWatch Logs.
- **Prioridade**: Must

## 8. Capacidade (Capacity)

### RNF-09: Escalabilidade de Lote
- **ID**: RNF-09
- **Descrição**: O sistema deve suportar picos de volume sem degradação catastrófica.
- **SLI**: Taxa de sucesso de processamento em lotes 2x maiores (200k).
- **SLO**: Conclusão bem-sucedida em até 120 minutos para 200k registros.
- **Fonte**: Testes de carga / Monitoramento de recursos.
- **Prioridade**: Could

---

## Tabela Resumo dos RNFs

| ID | Atributo ISO 25010 | SLI | SLO | Fonte | Prioridade |
|:---|:---|:---|:---|:---|:---|
| RNF-01 | Confiabilidade | % Duplicados | 0% em re-execuções | Postgres Audit | Must |
| RNF-02 | Disponibilidade | Uptime Agendador | 99.9% mensal | CloudWatch | Must |
| RNF-03 | Desempenho | Tempo de execução | < 60 min (100k) | Logs ETL | Should |
| RNF-04 | Segurança | Segredos expostos | Zero (0) | SSM / Scan | Must |
| RNF-05 | Operabilidade | % Erros logados | 100% com contexto | Python Logs | Must |
| RNF-06 | Integridade | Divergência Count | Diferença = 0 | Recon Script | Must |
| RNF-07 | Resiliência | Vazão (In vs Out) | 100% processado | DLQ + DB | Must |
| RNF-08 | Portabilidade | Erros de IAM | 0 após setup | CloudTrail | Must |
| RNF-09 | Capacidade | Escalabilidade | 200k em < 120 min | Load Tests | Could |

## Premissas e Fontes de Medição
- **Premissa 1**: O RDS Postgres terá recursos suficientes (CPU/RAM) para a carga de 100k.
- **Premissa 2**: O Learner Lab não sofrerá interrupções de serviço da AWS durante a janela das 03h.
- **Fonte Primária**: Todos os SLIs serão coletados via scripts de auditoria Python e logs do CloudWatch.
