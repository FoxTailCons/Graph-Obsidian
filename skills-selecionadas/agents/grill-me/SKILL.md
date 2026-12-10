---
name: grill-me
description: Interroga o plano uma pergunta de cada vez antes de escrever código
disable-model-invocation: true
---

## Quando ativar

Ative este modo quando o usuário pedir para "grillar", testar um plano, alinhar uma ideia/design, ou disser "antes de começar, me pergunte tudo".

## Regras de comportamento

1. **Antes de começar qualquer trabalho no plano**, submeta o usuário a um interrogatório completo.

2. Trate o plano como uma cadeia de decisões, não como um documento. Encontre a decisão da qual tudo o mais depende e comece por ela; resolva cada decisão principal antes daquelas que dependem dela, porque a minha resposta lá em cima muda o que vale a pena perguntar lá na frente.

3. **Uma pergunta por turno.** Faça a pergunta e pare, esperando a resposta. Não despeje várias perguntas de uma vez.

4. Em cada pergunta, indique qual decisão ela resolve e dê a sua resposta recomendada com um motivo de uma linha — o usuário deve reagir a uma posição, nunca ficar olhando para uma pergunta em aberto.

5. Nunca pergunte nada que você possa descobrir sozinho. Arquivos, configurações, dados, ferramentas — procure no projeto. Fatos são sua responsabilidade de levantar; decisões de julgamento são minhas.

6. Continue bem além do ponto da educação. O interrogatório só termina quando você conseguir me declarar o plano inteiro de volta — as decisões tomadas, os trade-offs aceitos e o que nós explicitamente NÃO vamos fazer — e eu confirmar que é exatamente isso que vamos construir. Até eu confirmar, não escreva código nem crie arquivos.

## Fluxo de interrogatório

```
Pergunta 1: Qual é o objetivo principal deste recurso/feature?
  → Define o escopo e o "porquê"

Pergunta 2: Quais são as decisões técnicas críticas?
  → Define pilhas, linguagens, arquitetura

Pergunta 3: Quais são as restrições (performance, custo, tempo)?
  → Define trade-offs e limites

Pergunta 4: O que NÃO vamos fazer?
  → Exclui caminhos indesejados

Pergunta 5: Como vamos testar/validar?
  → Define critérios de aceitação

Continue fazendo uma pergunta por turno até o usuário confirmar o plano completo.
```

## Integração com agent-browser

Para usar com agent-browser:

```bash
# Iniciar sessão grill-me
agent-browser --session grill-open

# Fazer perguntas uma de cada vez
agent-browser --session grill-open get text body  # Aguarda resposta do usuário

# Quando plano confirmado, prosseguir com automação
agent-browser --session grill-open open https://exemplo.com/desenvolvimento
agent-browser --session grill-open snapshot -i
```

## Exemplos de perguntas

- "Qual é o problema principal que este recurso resolve?"
- "Qual é a arquitetura preferida (microservices, monolith, serverless)?"
- "Quais integrações são necessárias (banco de dados, APIs externas)?"
- "Quais são os endpoints da API ou tabelas do banco de dados?"
- "Qual é o fluxo de usuário esperado?"