# Teste Baseado em Riscos

## Escala

| Valor | Probabilidade | Impacto |
|---|---|---|
| 1 | Baixa | Baixo |
| 2 | Média | Médio |
| 3 | Alta | Alto |

Exposição ao risco = probabilidade x impacto.

## Matriz de riscos

| ID | Risco | Prob. | Impacto | Exposição | Prioridade | Mitigação / cobertura |
|---|---|---:|---:|---:|---|---|
| R-001 | Cliente conseguir agendar para outro cliente. | 2 | 3 | 6 | Alta | Testes CT-AGD-002 e autorização por perfil. |
| R-002 | ADMIN não conseguir criar agenda para cliente. | 2 | 3 | 6 | Alta | Testes CT-AGD-004 e CT-AGD-005. |
| R-003 | Dois agendamentos ocuparem o mesmo horário. | 3 | 3 | 9 | Crítica | CT-AGD-007 e CT-AVL-006. |
| R-004 | Disponibilidade mostrar horário dentro de intervalo ou fora do expediente. | 2 | 3 | 6 | Alta | CT-BR-005, CT-BR-006, CT-AVL-005 e CT-AVL-006. |
| R-005 | Serviço com avaliação ser agendado automaticamente como confirmado. | 2 | 3 | 6 | Alta | CT-AGD-003, CT-AGD-005 e CT-AVL-004. |
| R-006 | Usuário cliente cadastrar, editar ou excluir serviços. | 2 | 3 | 6 | Alta | CT-SRV-006, CT-SRV-013 e CT-SRV-015. |
| R-007 | Validações aceitarem dados inválidos. | 3 | 2 | 6 | Alta | Casos de formato para data, hora, telefone, valor e tempo. |
| R-008 | Login aceitar credenciais inválidas. | 2 | 3 | 6 | Alta | CT-AUTH-005 a CT-AUTH-010. |
| R-009 | Alteração de regras permitir dias inexistentes. | 2 | 2 | 4 | Média | CT-BR-008. |
| R-010 | API degradar em carga simples. | 2 | 2 | 4 | Média | Testes K6 smoke, load, stress e spike. |
| R-011 | Banco em memória gerar resultado diferente entre execuções. | 2 | 2 | 4 | Média | Reset antes de cada teste de API. |
| R-012 | Documentação divergir da API. | 2 | 2 | 4 | Média | Revisar Swagger e wiki a cada mudança de rota. |

## Priorização

| Prioridade | Critério | Ação |
|---|---|---|
| Crítica | Exposição 8-9 | Automatizar, revisar a cada mudança e bloquear entrega se falhar. |
| Alta | Exposição 6 | Automatizar e executar em regressão. |
| Média | Exposição 3-5 | Cobrir por teste automatizado ou exploratório. |
| Baixa | Exposição 1-2 | Registrar e acompanhar. |

## Cobertura atual por risco

| Área | Cobertura |
|---|---|
| Autenticação | Alta |
| Autorização | Alta |
| Serviços | Alta |
| Regras de negócio | Alta |
| Disponibilidade | Alta |
| Agendamentos | Alta |
| Performance | Média |
| Persistência | Baixa, pois o banco ainda é em memória |
