# Aceitação — todos pendentes de execução no Lovable
| ID | Ação | Resultado esperado |
|---|---|---|
| T01 | Abrir landing em desktop e celular | Conteúdo legível, CTA funcional |
| T02 | Enviar formulário inválido | Erro acessível, nada gravado |
| T03 | Enviar dados válidos | Um lead persistido |
| T04 | Repetir mesma requisição | Sem duplicidade por idempotência |
| T05 | Acessar admin sem sessão | Acesso negado |
| T06 | Usuário comum consultar API | Sem acesso aos dados |
| T07 | Anônimo tentar ler/alterar leads | Negado pela API/RLS |
| T08 | Admin converter lead duas vezes | Um cliente e uma matrícula para mesma conversão |
| T09 | Registrar pagamento manual | Receita somente após confirmação |
| T10 | Simular falha de rede | Sem falso sucesso |
| T11 | Navegar por teclado | Foco visível e controles identificados |
| T12 | WhatsApp sem configuração | Alternativa de contato, sem número fictício |
| T13 | Revisar bundle e histórico Git | Sem segredos |
| T14 | Testar exclusão autorizada | Dados tratados conforme política |
