# Critérios de aceitação transversais

Uma fase só pode ser concluída quando os critérios aplicáveis forem demonstrados.

## Qualidade técnica
- TypeScript sem erros relevantes.
- Lint e build aprovados.
- Dependências fixadas e lockfile versionado.
- Sem segredos ou credenciais no cliente/repositório.
- Erros tratados e logs sem dados sensíveis.

## Segurança
- Autenticação e autorização verificadas no servidor.
- Utilizador de uma loja não lê nem altera dados de outra.
- Ações sensíveis verificam papel e contexto atual.
- RLS testada com utilizadores e lojas diferentes.
- Upload e endpoints limitados e validados.
- Webhooks validados e idempotentes quando aplicável.

## Dados
- Migrações versionadas e reproduzíveis.
- Restrições, chaves estrangeiras e índices justificados.
- Datas em UTC; timezone de apresentação configurável.
- Operações comerciais atómicas.
- Auditoria para alterações críticas.

## IA
- Modelo não possui acesso SQL livre nem segredo privilegiado.
- Saídas estruturadas validadas.
- Dados comerciais consultados no backend.
- Resposta não inventa factos.
- Fallback e handoff testados.
- Custos e utilização medidos.

## UX
- Estados loading, empty, error e success.
- Formulários com validação e mensagens claras.
- Acessibilidade básica por teclado e leitor de ecrã.
- Layout responsivo.
- ChatCN UI gratuito aplicado nas experiências de chat.

## Operação
- Logs e métricas suficientes para diagnosticar falhas.
- Jobs recuperáveis e deduplicados.
- Backups/restauro testados antes de produção.
- Custos e dependências externas documentados.
