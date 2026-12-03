# Registo de riscos — Edvânia

| ID | Risco | Impacto | Mitigação / gate |
|---|---|---|---|
| R-01 | Fuga de dados entre lojas | Crítico | RLS, autorização server-side, testes negativos |
| R-02 | Segredos expostos no frontend/Git | Crítico | Secret manager, scanning, revisão |
| R-03 | IA inventa stock/preço/estado | Alto | Dados grounded, validação e templates fallback |
| R-04 | Prompt injection por mensagens/documentos | Alto | Tratar conteúdo como não confiável; ferramentas limitadas |
| R-05 | Webhook repetido duplica stock/encomenda | Alto | Idempotency keys e transações |
| R-06 | Documento falso aceite como pagamento | Crítico | Não inferir pagamento de imagem/OCR; fonte financeira autorizada |
| R-07 | Stock negativo/overselling | Alto | Ledger, transações, concorrência e política de reservas |
| R-08 | Tokens WhatsApp comprometidos | Crítico | Armazenamento seguro, rotação e revogação |
| R-09 | Requisitos Meta impedem onboarding | Alto | Prova de conceito e validação de aprovação antes de prometer |
| R-10 | Custos de IA/WhatsApp/storage inesperados | Alto | quotas, alertas, limites e autorização |
| R-11 | Falta de backup/restauro | Crítico | Exportações e ensaio de recuperação |
| R-12 | Serviço gratuito pausa ou muda limites | Médio/alto | Não depender de free tier para SLA comercial |
| R-13 | Dados pessoais tratados sem base/aviso adequado | Alto | minimização, política, revisão jurídica |
| R-14 | Upload malicioso ou ficheiro excessivo | Alto | validação MIME/assinatura, limites, scanning |
| R-15 | Worker falha e perde jobs | Alto | outbox transacional, retries, DLQ/estado de falha |
| R-16 | Dependência excessiva do AI Studio | Médio | Git, scripts padrão, build fora do AI Studio |
| R-17 | Migração danifica dados | Crítico | migrations versionadas, backup, staging e rollback |
| R-18 | Falta de suporte operacional | Alto | logs, alertas, incident runbook e handoff humano |
