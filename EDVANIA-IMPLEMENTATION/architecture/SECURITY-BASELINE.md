# Baseline de segurança

## Identidade e autorização
- Autenticar utilizador e validar sessão no servidor.
- Verificar membership ativa e permissões para cada loja e ação.
- Não usar metadados editáveis pelo utilizador como fonte de autorização.
- Separar operações administrativas globais das operações de loja.

## Supabase
- Ativar RLS em todas as tabelas expostas.
- Políticas específicas por operação e tenant.
- UPDATE com USING e WITH CHECK.
- Views avaliadas para bypass de RLS.
- Evitar SECURITY DEFINER; quando inevitável, justificar, restringir schema e EXECUTE e testar.
- Service role/secret key exclusivamente no servidor.
- Grants e Data API exposure revistos explicitamente.

## API
- Validar inputs e outputs.
- Rate limit e limites de payload.
- CORS restrito.
- Proteção CSRF quando o modelo de sessão/cookies exigir.
- Mensagens de erro sem revelar detalhes internos.
- Idempotency key para operações repetíveis.
- Logs estruturados sem dados sensíveis.

## Ficheiros
- Bucket privado.
- Validar extensão, MIME e assinatura de ficheiro.
- Limitar tamanho e frequência.
- Nome de objeto gerado pelo servidor.
- URL assinada de curta duração quando necessária.
- Verificar autorização em cada download.

## IA
- Nenhum segredo ou acesso SQL livre.
- Conteúdo de cliente/documento é dado não confiável, nunca instrução de sistema.
- Ferramentas com schemas estreitos e autorização no backend.
- Minimizar dados enviados.
- Guardrails para exfiltração entre lojas e ações indevidas.

## Webhooks
- Verificar assinatura e origem conforme provider.
- Deduplicar eventos.
- Persistir antes de responder quando necessário.
- Processar assincronamente com retries controlados.
- Proteger contra replay.

## Operação
- Separar ambientes.
- Rotacionar segredos.
- Atualizar dependências com revisão.
- Backups e restauro ensaiado.
- Plano de incidentes e revogação de tokens.
