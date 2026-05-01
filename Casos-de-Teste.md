# Casos de Teste

Os casos de teste seguem o padrão dos modelos baseados na ISO-29119-3: identificação, título, prioridade, rastreabilidade, pré-condições, ação e resultado esperado.

## Pré-condições gerais

- API disponível em `http://localhost:3000`.
- Dependências instaladas com `npm install`.
- Banco em memória carregado com usuários, serviços e regras padrão.
- Usuário ADMIN: `admin` / `admin123`.
- Usuário CLIENT: `cliente` / `cliente123`.
- Token enviado no header `Authorization: Bearer <token>` para rotas protegidas.

## Autenticação

| ID | Título | Prioridade | Resultado esperado |
|---|---|---|---|
| CT-AUTH-001 | Autenticar administrador usando username. | Alta | Retorna `200`, token Bearer e dados do usuário ADMIN. |
| CT-AUTH-002 | Autenticar administrador usando e-mail. | Alta | Retorna `200`, token Bearer e dados do usuário ADMIN. |
| CT-AUTH-003 | Autenticar cliente usando username. | Alta | Retorna `200`, token Bearer e dados do usuário CLIENT. |
| CT-AUTH-004 | Autenticar cliente usando e-mail. | Alta | Retorna `200`, token Bearer e dados do usuário CLIENT. |
| CT-AUTH-005 | Rejeitar acesso com login incorreto. | Alta | Retorna `401 UNAUTHORIZED`. |
| CT-AUTH-006 | Rejeitar acesso com login vazio. | Alta | Retorna `401 UNAUTHORIZED`. |
| CT-AUTH-007 | Rejeitar acesso com senha incorreta. | Alta | Retorna `401 UNAUTHORIZED`. |
| CT-AUTH-008 | Rejeitar acesso com senha vazia. | Alta | Retorna `401 UNAUTHORIZED`. |
| CT-AUTH-009 | Rejeitar acesso com login e senha incorretos. | Alta | Retorna `401 UNAUTHORIZED`. |
| CT-AUTH-010 | Rejeitar acesso com login e senha vazios. | Alta | Retorna `401 UNAUTHORIZED`. |

## Serviços

| ID | Título | Prioridade | Resultado esperado |
|---|---|---|---|
| CT-SRV-001 | Bloquear listagem quando o usuário não estiver autenticado. | Alta | Retorna `401 UNAUTHORIZED`. |
| CT-SRV-002 | Listar serviços para administrador autenticado. | Alta | Retorna lista de serviços. |
| CT-SRV-003 | Listar serviços para cliente autenticado. | Alta | Retorna lista de serviços. |
| CT-SRV-004 | Permitir que o administrador cadastre novo serviço. | Alta | Retorna `201` com serviço criado. |
| CT-SRV-005 | Permitir serviço com avaliação sem valor e tempo. | Alta | Retorna `201`, `tempoServico` e `valor` como `null`. |
| CT-SRV-006 | Impedir que o cliente cadastre serviço. | Alta | Retorna `403 FORBIDDEN`. |
| CT-SRV-007 | Rejeitar nome duplicado. | Alta | Retorna `409 SERVICE_NAME_ALREADY_EXISTS`. |
| CT-SRV-008 | Bloquear cadastro sem nome. | Alta | Retorna `400 VALIDATION_ERROR`. |
| CT-SRV-009 | Retornar erro ao buscar serviço inexistente. | Média | Retorna `404 RESOURCE_NOT_FOUND`. |
| CT-SRV-010 | Permitir que o administrador atualize serviço. | Alta | Retorna `200` com dados atualizados. |
| CT-SRV-011 | Permitir atualizar serviço para exigir avaliação. | Alta | Retorna `200`, valor e tempo removidos. |
| CT-SRV-012 | Bloquear atualização com nome duplicado. | Alta | Retorna `409 SERVICE_NAME_ALREADY_EXISTS`. |
| CT-SRV-013 | Bloquear que o cliente atualize serviço. | Alta | Retorna `403 FORBIDDEN`. |
| CT-SRV-014 | Permitir que o administrador exclua serviço. | Alta | Retorna `204`. |
| CT-SRV-015 | Bloquear que o cliente exclua serviço. | Alta | Retorna `403 FORBIDDEN`. |
| CT-SRV-016 | Bloquear nome com mais de 44 caracteres. | Média | Retorna `400 VALIDATION_ERROR`. |
| CT-SRV-017 | Bloquear serviço sem valor e tempo quando não exige avaliação. | Alta | Retorna `400 VALIDATION_ERROR`. |
| CT-SRV-018 | Bloquear valor negativo. | Alta | Retorna `400 VALIDATION_ERROR`. |
| CT-SRV-019 | Bloquear valor zero. | Alta | Retorna `400 VALIDATION_ERROR`. |
| CT-SRV-020 | Bloquear valor em string. | Média | Retorna `400 VALIDATION_ERROR`. |
| CT-SRV-021 | Bloquear tempo menor que `00:15`. | Média | Retorna `400 VALIDATION_ERROR`. |
| CT-SRV-022 | Permitir tempo no limite mínimo `00:15`. | Média | Retorna `201`. |
| CT-SRV-023 | Permitir tempo no limite máximo `08:00`. | Média | Retorna `201`. |
| CT-SRV-024 | Bloquear tempo maior que `08:00`. | Média | Retorna `400 VALIDATION_ERROR`. |
| CT-SRV-025 | Bloquear hora fora do formato. | Alta | Retorna `400 VALIDATION_ERROR`. |

## Regras de negócio

| ID | Título | Prioridade | Resultado esperado |
|---|---|---|---|
| CT-BR-001 | Retornar regras atuais para administrador autenticado. | Média | Retorna horário padrão e dias de terça a sábado. |
| CT-BR-002 | Retornar regras atuais para cliente autenticado. | Média | Retorna horário padrão e dias de terça a sábado. |
| CT-BR-003 | Permitir atualização por administrador. | Alta | Retorna regras atualizadas. |
| CT-BR-004 | Impedir atualização por cliente. | Alta | Retorna `403 FORBIDDEN`. |
| CT-BR-005 | Validar fechamento maior que abertura. | Alta | Retorna `400 VALIDATION_ERROR`. |
| CT-BR-006 | Validar fim de intervalo maior que início. | Alta | Retorna `400 VALIDATION_ERROR`. |
| CT-BR-007 | Permitir qualquer dia válido da semana. | Média | Retorna dias informados. |
| CT-BR-008 | Validar dia da semana inválido. | Média | Retorna `400 VALIDATION_ERROR`. |
| CT-BR-009 | Validar horários em formato incorreto. | Alta | Retorna `400 VALIDATION_ERROR`. |

## Disponibilidade

| ID | Título | Prioridade | Resultado esperado |
|---|---|---|---|
| CT-AVL-001 | Exigir parâmetros obrigatórios. | Alta | Retorna `400 VALIDATION_ERROR`. |
| CT-AVL-002 | Validar formato do horário informado. | Alta | Retorna `400 VALIDATION_ERROR`. |
| CT-AVL-003 | Informar erro para serviço inexistente. | Alta | Retorna `404 RESOURCE_NOT_FOUND`. |
| CT-AVL-004 | Recusar agenda automática para serviço com avaliação. | Alta | Retorna `400 SERVICE_REQUIRES_EVALUATION`. |
| CT-AVL-005 | Retornar lista vazia fora do funcionamento. | Média | Retorna `horariosDisponiveis: []`. |
| CT-AVL-006 | Ocultar horários com conflito existente. | Alta | Horário ocupado não aparece na lista. |
| CT-AVL-007 | Retornar horários apenas de meia em meia hora. | Média | Minutos sempre `00` ou `30`. |

## Agendamentos

| ID | Título | Prioridade | Resultado esperado |
|---|---|---|---|
| CT-AGD-001 | Cliente cria agendamento confirmado. | Alta | Retorna `201 CONFIRMED`. |
| CT-AGD-002 | Impedir que o cliente agende para outro cliente. | Alta | Retorna `403 FORBIDDEN`. |
| CT-AGD-003 | Criar pendência para serviço com avaliação. | Alta | Retorna `PENDENTE_AVALIACAO`. |
| CT-AGD-004 | Administrador cria agendamento confirmado para cliente. | Alta | Retorna `201 CONFIRMED`. |
| CT-AGD-005 | Administrador cria solicitação pendente. | Alta | Retorna `PENDENTE_AVALIACAO`. |
| CT-AGD-006 | Bloquear terceiro agendamento no mesmo dia. | Média | Retorna `400 DAILY_APPOINTMENT_LIMIT_REACHED`. |
| CT-AGD-007 | Bloquear conflito de horário. | Alta | Retorna `409 TIME_SLOT_OVERLAP`. |
| CT-AGD-008 | Exigir data na listagem administrativa. | Média | Retorna `400 VALIDATION_ERROR`. |
| CT-AGD-009 | Listar agendamentos do dia para administrador. | Alta | Retorna lista ordenada. |
| CT-AGD-010 | Permitir que o cliente consulte o próprio agendamento. | Alta | Retorna agendamento solicitado. |
| CT-AGD-011 | Cancelar com antecedência mínima de 48 horas. | Alta | Retorna status `CANCELLED`. |
| CT-AGD-012 | Impedir cancelamento fora da janela de 48 horas. | Alta | Retorna `400 CANCELLATION_WINDOW_EXPIRED`. |
| CT-AGD-013 | Permitir que o administrador exclua agendamento. | Alta | Retorna `204`. |
| CT-AGD-014 | Impedir que o cliente exclua agendamento. | Alta | Retorna `403 FORBIDDEN`. |
| CT-AGD-015 | Impedir data fora do formato. | Alta | Retorna `400 VALIDATION_ERROR`. |
| CT-AGD-016 | Impedir hora fora do formato. | Alta | Retorna `400 VALIDATION_ERROR`. |
| CT-AGD-017 | Impedir telefone fora do formato. | Alta | Retorna `400 VALIDATION_ERROR`. |
| CT-AGD-018 | Impedir telefone com texto. | Alta | Retorna `400 VALIDATION_ERROR`. |
| CT-AGD-019 | Impedir cliente inexistente. | Alta | Retorna `404 RESOURCE_NOT_FOUND`. |
| CT-AGD-020 | Impedir serviço inexistente. | Alta | Retorna `404 RESOURCE_NOT_FOUND`. |
| CT-AGD-021 | Impedir telefone fora do padrão. | Alta | Retorna `400 VALIDATION_ERROR`. |
