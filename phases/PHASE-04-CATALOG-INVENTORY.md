# Fase 4 — Lojas, catálogo e inventário

## Objetivo
Implementar gestão operacional do catálogo e stock.

## Âmbito
- Perfil e configurações da loja.
- Categorias, produtos, variantes, SKU/código e unidades.
- Preço e estado de disponibilidade.
- Inventory Ledger e saldo de stock.
- Entradas, saídas, ajustes e correções auditáveis.
- Confirmação humana para movimentos sensíveis.
- Transações e controlo de concorrência.
- UI para catálogo e stock.

## Critérios
- Movimento guarda anterior, alteração e resultado.
- Correções não apagam histórico.
- Operação concorrente não cria saldo inválido.
- Utilizador sem permissão não altera stock.
- Testes de unidade, variantes e quantidades aprovados.
