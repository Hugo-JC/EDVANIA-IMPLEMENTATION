# Edvânia — Pacote de implementação

**Versão:** 1.0  
**Data:** 2 de dezembro de 2026  
**Estado:** Plano aprovado para iniciar a Fase 0; ainda não é autorização para produção.

## Objetivo

Este pacote orienta a construção faseada da Edvânia: uma plataforma SaaS multi-loja para gestão comercial e atendimento por WhatsApp, com dashboard, inventário, encomendas, documentos, histórico comercial e assistência por IA.

O pacote foi concebido para ser utilizado no Google AI Studio Build Mode, mantendo o projeto portátil, versionado no GitHub e executável fora do AI Studio.

## Começar

1. Extrair o ZIP para uma pasta nova.
2. Abrir essa pasta no Google AI Studio Build Mode.
3. Anexar/fornecer `MASTER-PLAN.md`, `EXECUTION-PROTOCOL.md`, `PROJECT-STATE.md` e `phases/PHASE-00-INTRODUCTION.md`.
4. Copiar o conteúdo de `PROMPT.md` e enviá-lo ao AI Studio.
5. Ler a resposta de análise. Não autorizar alterações até compreender o âmbito proposto.
6. Guardar este pacote no GitHub juntamente com o código.

## Ficheiros principais

- `MASTER-PLAN.md` — visão, arquitetura, decisões e sequência.
- `PROMPT.md` — ficheiros a anexar e prompt inicial pronto a copiar.
- `PROJECT-STATE.md` — estado persistente do trabalho; atualizar no fim de cada fase.
- `EXECUTION-PROTOCOL.md` — regras de autorização, execução, testes e paragem.
- `DECISION-LOG.md` — decisões técnicas e questões em aberto.
- `RISK-REGISTER.md` — riscos e medidas de mitigação.
- `ACCEPTANCE-CRITERIA.md` — critérios de aceitação transversais.
- `CHANGELOG.md` — histórico das alterações ao plano.
- `phases/` — instruções por fase.
- `architecture/` — contratos e princípios arquiteturais.
- `templates/` — modelos para relatórios e pedidos de autorização.

## Regra essencial

O AI Studio não deve implementar todas as fases de uma vez. Deve analisar uma fase, propor alterações, aguardar autorização explícita, implementar apenas o âmbito aprovado, executar verificações, apresentar evidências e parar. Uma aprovação para uma fase não autoriza fases futuras.

## Limites

- Não ligar números WhatsApp reais durante as primeiras fases.
- Não usar dados pessoais ou documentos financeiros reais nos testes iniciais.
- Não ativar planos pagos, serviços pagos, faturação, domínios, recursos ou integrações que possam gerar custos sem autorização explícita do administrador.
- Não colocar segredos em código, prompts, ficheiros versionados ou frontend.
- Não declarar que uma integração está operacional sem teste real e evidência.
- As funcionalidades dependentes de aprovação da Meta, fornecedores financeiros, obrigações legais ou disponibilidade regional ficam condicionadas à validação externa.
