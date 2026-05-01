# Estratégia de Teste

## Abordagem geral

A estratégia combina testes automatizados de API, validações de regras de negócio, testes baseados em risco e sessões exploratórias. A automação cobre os fluxos determinísticos e repetitivos; o charter exploratório cobre perguntas, comportamentos inesperados e riscos que não aparecem facilmente em tabelas de decisão.

## Pirâmide aplicada

| Camada | Como foi aplicada |
|---|---|
| API funcional | Testes com Supertest exercitando diretamente os endpoints Express. |
| Regras de negócio | Validações de horário, dias, intervalos, serviços e agendamentos. |
| Autorização | Verificação de permissões por perfil `ADMIN` e `CLIENT`. |
| Performance | Scripts K6 para smoke, load, stress e spike. |
| Exploratório | Charter e relatório de sessão para descoberta de riscos e defeitos. |

## Padrões usados nos testes

- Um arquivo por rota dentro de `test/api`.
- Descrições dos testes em português.
- Cada cenário em um `it` separado.
- Fixtures em `test/fixtures`.
- Helpers em `test/helpers`.
- Reset do banco em memória antes de cada teste.
- Uso de `supertest` para simular chamadas HTTP reais.
- Uso de `chai` para validar status, payload e regras esperadas.

## Estratégia por rota

| Rota | Foco dos testes | Prioridade |
|---|---|---|
| Auth | Login válido e rejeição de credenciais inválidas. | Alta |
| Services | CRUD, permissão ADMIN, validação de nome, valor e tempo. | Alta |
| Business rules | Horário, dias de funcionamento e intervalos. | Alta |
| Availability | Cálculo de horários livres e bloqueios por regra. | Alta |
| Appointments | Criação, conflitos, limites diários, consulta, cancelamento e exclusão. | Alta |

## Estratégia de performance

| Cenário | Objetivo | Thresholds principais |
|---|---|---|
| Smoke | Confirmar que a jornada principal funciona com carga mínima. | Falha `0`, p95 `< 500ms`. |
| Load | Validar comportamento com carga sustentada moderada. | Falha `< 1%`, p95 `< 800ms`. |
| Stress | Observar limites com aumento progressivo de usuários virtuais. | Falha `< 5%`, p95 `< 1500ms`. |
| Spike | Avaliar reação a pico brusco de usuários. | Falha `< 10%`, p95 `< 2000ms`. |

## Dados e massa de teste

| Tipo | Origem |
|---|---|
| Usuários | `src/data/store.js` |
| Serviços | `src/data/store.js` |
| Regras padrão | `src/data/store.js` |
| Payloads API | `test/fixtures` |
| Payloads performance | `test/performance/fixtures` |

## Relatórios

- Execução simples: `npm test`.
- Relatório HTML: `npm run test:report`.
- Performance: comandos `npm run test:performance:*`.
