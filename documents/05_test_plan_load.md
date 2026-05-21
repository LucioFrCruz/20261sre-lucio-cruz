# Plano de Testes de Carga — ETL Olist

Este documento descreve a estratégia de testes de performance para validar a escalabilidade, estabilidade e resiliência do pipeline de ETL, garantindo o atendimento aos RNFs de desempenho e capacidade.

## Cenários de Teste

### 1. Teste de Carga (Load Test)
- **Hipótese**: O pipeline processa o volume nominal diário de 100k registros dentro da janela de 1 hora sem degradação.
- **Ferramenta**: k6 (para simular requisições de ingestão/processamento).
- **Volume**: 100.000 registros (1x volume nominal).
- **Duração**: 60 minutos.
- **Métrica de Sucesso**: Tempo total de execução < 60 min; Erros de processamento = 0.
- **RNF Coberto**: RNF-03 (Latência).

### 2. Teste de Estresse (Stress Test)
- **Hipótese**: O sistema identifica o ponto de ruptura ao dobrar o volume de registros, mantendo a integridade dos dados.
- **Ferramenta**: k6.
- **Volume**: 200.000 registros (2x volume nominal).
- **Duração**: 60 minutos.
- **Métrica de Sucesso**: Conclusão em < 120 min; Estabilidade do RDS Postgres (CPU < 90%).
- **RNF Coberto**: RNF-09 (Escalabilidade de Lote).

### 3. Teste de Pico (Spike Test)
- **Hipótese**: O sistema reage corretamente a uma carga súbita de 50k registros em um intervalo curto (Black Friday simultânea).
- **Ferramenta**: k6.
- **Volume**: 50.000 registros injetados em 5 minutos.
- **Duração**: 15 minutos.
- **Métrica de Sucesso**: Sem quedas na instância EC2; Logs de erro registrados para quaisquer falhas de timeout.
- **RNF Coberto**: RNF-02 (Disponibilidade).

### 4. Teste de Resistência (Soak Test)
- **Hipótese**: O sistema mantém a estabilidade de memória e conexões de banco ao rodar o volume nominal por um período prolongado (simulando múltiplos dias de atraso acumulados).
- **Ferramenta**: k6.
- **Volume**: 300.000 registros (3 lotes diários consecutivos).
- **Duração**: 4 horas.
- **Métrica de Sucesso**: Sem vazamento de memória (Memory Leak) no script Python; Conexões RDS estáveis.
- **RNF Coberto**: RNF-02 (Disponibilidade), RNF-05 (Observabilidade).

---

## Relação com RNFs

| Cenário | RNF | Alvo |
|:---|:---|:---|
| Load | RNF-03 | < 60 min para 100k |
| Stress | RNF-09 | < 120 min para 200k |
| Spike | RNF-02 | Manter disponibilidade sob pico |
| Soak | RNF-02 | Estabilidade de longa duração |

## Riscos e Ambiguidades

### Riscos
1. **Limitação de IOPS no RDS**: O volume de 100k pode atingir o limite de escrita do disco EBS do RDS no Learner Lab, causando gargalos não relacionados ao código.
2. **Exaustão de Créditos de CPU (T3)**: A instância EC2 t3.medium pode exaurir créditos durante o Soak Test, resultando em throttling de performance.
3. **Custo do Learner Lab**: Testes de longa duração (Soak) podem consumir o budget limitado de créditos da AWS Academy.

### Ambiguidades
1. **Simulação de Rede**: O k6 rodará dentro da mesma VPC ou externamente? Isso impacta a latência medida.
2. **Padrão de Dados**: Os 100k registros são uniformes ou há variações drásticas no tamanho das strings/campos que impactam o processamento?
