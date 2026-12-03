# Contratos entre domínios — princípios iniciais

Os contratos detalhados serão produzidos na Fase 0/1. Este documento define limites para impedir acoplamento acidental.

## Ownership
- Identity & Access: identidade, memberships, papéis e permissões.
- Stores: dados e configuração de cada loja.
- Catalog: produtos, variantes, categorias, preços publicados.
- Inventory: movimentos e saldos de stock.
- Orders: encomendas, linhas, estados e aprovações.
- Customers: perfis mínimos de clientes por loja.
- Conversations: mensagens, contexto e estado de conversa.
- AI Gateway: chamadas a providers, quotas e telemetria.
- Documents: ficheiros, extração e revisão.
- WhatsApp: contas, números, webhooks e mensagens do provider.
- Audit: eventos de segurança e operações críticas.

## Regras
1. Um domínio não altera diretamente tabelas privadas de outro domínio.
2. Operações cruzadas usam serviços de aplicação ou contratos explícitos.
3. Contratos usam schemas versionáveis e validação runtime.
4. Eventos assíncronos incluem ID único, versão, tenant/store e timestamp.
5. Handlers são idempotentes.
6. Nunca confiar no tenant/store indicado por payload sem revalidar autorização.
7. Falhas e retries são observáveis.
8. Evitar eventos que transportem dados pessoais desnecessários.

## Exemplo conceptual
`InventoryAdjustmentRequested` não altera stock por si. O serviço Inventory valida utilizador, membership, produto, unidade, quantidade, política e confirmação. Só então cria o movimento e emite `InventoryMovementRecorded`.
