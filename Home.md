# BeautyBook API - Wiki de Testes

Esta wiki documenta o fluxo funcional e de testes da BeautyBook API. O objetivo é deixar o projeto completo tanto em automação quanto em documentação: escopo, estratégia, riscos, condições de teste, casos de teste, charter exploratório, execução e registro de defeitos.

## Visão geral da API

A BeautyBook API é uma API REST em Express para apoiar o fluxo de um salão de beleza. A aplicação usa banco em memória e expõe endpoints para autenticação, serviços, regras de negócio, disponibilidade e agendamentos.

## Módulos cobertos

| Módulo | Rotas principais | Objetivo |
|---|---|---|
| Autenticação | `POST /api/auth/login` | Validar acesso de usuários `ADMIN` e `CLIENT`. |
| Serviços | `/api/services` | Consultar, cadastrar, editar e excluir serviços do salão. |
| Regras de negócio | `/api/business-rules` | Consultar e configurar horário, dias de funcionamento e intervalos. |
| Disponibilidade | `/api/availability` | Consultar horários disponíveis conforme regras, serviço e agenda. |
| Agendamentos | `/api/appointments` | Criar, listar, consultar, cancelar e excluir agendamentos. |
| Performance | `test/performance` | Validar comportamento sob smoke, carga, stress e pico com K6. |

## Estrutura da documentação

- [Plano de Teste](Plano-de-Teste): escopo, objetivos, ambiente, entradas, saídas e critérios.
- [Estratégia de Teste](Estrategia-de-Teste): abordagem, tipos de teste, ferramentas e execução.
- [Condições de Teste](Condicoes-de-Teste): condições derivadas das regras de negócio e riscos.
- [Casos de Teste](Casos-de-Teste): catálogo dos cenários automatizados por rota.
- [Teste Charter](Teste-Charter): sessões exploratórias orientadas por objetivo.
- [Teste Baseado em Riscos](Teste-Baseado-em-Riscos): riscos, impacto, probabilidade e cobertura.
- [Relatório de Sessão](Relatorio-de-Sessao): modelo de registro das sessões exploratórias.
- [Defeitos](Defeitos): modelo para relato e acompanhamento de defeitos.
- [Guia de Execução](Guia-de-Execucao): comandos para rodar a API, testes de API e testes de performance.

## Estado atual da automação

| Tipo | Ferramenta | Local | Status |
|---|---|---|---|
| Teste de API | Mocha, Chai, Supertest | `test/api` | Automatizado |
| Relatório HTML | Mochawesome | `mochawesome-report` | Configurado |
| Teste de performance | K6 | `test/performance` | Estruturado |
| Documentação Swagger | Swagger UI | `docs/openapi.yaml` | Disponível em `/api-docs` |

## Resultado de referência

Última validação executada localmente:

```bash
npm test
```

Resultado: `72 passing`.
