# skills/build_rtm.md

## Quando usar
Quando o usuário pedir a Matriz de Rastreabilidade de Requisitos (RTM) e já existirem os arquivos de requisitos (01 e 02) e a arquitetura (03).

## Entrada
- documents/01_functional_requirements.md (obrigatório)
- documents/02_non_functional_requirements.md (obrigatório)
- documents/03_architecture.md (obrigatório)

## Passos
1. **Mapear Requisitos**: Extrair todos os IDs de RF e RNF dos documentos de requisitos.
2. **Cruzar com Arquitetura**: Identificar qual componente da arquitetura (do documento 03) atende a cada requisito.
3. **Identificar Casos de Teste**: Verificar se já existem casos de teste definidos para o requisito. Caso não existam, deixar a célula em branco ou marcar como "TBD".
4. **Validar Cobertura**: 
    - Se um requisito não tem componente associado: Status = "Aberto".
    - Se um requisito não tem caso de teste associado: Status = "Aberto".
    - Se ambos existem: Status = "Rastreado".
5. **Gerar Matriz**: Construir a tabela Markdown final.

## Saida
Arquivo documents/04_rtm.md contendo:
- Tabela Markdown com as colunas: 
    - **Req**: ID do Requisito (RF-NN ou RNF-NN).
    - **Tipo**: Funcional ou Não Funcional.
    - **Origem**: spec/00_problem.md.
    - **Componente**: Nome do componente da arquitetura que atende o requisito.
    - **Caso de teste**: ID do caso de teste (se houver) ou "TBD".
    - **Status**: "Rastreado" ou "Aberto".

## Criterios de aceitacao
- Todos os RFs e RNFs listados nos documentos 01 e 02 devem estar na tabela.
- Requisitos sem vínculo arquitetônico ou sem teste DEVEM estar com status "Aberto".
- A estrutura da tabela deve ser válida e legível.
