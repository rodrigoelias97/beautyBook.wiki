# Relatório de Sessão

Modelo para registrar execuções exploratórias da BeautyBook API.

## Identificação

| Campo | Valor |
|---|---|
| Data e hora do início | Preencher durante a execução |
| Nome do testador | Preencher |
| Módulo | Auth / Services / Business Rules / Availability / Appointments / Performance |
| Duração | 30 minutos |
| Ambiente | Localhost ou ambiente informado |

## Charter

Explore `<alvo>` com `<recursos/heuristicas>` para descobrir `<informacao ou risco>`.

Exemplo:

Explore a criação de agendamentos com regras de funcionamento alteradas, usando dados válidos, inválidos e próximos aos limites, para descobrir se a API impede conflitos e retorna mensagens claras.

## Notas

| Tipo | Descrição |
|---|---|
| I | Informação observada durante a sessão. |
| R | Risco identificado. |
| D | Defeito encontrado. |
| P | Pergunta aberta. |

## Defeitos encontrados

| ID | Resumo | Severidade | Evidência |
|---|---|---|---|
| DEF-001 | Preencher se houver defeito. | Alta/Média/Baixa | Print, log, payload ou resposta HTTP. |

## Perguntas

| ID | Pergunta | Destino |
|---|---|---|
| P-001 | A regra de cancelamento de 48 horas vale também para solicitações pendentes? | Produto |
| P-002 | O limite de dois agendamentos por dia deve considerar agendamentos pendentes? | Produto |
| P-003 | O telefone deve aceitar máscara ou apenas 11 dígitos numéricos? | Produto |

## Encerramento

| Campo | Valor |
|---|---|
| Cobertura percebida | Alta / Média / Baixa |
| Riscos novos | Preencher |
| Próximas ações | Preencher |
