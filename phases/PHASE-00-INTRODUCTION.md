# Fase 0 — Introdução, diagnóstico e preparação

**Objetivo:** transformar a visão do Edvânia numa especificação técnica verificável e preparar a fundação sem iniciar ainda a implementação funcional.

## Âmbito

1. Ler o pacote de planeamento.
2. Inspecionar o workspace/repositório atual.
3. Confirmar se existe projeto ou se a pasta está limpa.
4. Identificar capacidades reais e limitações atuais do Google AI Studio Build Mode.
5. Verificar documentação oficial atual de React, Node.js, Supabase, Meta e serviços considerados.
6. Produzir inventário de requisitos funcionais e não funcionais.
7. Produzir matriz de papéis e permissões proposta.
8. Identificar entidades e relações preliminares.
9. Mapear integrações, custos potenciais, requisitos de aprovação e dependências.
10. Propor estrutura final de repositório e plano detalhado de fases.
11. Atualizar documentos de decisão e riscos com evidências.

## Fora do âmbito

- Não criar aplicação funcional.
- Não instalar dependências.
- Não criar projeto Supabase ou Cloud.
- Não ativar billing.
- Não configurar OAuth, Meta ou chaves API.
- Não enviar mensagens reais.
- Não fazer deploy.
- Não criar dados reais.
- Não alterar/apagar código existente.

## Entregáveis

- `docs/requirements/PRODUCT-SPEC.md`
- `docs/architecture/ARCHITECTURE-DECISIONS.md`
- `docs/security/THREAT-MODEL.md`
- `docs/security/ROLE-PERMISSION-MATRIX.md`
- `docs/integrations/INTEGRATION-VALIDATION.md`
- `docs/implementation/PHASE-ROADMAP.md`
- Atualização de `PROJECT-STATE.md`, `DECISION-LOG.md`, `RISK-REGISTER.md` e `CHANGELOG.md`.

Se o workspace estiver vazio, registar isso; não criar a aplicação nesta fase.

## Critérios de aceitação

- Todos os requisitos classificados como confirmado, recomendado, hipótese ou pendente.
- Decisões com justificação e alternativa considerada.
- Riscos críticos com mitigação e gate.
- Dependências externas e custos potenciais identificados.
- Nenhuma alteração de código ou serviço externo realizada.
- Pedido de autorização para a Fase 1 preparado, mas não executado.

## Pedido de autorização

No fim, apresentar lista exata dos documentos a criar/alterar, comandos, dependências, serviços externos, custos potenciais e testes. Parar e aguardar aprovação.
