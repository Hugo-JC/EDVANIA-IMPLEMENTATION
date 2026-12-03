# Fase 7 — Documentos e histórico comercial

## Objetivo
Receber, analisar e associar documentos sem confundir extração com autenticação.

## Âmbito
- Upload privado e validação de ficheiros.
- OCR/extraction adapter com provider mock inicialmente.
- Classificação e extração estruturada.
- Verificação aritmética e consistência.
- Deteção de duplicados.
- Matching com produtos, encomendas e fornecedores.
- UI de revisão e decisão humana.
- Histórico unificado e audit trail.
- Política de retenção e acesso.

## Critérios
- Documento não altera stock antes de aprovação.
- OCR não confirma pagamento.
- Campos incertos são apresentados como incertos.
- Duplicado sinalizado sem acusação automática.
- Acesso a ficheiros isolado por loja.
- Provider real só após avaliação de privacidade, precisão e custos.
