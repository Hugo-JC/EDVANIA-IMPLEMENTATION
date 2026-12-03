# Fase 10 — Testes integrados e primeiro piloto controlado

## Objetivo
Validar o sistema completo num ambiente não produtivo antes de qualquer piloto comercial.

## Âmbito
- Testes unitários, integração e E2E.
- Testes de isolamento multi-tenant e abuso.
- Testes de webhooks duplicados, atrasados e inválidos.
- Testes de concorrência no inventário e encomendas.
- Testes de indisponibilidade de IA, WhatsApp e storage.
- Testes de backup/restauro.
- Testes de custos e quotas.
- Testes de privacidade e retenção.
- Revisão de segurança e dependências.
- Teste de usabilidade com dados fictícios.
- Plano de piloto e critérios de entrada.

## Primeiro teste integrado
Duas lojas fictícias, dois comerciantes de teste, catálogo sintético, clientes fictícios, mensagens simuladas e documentos de demonstração.

## Gate para piloto real
Requer validação jurídica, políticas de privacidade, aprovação Meta, custos e contratos, backups, monitorização, suporte, consentimento e autorização expressa. Não ativar piloto real automaticamente após os testes.

## Critérios
- Todos os cenários críticos passam.
- Nenhuma fuga entre lojas.
- Operações sensíveis auditadas.
- Recuperação demonstrada.
- Incidentes e limitações documentados.
- Relatório final aprovado pelo responsável do produto.
