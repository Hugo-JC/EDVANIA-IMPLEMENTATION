# MASTER PLAN — Edvânia

**Versão:** 1.0  
**Data:** 2026-12-02  
**Produto:** Edvânia  
**Destino inicial:** Google AI Studio Build Mode  
**Estado:** Pronto para iniciar planeamento técnico detalhado e Fase 0

## 1. Visão do produto

Edvânia é uma plataforma SaaS de assistência e gestão comercial para pequenas lojas, inicialmente mercearias, lojas de cosméticos e comércio de bairro em Angola.

A plataforma combina:
- Um dashboard web para gerir lojas, catálogo, stock, encomendas, clientes, documentos, histórico e configurações.
- Um canal WhatsApp de cada loja para atendimento dos seus clientes.
- Um número central da Edvânia para comerciantes consultarem e gerirem as lojas a que têm autorização.
- IA para interpretar mensagens, compreender contexto e formular respostas naturais baseadas em dados comerciais verificados.
- Um motor determinístico no backend que valida permissões e executa operações comerciais.

A IA não é a autoridade sobre o negócio. A base de dados e as regras de domínio são a fonte de verdade.

## 2. Público e contexto inicial

- Pequenos comerciantes em Angola.
- Idioma inicial: português.
- Moeda inicial: AOA (Kz).
- Fuso horário de referência: Africa/Luanda, mas guardar timestamps em UTC e apresentar no fuso configurado da loja.
- Desenho preparado para internacionalização futura, sem complicar prematuramente a primeira versão.

Não assumir que todas as lojas têm conectividade estável, processos digitais maduros ou dados de catálogo completos. O produto deve tolerar dados incompletos e oferecer correção humana.

## 3. Princípios inegociáveis

1. **Multi-tenancy real:** os dados de uma loja nunca podem ser vistos ou alterados por utilizadores de outra loja sem autorização explícita.
2. **Backend como autoridade:** toda a operação sensível é validada no servidor.
3. **RLS em profundidade:** todas as tabelas expostas no Supabase têm Row Level Security devidamente configurada e testada.
4. **IA sem privilégios:** modelos não recebem credenciais de base de dados nem autoridade para executar SQL ou ações livres.
5. **Confirmação humana:** operações de impacto comercial são confirmadas por pessoa autorizada, salvo política explicitamente configurada e testada.
6. **Auditoria:** alterações importantes deixam rasto verificável.
7. **Idempotência:** webhooks, mensagens e operações repetidas não duplicam efeitos.
8. **Recuperabilidade:** backups e testes de restauro fazem parte do plano de produção.
9. **Privacidade:** recolher apenas dados necessários, com finalidade e retenção definidas.
10. **Portabilidade:** código, migrações e configuração documentados; não depender do AI Studio como runtime obrigatório.
11. **Custo controlado:** nenhum serviço pago ou atividade que possa gerar custos é ativado sem aprovação explícita.
12. **Entrega incremental:** cada fase tem âmbito, testes, critérios de aceitação e relatório.

## 4. Decisões técnicas recomendadas

| Área | Decisão inicial | Justificação |
|---|---|---|
| Ambiente de desenvolvimento | Google AI Studio Build Mode | Ambiente principal de autoria e iteração, não garantia de segurança |
| Frontend | React + TypeScript | Ecossistema amplo e portabilidade |
| UI | Tailwind CSS 4 + shadcn/ui + ChatCN UI gratuito | Componentes consistentes; ChatCN obrigatório para UI de chat |
| Backend | Node.js + TypeScript | Partilha de tipos e lógica com o frontend; ecossistema de integrações |
| Arquitetura | Monólito modular | Menor complexidade operacional no início |
| Processos | API e worker separados, mesmo repositório | Isolar pedidos HTTP de tarefas demoradas |
| Base de dados | Supabase PostgreSQL | PostgreSQL gerido, Auth e Storage integráveis |
| Auth | Supabase Auth | Identidade e sessões |
| Autorização | Memberships e papéis no servidor + RLS | Evitar confiar no frontend ou em metadados editáveis |
| Validação | Zod ou alternativa equivalente | Validar entradas e contratos no servidor |
| Testes | Vitest + Playwright | Testes unitários, integração e E2E |
| ORM | Decidir na Fase 1 | Comparar SQL/migrations, Supabase client e ORM; evitar adicionar abstração sem benefício |
| IA | AI Provider Gateway, Gemini inicial | Abstração para evitar dependência de fornecedor |
| WhatsApp | Meta WhatsApp Cloud API oficial | Evitar integração não oficial como base de produção |
| Jobs | PostgreSQL transactional outbox + worker inicial | Durabilidade sem Redis prematuro |
| Storage | Adaptador privado; Supabase Storage inicialmente sujeito a validação | Portabilidade e controlo de acesso |
| Versionamento | GitHub | Histórico, branches e revisão |
| Deploy | Escolher após prova de conceito e análise de custos/região | Não assumir que AI Studio/Cloud Run é a única opção |

As versões exatas das dependências devem ser verificadas no momento da implementação, fixadas no lockfile e atualizadas conscientemente.

## 5. Modelo de utilizadores e lojas

Modelo recomendado:
- Uma identidade de utilizador pode pertencer a várias lojas.
- Uma loja pode ter vários membros.
- Cada associação utilizador-loja tem um papel e permissões.
- Um utilizador pode ter uma loja principal, mas não se presume que seja proprietário de todas as lojas a que tem acesso.
- Acesso administrativo global deve ser separado dos papéis de loja e fortemente protegido.

Papéis iniciais sugeridos:
- Owner: gestão integral da loja e membros.
- Manager: gestão operacional e comercial conforme permissões.
- Staff: tarefas operacionais limitadas.
- Viewer: leitura limitada.

As permissões finais devem ser definidas numa matriz explícita antes da Fase 2. Não usar `user_metadata` editável para autorização. Não confiar em `store_id` enviado pelo browser sem validar membership no servidor.

## 6. Domínios funcionais

1. Identity & Access
2. Store Management
3. Catalog & Product Variants
4. Inventory Ledger
5. Customers
6. Orders & Sales
7. Conversations & Message History
8. Conversation Context / Memory
9. AI Provider Gateway
10. Automation & Policy Engine
11. Documents & Extraction
12. Commercial History
13. WhatsApp Integrations
14. Notifications
15. Usage & Cost Controls
16. Audit & Security Events
17. Reporting

Cada domínio deve possuir regras e contratos claros. Evitar módulos que escrevam diretamente nas tabelas internas de outros domínios; usar serviços de domínio ou interfaces explícitas.

## 7. Fluxos principais

### 7.1 Pergunta de cliente
Webhook recebido → validação de assinatura → deduplicação → resolução da conta/número da loja → carregamento do contexto permitido → classificação de intenção → consulta de domínio → resposta baseada em factos verificados → validação → envio → persistência e métricas.

### 7.2 Comando de comerciante
Receção → identificação de identidade associada → verificação de membership e papel → interpretação → apresentação de resumo/impacto → confirmação quando necessária → execução transacional → audit log → resposta.

### 7.3 Entrada de stock
Mensagem/documento → identificar loja e produto → validar unidade e quantidade → mostrar stock atual, movimento e resultado previsto → confirmação → transação e ledger → auditoria.

### 7.4 Encomenda
Mensagem → validação de catálogo/preço/stock → criar encomenda pendente → informar cliente sem prometer confirmação → revisão do comerciante → aprovação/reserva conforme política → atualização de stock e estado → comunicação.

### 7.5 Documento comercial
Upload privado → verificação de tipo/tamanho → extração/OCR → classificação → validação aritmética e consistência → deteção de duplicados → correspondência a produtos/encomendas/fornecedores → revisão humana → operação autorizada → histórico e auditoria.

### 7.6 Pagamento
Um comprovativo visual ou resultado de OCR não confirma pagamento. Estado de pagamento só passa a confirmado com confirmação de fonte financeira autorizada ou reconciliação verificável, definida por integração e contrato.

## 8. Inventário e consistência

Adotar Inventory Ledger:
- movimentos imutáveis com quantidade, produto, loja, tipo, origem, operador, data e referência;
- saldo atual derivado ou mantido por projeção consistente;
- correções são novos movimentos, não edição destrutiva do passado;
- transações atómicas para evitar stock negativo ou overselling;
- variantes e unidades explícitas;
- política de reserva de stock para encomendas aprovada antes da implementação.

## 9. IA e segurança

AI Provider Gateway encaminha tarefas por tipo: intenção, resposta conversacional, classificação, extração e resumo.

Regras:
- modelos recebem apenas o contexto mínimo necessário;
- nunca recebem service-role key, acesso SQL livre ou ferramentas sem autorização;
- qualquer chamada a ferramenta produz proposta estruturada validada por schema;
- backend revalida identidade, papel, loja, estado, limites e impacto;
- resposta ao cliente deve ser fundamentada em dados atuais e não inventar preço, stock, horário ou confirmação;
- baixa confiança ou ambiguidade → pergunta de clarificação ou atendimento humano;
- aplicar proteção contra prompt injection, exfiltração entre lojas e conteúdo não confiável em documentos/mensagens;
- fallback determinístico quando IA indisponível;
- registar fornecedor, modelo, latência, tokens/custo estimado e resultado sem armazenar dados excessivos.

## 10. Memória conversacional

Três camadas:
1. Histórico de mensagens: registo de entrada e saída sujeito a política de retenção.
2. Estado ativo: intenção, entidade atual, pergunta pendente e contexto curto, com expiração configurável.
3. Perfil e histórico comercial: informação persistente e necessária à relação comercial.

Guardar identificadores estáveis, como `product_id`, não apenas nomes. Se o contexto estiver ambíguo, perguntar. Sem pings artificiais para manter sessões vivas. A política exata de expiração e retenção deve ser documentada na Fase 5 e revista com privacidade.

## 11. WhatsApp

- Integração oficial Meta Cloud API como caminho de produção.
- Embedded Signup/Tech Provider e revisão da aplicação a validar.
- Coexistência WhatsApp Business App + Cloud API apenas quando elegível e suportada para o caso concreto.
- Credenciais por conta/número armazenadas de forma segura no servidor.
- Webhooks autenticados, idempotentes e observáveis.
- Mensagens de saída respeitam políticas, templates e janelas de conversação Meta vigentes.
- Não assumir preços, franquias ou regras de mensagens sem consulta atual à documentação e tarifário Meta.
- Número central da Edvânia não é uma licença para aceder a lojas: cada comando exige autenticação e autorização.
- Não usar Baileys ou automação WhatsApp Web como fundação de produção.

## 12. Documentos e histórico comercial

Documentos possíveis: faturas, recibos, notas de compra, comprovativos de pagamento e documentos de fornecedor. Guardar original e extração em separado. Mostrar confiança e campos não confirmados. Deteção de duplicados é sinal de revisão, não prova de fraude.

Estados separados: recebido, processado, inconsistente, pendente de revisão, aprovado para registo, rejeitado, pagamento confirmado (apenas por fonte fiável).

## 13. Custos e planos

Criar medição por loja e fornecedor:
- chamadas/modelos de IA;
- mensagens WhatsApp;
- armazenamento e tráfego;
- OCR/processamento;
- infraestrutura;
- tarefas em segundo plano.

Definir quotas, limites suaves, limites rígidos, alertas e fallback. Separar custo estimado de faturação efetiva. Não implementar cobrança/subscrição real até escolha e validação do fornecedor, termos, fiscalidade e fluxo de suporte. Nenhum serviço pago será ativado sem autorização explícita.

## 14. Segurança e privacidade

- RLS em todas as tabelas expostas.
- Políticas `SELECT`, `INSERT`, `UPDATE`, `DELETE` específicas por papel e loja.
- `UPDATE` deve incluir `USING` e `WITH CHECK`; testar também SELECT necessário para UPDATE.
- Nunca expor service-role/secret keys no browser ou em variáveis públicas.
- Autorização no backend em cada ação sensível.
- Views devem respeitar RLS (por exemplo, `security_invoker` quando adequado).
- Evitar `SECURITY DEFINER` salvo necessidade justificada e revisão especializada.
- Rate limiting e proteção contra abuso.
- Verificação de assinatura de webhooks e idempotência.
- Segredos em secret manager/env do servidor, nunca no Git.
- Upload privado, limites de tamanho, validação MIME/assinatura de ficheiro e URLs assinadas de curta duração.
- Logs sem tokens, segredos, documentos ou conteúdo pessoal desnecessário.
- Gestão de sessões, revogação e recuperação de conta.
- Threat model e revisão de privacidade antes do piloto.

## 15. Estratégia de implementação

Fase 0 — Introdução, requisitos, inventário de decisões e plano de trabalho.  
Fase 1 — Fundação técnica, repositório, ambiente, convenções, CI e estrutura.  
Fase 2 — Identidade, memberships, multi-tenancy e autorização.  
Fase 3 — Modelo de dados, migrações, RLS e Storage privado.  
Fase 4 — Lojas, catálogo, variantes e inventário ledger.  
Fase 5 — Clientes, encomendas, vendas e histórico comercial básico.  
Fase 6 — Motor conversacional, memória, AI Gateway e políticas.  
Fase 7 — Documentos, OCR, revisão e associação comercial.  
Fase 8 — Integração WhatsApp e onboarding Meta, inicialmente em ambiente de teste.  
Fase 9 — Dashboard, simuladores e experiência integrada.  
Fase 10 — Testes integrados, segurança, recuperação, custos e primeiro piloto controlado.

A ordem poderá ser ajustada após a Fase 0, mas não se deve saltar os critérios de segurança e dados antes de integrar canais reais.

## 16. Primeiro teste

O primeiro teste integrado deve usar:
- lojas fictícias;
- utilizadores de teste;
- produtos e clientes sintéticos;
- mensagens simuladas;
- documentos de demonstração sem dados reais;
- provider mock ou sandbox;
- números WhatsApp reais apenas após aprovação, onboarding e validação separados.

Cenários mínimos:
1. isolamento entre duas lojas;
2. utilizador sem permissão tenta consultar outra loja;
3. pergunta de stock com dados corretos;
4. contexto ambíguo solicita clarificação;
5. entrada de stock exige confirmação;
6. evento webhook duplicado não duplica operação;
7. encomenda permanece pendente até aprovação;
8. documento inconsistente não atualiza stock;
9. IA indisponível ativa fallback;
10. restauro de backup de teste.

## 17. Definição de pronto para produção

Não declarar produção pronta sem:
- testes de isolamento e autorização aprovados;
- revisão RLS;
- backups e restauro demonstrados;
- monitorização e alertas;
- políticas de privacidade e termos revistos;
- avaliação jurídica local;
- revisão de custos e contratos;
- aprovação Meta e integrações necessárias;
- plano de incidentes e suporte;
- testes com utilizadores piloto e consentimento;
- critérios de disponibilidade e recuperação definidos.

## 18. Fontes oficiais a consultar novamente antes de implementar

As versões e políticas mudam. O AI Studio deve confirmar documentação atual e registar data e URL consultados.

- Google AI Studio: https://ai.google.dev/gemini-api/docs
- Google AI Studio Build mode: https://ai.google.dev/gemini-api/docs/aistudio-build-mode
- Google Cloud Run: https://cloud.google.com/run/docs
- Supabase Docs: https://supabase.com/docs
- Supabase Changelog: https://supabase.com/changelog
- Supabase Security: https://supabase.com/docs/guides/security
- Meta WhatsApp Cloud API: https://developers.facebook.com/docs/whatsapp/cloud-api
- Meta Embedded Signup: https://developers.facebook.com/docs/whatsapp/embedded-signup
- OWASP ASVS: https://owasp.org/www-project-application-security-verification-standard/
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- Agência de Proteção de Dados de Angola: https://apd.ao/ (confirmar portal e legislação aplicável)

Não tratar esta lista como prova de que todos os requisitos legais ou comerciais foram satisfeitos.
