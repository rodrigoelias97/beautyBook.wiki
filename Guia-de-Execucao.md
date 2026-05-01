# Guia de Execução

## Instalar dependências

```bash
npm install
```

## Rodar a API

```bash
npm run dev
```

URLs:

- API base: `http://localhost:3000/api`
- Health check: `http://localhost:3000/health`
- Swagger UI: `http://localhost:3000/api-docs`

## Rodar testes de API

```bash
npm test
```

Ou explicitamente:

```bash
npm run test:api
```

## Gerar relatório HTML

```bash
npm run test:report
```

Saída esperada:

- `mochawesome-report/resultado-testes.html`
- `mochawesome-report/resultado-testes.json`

## Rodar testes de performance

A API deve estar rodando antes da execução dos testes K6.

```bash
npm run test:performance:smoke
npm run test:performance:load
npm run test:performance:stress
npm run test:performance:spike
```

## Configuração de performance

| Arquivo | Objetivo |
|---|---|
| `test/performance/config/config.local.json` | URL base padrão. |
| `test/performance/fixtures/post-login.json` | Payload de login. |
| `test/performance/fixtures/post-appointment.json` | Payload base de agendamento. |
| `test/performance/helpers/autenticacao.js` | Obter token. |
| `test/performance/utils/agendamento.js` | Montar payload dinâmico. |
| `test/performance/utils/opcoes.js` | Criar configurações K6. |
| `test/performance/utils/variaveis.js` | Resolver variáveis de ambiente. |

## Checklist antes de uma entrega

- `npm test` executado com sucesso.
- Swagger revisado quando houver alteração de contrato.
- Wiki atualizada quando houver nova regra, rota ou risco.
- Relatório HTML gerado quando solicitado.
- Defeitos encontrados registrados com evidência.
