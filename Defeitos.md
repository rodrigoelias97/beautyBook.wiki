# Defeitos

Modelo de relato de defeito baseado em ISO-29119-3 e ferramentas de gestão de defeitos.

## Template

| Campo | Descrição |
|---|---|
| ID | Identificador único do defeito. |
| Título | Descrição breve e objetiva. |
| Testador | Pessoa que encontrou o defeito. |
| Data e hora | Momento da identificação. |
| Ambiente | Local, branch, commit, navegador/ferramenta se aplicável. |
| Resultado esperado | Como a API deveria se comportar. |
| Resultado atual | O que aconteceu de fato. |
| Passos para reproduzir | Sequência mínima para reproduzir. |
| Evidências | Payload, resposta HTTP, log, print ou relatório. |
| Prioridade | Ordem sugerida de correção. |
| Severidade | Impacto para usuário ou negócio. |
| Rastreabilidade | Caso de teste, condição, risco ou requisito relacionado. |
| Status | Novo, Em análise, Em correção, Corrigido, Reaberto, Fechado. |

## Exemplo

| Campo | Valor |
|---|---|
| ID | DEF-AGD-001 |
| Título | API permite criar agendamento em horário conflitante. |
| Resultado esperado | Retornar `409 TIME_SLOT_OVERLAP`. |
| Resultado atual | Retornou `201 CONFIRMED`. |
| Evidências | Payload de criação e resposta HTTP. |
| Prioridade | Alta |
| Severidade | Alta |
| Rastreabilidade | CT-AGD-007, R-003 |
| Status | Novo |
