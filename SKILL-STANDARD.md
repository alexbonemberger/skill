# Padrão de capacidades v1

Cada capacidade possui diretório próprio no repositório `skills` e documento `<nome-da-skill>_skill.md` (nome em kebab-case). O documento deve definir finalidade, entradas, saídas, pré-requisitos, autoridade, comportamento normal, erros e recuperação, persistência, testes e limites. Deve distinguir descrição, testes sintéticos e capacidade operacional comprovada. O agente interpreta instruções; o executor valida parâmetros e controla efeitos. O runtime deve ser autocontido: consulta a `skill` em tempo de execução não é exigida. Mudanças de contrato são versionadas, com regressão e evidências. Um arquivo de instruções não comprova execução.

Dados de execução ficam fora do checkout público. Nunca inserir credenciais, URLs de chats reais, prompts privados ou logs reais nos commits. Nenhuma capacidade recebe autoridade implícita sobre outros projetos. A integração com provedores é por adaptadores, sem contornar autenticação, limites do serviço ou controles de segurança.

## Handoffs

Toda skill usa o índice canônico [handoffs](handoffs/README.md) neste repositório. Handoffs técnicos públicos versionados por incremento; contexto privado permanece local. Não duplicar o handoff canônico em skills ou skill-inventory.
