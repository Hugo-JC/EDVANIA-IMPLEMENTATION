# Protocolo de execução e autorização

## 1. Estados de uma fase

Cada fase deve passar por:
1. `NOT_STARTED`
2. `ANALYSIS`
3. `AWAITING_APPROVAL`
4. `APPROVED`
5. `IMPLEMENTING`
6. `VERIFYING`
7. `COMPLETED`, `BLOCKED` ou `FAILED`

Não saltar estados. A autorização é explícita e limitada à fase, âmbito e alterações descritos no pedido de autorização.

## 2. Antes de pedir autorização

O agente deve:
- ler os documentos relevantes;
- inspecionar o repositório;
- identificar ficheiros e componentes afetados;
- verificar versões e documentação oficial;
- apresentar plano de alterações;
- listar comandos, dependências, serviços externos e custos;
- explicar riscos, migrações e reversão;
- listar testes e critérios de aceitação.

## 3. O que conta como autorização

Apenas uma resposta clara do utilizador a aprovar o âmbito apresentado. Silêncio, “ok” ambíguo ou aprovação de uma fase anterior não autorizam a fase atual. Se o âmbito mudar materialmente, pedir nova autorização.

## 4. Ações que exigem autorização específica

- instalar dependências ou executar comandos que alterem estado;
- alterar schema, migrations ou dados;
- criar/alterar serviços externos;
- ativar billing, planos pagos, domínio, infraestrutura paga ou API paga;
- publicar, fazer deploy, enviar mensagens reais ou ligar números reais;
- eliminar ficheiros, dados, branches ou recursos;
- executar migrações em produção.

## 5. Execução

- trabalhar em branch própria quando houver Git;
- evitar commits/merges sem pedido;
- preservar trabalho existente;
- implementar apenas o âmbito autorizado;
- usar dados sintéticos;
- manter segredos fora do repositório;
- preferir mudanças pequenas e reversíveis;
- não declarar sucesso sem resultado de teste.

## 6. Verificação

Executar testes relevantes para o âmbito:
- lint/typecheck/build;
- unitários;
- integração;
- testes de autorização e isolamento;
- E2E quando aplicável;
- verificações de segurança e migrações.

Registar comandos e resultados reais. Se algum teste não foi executado, declarar isso explicitamente.

## 7. Conclusão e passagem

No fim:
- atualizar `PROJECT-STATE.md`;
- atualizar `CHANGELOG.md`;
- anexar relatório da fase;
- listar falhas, limitações e dívida técnica;
- indicar critérios não cumpridos;
- propor a próxima fase, sem a executar;
- aguardar autorização.

## 8. Paragem obrigatória

Parar e pedir orientação se:
- documentação oficial contradiz o plano;
- requisito implica custo não aprovado;
- credenciais ou acesso são necessários;
- há risco de perda de dados;
- segurança/isolamento não pode ser demonstrado;
- teste crítico falha;
- escopo precisa de alteração.
