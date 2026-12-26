# Exemplo de uso

## Cenário

Durante um único atendimento no Movidesk, o cliente passou por três assuntos diferentes, nesta ordem:

1. Dúvida sobre **notas fiscais**;
2. Pergunta sobre um módulo fiscal (**TRE**);
3. Questão envolvendo o **CRM de clientes**.

## Execução

Ao final (ou durante) o atendimento, o analista rodou o prompt via comando no Gemini (Chrome), sem precisar abrir a Central de Ajuda manualmente para cada tema.

## Saída (formato real do prompt)

```
Segue a página de ajuda referente ao assunto desse atendimento:

**Notas Fiscais — Emissão e Retificação:** https://novatech-erp.com.br/ajuda/notas-fiscais

**TRE — Configuração e Transmissão:** https://novatech-erp.com.br/ajuda/tre

**CRM — Cadastro e Gestão de Clientes:** https://novatech-erp.com.br/ajuda/crm-clientes
```

## Resultado

Em vez de três buscas manuais separadas (uma por assunto, cada uma exigindo sair do ticket e procurar na Central de Ajuda), uma única execução devolveu os três links já formatados e prontos para colar na conversa — mantendo o atendimento fluido mesmo com múltiplos temas no mesmo ticket.
