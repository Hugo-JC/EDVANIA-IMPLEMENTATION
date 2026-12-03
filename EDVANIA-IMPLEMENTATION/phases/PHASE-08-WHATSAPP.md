# Fase 8 — WhatsApp e onboarding

## Objetivo
Integrar a Meta Cloud API oficial em ambiente de desenvolvimento/teste.

## Pré-condições
- Fases de identidade, autorização, conversação e testes aprovadas.
- Conta Meta e permissões adequadas disponíveis.
- Requisitos de Tech Provider/Embedded Signup revistos.
- Custos e tarifário atual revistos.
- Credenciais de teste aprovadas e guardadas no servidor.

## Âmbito
- Webhook verification e validação de assinatura.
- Idempotência e persistência de eventos.
- Adapter de mensagens recebidas/enviadas.
- Mapeamento de número para loja.
- Templates e políticas de mensagens conforme regras atuais.
- Gestão de tokens, revogação e estado de conexão.
- Simulação do número central e verificação de identidade do comerciante.
- Coexistência apenas se elegível e testada.

## Critérios
- Webhook inválido é rejeitado.
- Evento duplicado não duplica mensagens nem ações.
- Loja A não recebe mensagens da loja B.
- Token não aparece em frontend/log/Git.
- Falhas são observáveis e recuperáveis.
- Nenhum número de cliente real é contactado sem autorização específica.
