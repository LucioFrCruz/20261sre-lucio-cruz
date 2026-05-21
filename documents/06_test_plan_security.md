# Plano de Testes de Segurança — ETL Olist

Este documento descreve a estratégia de segurança para mitigar riscos técnicos e garantir a integridade e confidencialidade dos dados de pedidos do Olist, seguindo os frameworks STRIDE e OWASP.

## 1. Modelagem de Ameaças (STRIDE)

| Componente | S (Spoofing) | T (Tampering) | R (Repudiation) | I (Info Disc.) | D (DoS) | E (Elevation) |
|:---|:---|:---|:---|:---|:---|:---|
| **EC2 (ETL)** | Injeção de código | Alteração de scripts | Falta de logs | Exposição de .env | Exaustão de CPU | Root exploit |
| **S3 (Storage)** | Acesso anônimo | Alteração de CSV | Logs de acesso | Leitura pública | Exaustão de cota | Bucket Takeover |
| **RDS (DB)** | SQL Injection | SQL Update malicioso | Falta de audit | Vazamento PII | Lock de tabelas | Superuser access |
| **SSM (Secrets)** | - | Modificação de param | Falta de log | Leitura de credencial | Throttling API | Alteração permissão |

## 2. Riscos OWASP Top 10 Aplicáveis

- **A01:2021-Broken Access Control**: Acesso indevido ao S3 ou RDS via IAM Role excessivamente permissiva.
- **A03:2021-Injection**: Injeção de SQL no Loader ou Injeção de Código nos scripts de transformação.
- **A05:2021-Security Misconfiguration**: Deixar o bucket S3 público ou RDS com porta 5432 aberta para 0.0.0.0.
- **A07:2021-Identification and Authentication Failures**: Uso de credenciais fracas ou hardcoded no código.
- **A09:2021-Security Logging and Monitoring Failures**: Falha em logar tentativas de acesso ao banco ou falhas no pipeline.

## 3. Casos de Teste de Segurança (TC-SEC)

### TC-SEC-01: Análise Estática (SAST)
- **Objetivo**: Identificar vulnerabilidades no código Python.
- **Ferramenta**: Bandit.
- **Critério**: Zero vulnerabilidades de severidade Alta ou Média.
- **Frequência**: A cada commit.

### TC-SEC-02: Análise de Dependências (SCA)
- **Objetivo**: Detectar bibliotecas (Pandas, SQLAlchemy) com CVEs conhecidas.
- **Ferramenta**: Trivy (ou safety para Python).
- **Critério**: Zero vulnerabilidades críticas em bibliotecas.
- **Frequência**: Semanal.

### TC-SEC-03: Secret Scanning
- **Objetivo**: Garantir que nenhum segredo (Keys, PWDs) subiu para o repo.
- **Ferramenta**: Gitleaks.
- **Critério**: Zero segredos detectados em todo o histórico do Git.
- **Frequência**: Pré-commit e CI/CD.

### TC-SEC-04: Análise Dinâmica (DAST)
- **Objetivo**: Testar vulnerabilidades em runtime (ex: SQLi no banco).
- **Ferramenta**: OWASP ZAP (focado nas queries do ETL).
- **Critério**: Sem evidência de SQL Injection ou manipulação de parâmetros.
- **Frequência**: Pré-release.

### TC-SEC-05: Cloud Security Posture (CSPM)
- **Objetivo**: Verificar se a infraestrutura na AWS segue as melhores práticas (S3 privado, MFA, IAM).
- **Ferramenta**: Prowler.
- **Critério**: Compliance com CIS AWS Foundations Benchmark (nível 1).
- **Frequência**: Mensal.

---

## Mapeamento RNF vs Casos de Teste

| RNF | Caso de Teste | Ferramenta |
|:---|:---|:---|
| RNF-04 (Segredos) | TC-SEC-01, TC-SEC-03 | Bandit, Gitleaks |
| RNF-08 (IAM/Academy) | TC-SEC-05 | Prowler |
| RNF-05 (Logs) | TC-SEC-04 | OWASP ZAP |

## Riscos e Ambiguidades

### Riscos
1. **Falsos Positivos**: O Bandit pode sinalizar o uso de `exec` ou `input` como alto risco mesmo em scripts controlados.
2. **Restrições do Learner Lab**: O Prowler pode falhar ao tentar ler metadados de serviços que o Learner Lab bloqueia por padrão.
3. **Overhead de Segurança**: A execução frequente do DAST/ZAP pode degradar a performance do banco analítico durante os testes.

### Ambiguidades
1. **Escopo do DAST**: Como aplicar ZAP em um pipeline de script (sem interface web)? Focaremos na injeção via payloads de dados no S3.
2. **Nível de Patching**: Qual a política para CVEs sem correção disponível nas bibliotecas Python atuais?
