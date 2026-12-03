# Fase 6 — Conversação, memória e IA

## Objetivo
Implementar o motor conversacional e o AI Provider Gateway com dados de teste.

## Âmbito
- Normalização de mensagens.
- Conversation Engine e estado de contexto.
- Histórico, memória ativa e perfil comercial com retenção configurável.
- Identificadores estáveis de entidades.
- Gateway de providers e adapter Gemini inicial, se aprovado.
- Intent Engine: regras primeiro, IA quando útil.
- Respostas grounded com dados do backend.
- Tool/action schemas validados.
- Fallback determinístico e handoff humano.
- Quotas, medição de utilização e proteção contra abuso.

## Critérios
- IA não tem acesso SQL livre nem segredos.
- Respostas de stock/preço consultam dados atuais.
- Ambiguidade gera pergunta, não suposição.
- Prompt injection não contorna autorização.
- Provider indisponível ativa fallback.
- Dados enviados ao provider são minimizados.
- Custos e política de dados do provider foram revistos antes de usar dados pessoais.
