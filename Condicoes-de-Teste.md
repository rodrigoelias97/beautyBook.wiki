# Condições de Teste

As condições abaixo foram derivadas das regras de negócio, critérios de aceitação e riscos da API.

| ID | Condição de teste | Rastreabilidade | Prioridade |
|---|---|---|---|
| CTD-001 | Autenticar administrador por username. | AUTH-RN-01 | Alta |
| CTD-002 | Autenticar administrador por e-mail. | AUTH-RN-01 | Alta |
| CTD-003 | Autenticar cliente por username. | AUTH-RN-01 | Alta |
| CTD-004 | Autenticar cliente por e-mail. | AUTH-RN-01 | Alta |
| CTD-005 | Rejeitar login/senha inválidos ou vazios. | AUTH-RN-02 | Alta |
| CTD-006 | Listar serviços somente para usuário autenticado. | SRV-RN-01 | Alta |
| CTD-007 | Permitir cadastro, edição e exclusão de serviços apenas para ADMIN. | SRV-RN-02 | Alta |
| CTD-008 | Validar nome obrigatório, tamanho máximo e duplicidade de serviço. | SRV-RN-03 | Alta |
| CTD-009 | Validar `necessitaAvaliacao`, `tempoServico` e `valor`. | SRV-RN-04 | Alta |
| CTD-010 | Consultar regras de negócio para ADMIN e CLIENT autenticados. | BR-RN-01 | Média |
| CTD-011 | Permitir atualização de regras somente para ADMIN. | BR-RN-02 | Alta |
| CTD-012 | Validar horário de abertura, fechamento e intervalos. | BR-RN-03 | Alta |
| CTD-013 | Permitir qualquer dia válido da semana e rejeitar strings inválidas. | BR-RN-04 | Média |
| CTD-014 | Consultar disponibilidade com parâmetros obrigatórios. | AVL-RN-01 | Alta |
| CTD-015 | Rejeitar serviços inexistentes ou que exigem avaliação na disponibilidade automática. | AVL-RN-02 | Alta |
| CTD-016 | Exibir horários livres sem conflitos com agenda, intervalos e expediente. | AVL-RN-03 | Alta |
| CTD-017 | Criar agendamento confirmado para serviço comum. | AGD-RN-01 | Alta |
| CTD-018 | Criar solicitação pendente para serviço que exige avaliação. | AGD-RN-02 | Alta |
| CTD-019 | Impedir cliente de criar agendamento para outro cliente. | AGD-RN-03 | Alta |
| CTD-020 | Permitir ADMIN criar agendamento para cliente. | AGD-RN-04 | Alta |
| CTD-021 | Bloquear terceiro agendamento do mesmo cliente no mesmo dia. | AGD-RN-05 | Média |
| CTD-022 | Bloquear conflito de horário com agendamento confirmado. | AGD-RN-06 | Alta |
| CTD-023 | Validar campos de data, hora, telefone, cliente e serviço. | AGD-RN-07 | Alta |
| CTD-024 | Permitir cancelamento com antecedência mínima de 48 horas. | AGD-RN-08 | Alta |
| CTD-025 | Restringir exclusão de agendamento ao ADMIN. | AGD-RN-09 | Alta |
| CTD-026 | Verificar jornada principal sob smoke/load/stress/spike. | PERF-RN-01 | Média |
