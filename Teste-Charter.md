# Teste Charter

Inspirado em Session-Based Test Management, o charter abaixo guia sessões exploratórias complementares aos testes automatizados.

## Charter principal

| Campo | Valor |
|---|---|
| Test Charter | Explore a jornada de agendamento da BeautyBook API. |
| Com | Heurísticas de permissão, validação de dados, conflito de agenda, limites de horário e comportamento sob carga. |
| Para descobrir | Se a API impede agendamentos indevidos, preserva as regras do salão e retorna mensagens claras para consumidores da API. |
| Tamanho sugerido | 30 minutos |
| Módulos | Auth, Services, Business Rules, Availability e Appointments |
| Testador | QA / Desenvolvedor responsável |

## Missões exploratórias

| ID | Missão | Foco | Resultado esperado |
|---|---|---|---|
| CH-001 | Explorar criação de agendamentos com dados próximos ao limite. | Datas, horários, telefones e serviços. | Identificar falhas de validação não cobertas por testes automatizados. |
| CH-002 | Explorar permissões entre ADMIN e CLIENT. | Criar, editar, excluir e consultar recursos. | Confirmar que perfis não conseguem acessar funções indevidas. |
| CH-003 | Explorar disponibilidade após alteração de regras. | Dias, intervalos e expediente. | Confirmar que horários disponíveis refletem a regra atual. |
| CH-004 | Explorar serviços que exigem avaliação. | Agendamento pendente e disponibilidade automática. | Verificar consistência entre serviços, disponibilidade e agendamento. |
| CH-005 | Explorar comportamento sob carga leve. | Smoke K6 e jornada principal. | Observar erros intermitentes e tempos fora do esperado. |

## Notas esperadas durante a sessão

Use prefixos simples:

- `(I)` Informação observada.
- `(R)` Risco identificado.
- `(D)` Defeito encontrado.
- `(P)` Pergunta aberta para negócio ou produto.

## Exemplo de registro

| Tipo | Nota |
|---|---|
| I | Ao alterar dias de funcionamento para incluir domingo, a disponibilidade deve respeitar a nova regra. |
| R | Como os dados ficam em memória, execuções de performance podem interferir em execuções manuais se a API não for reiniciada. |
| D | Registrar aqui qualquer retorno inesperado, status code incorreto ou mensagem confusa. |
| P | O cliente deve poder cancelar uma solicitação pendente de avaliação com as mesmas regras de um agendamento confirmado? |
