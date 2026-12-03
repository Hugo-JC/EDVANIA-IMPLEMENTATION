# Fase 1 — Fundação técnica

## Objetivo
Criar a estrutura portátil do projeto, ferramentas de qualidade e convenções de desenvolvimento.

## Âmbito previsto
- Confirmar arquitetura de workspace/repositório.
- Configurar React + TypeScript e sistema de estilos/UI.
- Integrar ChatCN UI gratuito apenas quando necessário para chat.
- Preparar backend Node.js + TypeScript como aplicação/processo separado.
- Definir configuração por ambiente e validação de env.
- Configurar lint, format, typecheck, build e testes.
- Configurar CI sem deploy automático.
- Criar documentação de desenvolvimento.
- Confirmar build fora do AI Studio.

## Restrições
Não ligar serviços pagos, Supabase remoto, Meta, Gemini com dados reais ou billing. Não fazer deploy.

## Critérios
- Instalação reproduzível.
- Build e typecheck aprovados.
- Frontend e backend arrancam em desenvolvimento.
- Segredos de exemplo apenas em `.env.example`, sem valores reais.
- CI executa verificações.
- Relatório e autorização para Fase 2.
