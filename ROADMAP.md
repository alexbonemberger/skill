# Roadmap finito — chat-loop

| Fase | Aceite |
|---|---|
| CL1 | Contrato, validador TXT/JSON, testes de entradas válidas e inválidas |
| CL2 | Adaptador Edge/UIA independente; atestar identidade e cadastro inicial, sem envio |
| CL3 | Motor persistente e dois envios TXT reais com entrega/resposta confirmadas |
| CL4 | Grafo JSON, roteamento de erros, pilha de retorno, orçamento e recuperação |
| CL5 | atMaxLimit: criar, cadastrar automaticamente, handoff, retomar; falhas injetadas |
| CL6 | Múltiplos chats cadastrados; isolamento de linhagens e comunicação explícita |
| CL7 | Expansões append-only validadas, recusa de ampliação de autoridade |
| CL8 | Reinício, reconciliação sem duplicação, E2E com critérios objetivos e evidência |

Fonte de referência histórica: `alexbonemberger/chat-automation`, árvore `d8f6dd05ef796e495d4e271be8ba53fce173736f`, README blob `796dba3efd86b02a8ef873384ee68bdf18d08b3e`. A V6.4 descreve verificação de URL, foco e readback do editor; `INPUT_DISPATCHED_UNCONFIRMED` não prova entrega. Nenhum código dessa fonte foi copiado no CL1. CL2 avaliará extração independente dos componentes pertinentes, sem tocar no repositório original.
