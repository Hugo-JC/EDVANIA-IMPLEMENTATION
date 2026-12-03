# Fase 5 — Clientes, encomendas e vendas

## Objetivo
Criar o fluxo comercial sem integração WhatsApp real.

## Âmbito
- Clientes por loja, minimizando dados recolhidos.
- Encomendas e linhas de encomenda.
- Estados e transições permitidas.
- Preço registado na encomenda como snapshot.
- Aprovação/rejeição pelo comerciante.
- Política de reserva de stock proposta e testada.
- Vendas/conclusão e movimentos associados.
- Histórico comercial básico.

## Critérios
- Encomenda não é confirmada apenas pela mensagem do cliente.
- Transições inválidas são recusadas.
- Aprovação é auditada.
- Stock e encomenda são atualizados de forma transacional.
- Não há overselling nos testes de concorrência.
