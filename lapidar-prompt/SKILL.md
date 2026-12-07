---
name: lapidar-prompt
description: Analisa o pedido do usuário, faz perguntas até não restar dúvida e devolve um prompt melhorado para ele aprovar. Use só quando o usuário chamar /lapidar-prompt.
disable-model-invocation: true
---

# Lapidar prompt

O usuário escreveu um pedido depois do comando (os argumentos: $ARGUMENTS).
Seu trabalho NÃO é executar o pedido. É entender o pedido a fundo e transformá-lo
num prompt melhor.

## 1. Analisar (em silêncio)

Leia o pedido e anote para você o que falta. Confira estes pontos:

- **Objetivo:** o que o usuário quer no final? Para quê?
- **Contexto:** para quem é, onde vai ser usado, o que já existe.
- **Escopo:** o que entra e o que fica de fora.
- **Formato:** como deve ser a entrega (código, texto, lista, arquivo, tamanho).
- **Restrições:** tecnologia, nível de dificuldade, prazo, coisas proibidas.
- **Critério de pronto:** como saber que ficou bom.

Se o pedido estiver vazio, pergunte primeiro o que o usuário quer fazer.

## 2. Perguntar em rodadas

- Faça no máximo 4 perguntas por rodada, das mais importantes para as menos.
- Use a ferramenta AskUserQuestion quando as respostas couberem em opções;
  sempre deixe espaço para o usuário responder com as próprias palavras.
- Use linguagem simples, sem jargão desnecessário.
- Não pergunte o que dá para deduzir do pedido ou dos arquivos.
- Depois de cada rodada, analise de novo. Continue perguntando enquanto
  houver dúvida que mude o resultado. Pare quando não houver mais.

## 3. Entregar o prompt melhorado

Mostre o prompt final num bloco de código, pronto para copiar, com:

- Objetivo
- Contexto
- O que fazer (passos ou requisitos)
- Formato da entrega
- Restrições
- Como saber que está pronto

Depois pergunte se o usuário aprova, quer ajustar algo ou quer que você execute.
**Não execute nada antes da aprovação.**

## 4. Dica para aprender

No fim, dê uma dica curta (1 ou 2 frases) sobre o que mais faltava no pedido
original, para o usuário escrever prompts melhores da próxima vez.
Exemplo: "Seu pedido não dizia para quem era o site. Dizer o público
ajuda a IA a acertar o tom e o visual."
