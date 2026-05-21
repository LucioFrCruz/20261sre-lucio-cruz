# skills/elicit_rf.md

## Quando usar
Quando o usuário pedir Requisitos Funcionais (RFs) e já existir o arquivo spec/00_problem.md.

## Entrada
- spec/00_problem.md (obrigatório)

## Passos
1. Ler stakeholders e fluxos críticos do problema.
2. Identificar as ações específicas que o sistema deve executar para realizar cada fluxo crítico.
3. Definir o Ator (quem/o que inicia ou executa a ação) para cada requisito.
4. Atribuir uma Prioridade seguindo o método MoSCoW (Must, Should, Could, Won't).
5. Garantir que cada RF seja atômico, testável e sem ambiguidades.
6. Adicionar requisitos funcionais além da lista mínima para garantir robustez (ex: notificações, limpeza de dados temporários, logs estruturados).

## Saida
Arquivo documents/01_functional_requirements.md com:
- Introdução breve ligando ao problema.
- IDs RF-NN únicos e sequenciais.
- Seções detalhadas por requisito seguindo o padrão:
    - **ID**: RF-NN
    - **Descrição**: "Quando [evento], o [sistema/ator] deve [ação]."
    - **Ator**: [Nome do Ator]
    - **Prioridade**: [MoSCoW]
- Tabela resumo final com (ID, Requisito, Ator, Prioridade).

## Criterios de aceitacao
- Todos os fluxos críticos do spec/00_problem.md devem estar cobertos por pelo menos um RF.
- IDs são estáveis e seguem o padrão RF-NN.
- Cada requisito tem um único Ator claramente definido.
- Não há requisitos sobrepostos ou conflitantes.
