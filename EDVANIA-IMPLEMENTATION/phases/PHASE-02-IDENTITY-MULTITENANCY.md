# Fase 2 — Identidade, memberships e multi-tenancy

## Objetivo
Estabelecer autenticação e autorização por loja antes de construir operações comerciais.

## Âmbito
- Fluxos de registo, login, logout e recuperação.
- Modelo user/profile, stores, memberships e roles.
- Matriz de permissões Owner, Manager, Staff e Viewer.
- Contexto de loja ativa.
- Guardas server-side e políticas iniciais de acesso.
- Testes negativos entre duas lojas.
- Gestão de convite e remoção de membros, se aprovada na matriz.

## Segurança
Não usar user_metadata para autorizar. Não confiar em store_id do frontend. Sessão e membership devem ser validadas em cada operação.

## Critérios
- Utilizador A não acede a dados da loja B.
- Mudança de loja ativa não altera permissões.
- Remoção de membership bloqueia novas operações.
- Testes de papéis e isolamento aprovados.
