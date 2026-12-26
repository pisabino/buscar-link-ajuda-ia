# Buscar Link de Ajuda

Prompt de IA que localiza automaticamente a documentação de ajuda relevante durante um atendimento de suporte, a partir do contexto da conversa com o cliente.

## Origem

Demanda interna sugerida por um colega de trabalho, sem necessidade de citar dados que o identifiquem.

## Problema

No atendimento via Movidesk, cada vez que o cliente mudava de assunto o analista precisava:
1. Entender o contexto da conversa;
2. Ir manualmente até a Central de Ajuda;
3. Buscar o artigo certo para cada assunto, um de cada vez.

Isso tomava tempo e quebrava o ritmo do atendimento, principalmente em tickets com múltiplos temas.

## Como funciona

O prompt roda em uma ferramenta de IA generativa (Gemini, via extensão no navegador), acionado por um comando simples durante o atendimento:

1. Lê o contexto completo da tela do ticket (mensagens, áudios, prints);
2. Identifica os principais assuntos técnicos tratados na conversa;
3. Busca na Central de Ajuda da empresa a documentação correspondente a cada assunto;
4. Devolve os links já formatados, prontos para colar na conversa com o cliente.

Regras rígidas de anti-alucinação garantem que nenhuma URL seja inventada: só retorna links reais encontrados na busca, dentro do domínio oficial da Central de Ajuda. Também filtra metadados internos do Movidesk (número de ticket, fila, campos de formulário) para que nunca apareçam na resposta final ao cliente.

## Exemplo de uso

Ver [exemplo completo](examples/exemplo-01.md).

Resumo: um atendimento passou por três assuntos diferentes (notas fiscais, um módulo fiscal específico e CRM de clientes). Ao rodar o comando, o prompt listou cada assunto identificado com o link de ajuda correspondente — ao invés de três buscas manuais separadas, uma só execução entregou tudo pronto para enviar ao cliente.

## Ganho prático

Antes: entender o contexto e buscar manualmente, assunto por assunto, na Central de Ajuda.

Depois: um único comando no Gemini (Chrome) já identifica os assuntos e retorna as documentações relevantes, separadas por tema. Ganho de velocidade perceptível no atendimento, com boa recepção pela praticidade.

## Sanitização

Nomes de empresa, domínio e dados de atendimento neste repositório são fictícios (NovaTech ERP). A lógica do prompt (estrutura, regras, formato de saída) é real.
