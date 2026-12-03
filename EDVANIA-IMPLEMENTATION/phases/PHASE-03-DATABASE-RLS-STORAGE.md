# Fase 3 — Base de dados, RLS e Storage

## Objetivo
Criar o modelo de dados versionado e as políticas de acesso.

## Âmbito
- ERD e dicionário de dados.
- Migrações SQL versionadas.
- Chaves, constraints, índices e enums/check constraints justificados.
- RLS em todas as tabelas expostas.
- Policies específicas por ação e papel.
- Views protegidas; rever funções e privilégios.
- Storage privado e policies por loja.
- Testes com utilizadores de lojas distintas.
- Procedimento de backup/exportação e restauro de teste.

## Critérios
- Migrações reproduzíveis.
- Sem tabela exposta sem RLS e grants revistos.
- Policies SELECT/INSERT/UPDATE/DELETE verificadas.
- UPDATE com USING e WITH CHECK.
- Storage não permite enumerar ou descarregar ficheiros de outra loja.
- Restauro demonstrado num ambiente não produtivo.
