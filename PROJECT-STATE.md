# PROJECT-STATE — Edvânia

**Última atualização:** 2026-12-02  
**Estado global:** Planeamento preparado; implementação ainda não iniciada.  
**Fase atual:** Fase 0 — Introdução e diagnóstico.  
**Próxima ação permitida:** Análise da Fase 0 pelo Google AI Studio. Não há autorização para alterar o projeto.

## Estado das fases

| Fase | Estado | Observações |
|---|---|---|
| 0 — Introdução e diagnóstico | Pronta para análise | Aguardar diagnóstico e autorização |
| 1 — Fundação técnica | Não iniciada | Depende da conclusão da Fase 0 |
| 2 — Identidade e multi-tenancy | Não iniciada | Requer matriz de permissões |
| 3 — Dados, migrações e RLS | Não iniciada | Requer modelo de dados revisto |
| 4 — Lojas, catálogo e inventário | Não iniciada | Requer contratos de domínio |
| 5 — Clientes e encomendas | Não iniciada | Requer política de reservas |
| 6 — Conversação e IA | Não iniciada | Requer política de contexto e custos |
| 7 — Documentos e OCR | Não iniciada | Requer fornecedor/estratégia validada |
| 8 — WhatsApp | Não iniciada | Requer validação Meta e ambiente de teste |
| 9 — Dashboard integrado | Não iniciada | Pode desenvolver UI com dados mockados antes das integrações |
| 10 — Testes e piloto | Não iniciada | Requer gates anteriores |

## Decisões confirmadas
- Google AI Studio é o ambiente principal de autoria, não runtime obrigatório.
- Supabase é a escolha inicial para PostgreSQL/Auth/Storage, sujeita à validação de limites, região, custos e recuperação.
- Frontend React + TypeScript.
- Tailwind CSS 4, shadcn/ui e ChatCN UI gratuito; ChatCN é obrigatório para interfaces de chat.
- Backend Node.js + TypeScript.
- Monólito modular, com API e worker separados por processo.
- Meta WhatsApp Cloud API oficial como direção de produção.
- Gemini como primeiro provider de IA, através de AI Provider Gateway.
- IA não executa diretamente operações nem SQL.
- Inventário com ledger de movimentos e confirmação para operações sensíveis.
- Encomendas inicialmente pendentes até aprovação do comerciante.
- Documentos e comprovativos exigem revisão; imagem não prova pagamento.
- Nenhum serviço pago ou ação que gere custos sem aprovação explícita.
- Implementação por fases, com aprovação individual.

## Questões pendentes de validação
1. Requisitos de Meta Tech Provider, Embedded Signup, revisão e coexistência.
2. Tarifário e regras atuais de mensagens WhatsApp.
3. Plano Supabase, limites, região, pausa, backups e exigência de cartão.
4. Hosting e worker: opções sem cartão, região, custos e limites.
5. Fornecedor de OCR/documentos e condições de tratamento de dados.
6. Integração financeira que possa confirmar pagamentos, se existir e for adequada.
7. Política de retenção de conversas, documentos e dados pessoais.
8. Revisão jurídica angolana e eventuais obrigações perante a APD.
9. Política final de reserva de stock para encomendas aprovadas.
10. Matriz detalhada de permissões por papel.

## Regras de atualização
No fim de cada fase:
- atualizar estados e evidências;
- listar decisões novas e respetiva justificação;
- registar pendências e riscos;
- indicar exatamente a próxima fase possível;
- manter a próxima fase como não autorizada até aprovação explícita.

Nunca marcar uma fase como concluída apenas porque o código foi gerado. Exigir testes e critérios de aceitação.
