# Plano de Teste

## Identificação

| Campo | Valor |
|---|---|
| Projeto | BeautyBook API |
| Produto em teste | API REST para agendamento de serviços de beleza |
| Tipo de teste | API, funcional, validação, autorização, regras de negócio e performance |
| Responsável | Equipe BeautyBook |
| Base documental | Regras de negócio, Swagger, testes automatizados e modelos ISO-29119-3 |

## Objetivo

Garantir que a BeautyBook API permita autenticar usuários, gerenciar serviços, configurar regras de funcionamento, consultar disponibilidade e operar agendamentos respeitando permissões, validações e regras do negócio.

## Escopo

| Dentro do escopo | Fora do escopo neste momento |
|---|---|
| Validação dos endpoints REST implementados. | Persistência em banco real. |
| Regras de negócio de serviço, disponibilidade e agendamento. | Interface gráfica web/mobile. |
| Autorização por perfil `ADMIN` e `CLIENT`. | Integrações externas de pagamento, notificação ou calendário. |
| Relatório HTML de testes de API. | Testes de segurança aprofundados, como pentest. |
| Smoke, carga, stress e spike com K6. | Testes de recuperação de desastre. |

## Itens de teste

| ID | Item | Descrição | Prioridade |
|---|---|---|---|
| IT-01 | Autenticação | Login por username/e-mail e rejeições de credenciais inválidas. | Alta |
| IT-02 | Serviços | CRUD de serviços, permissão ADMIN e validações de campos. | Alta |
| IT-03 | Regras de negócio | Horário, dias de funcionamento e intervalos. | Alta |
| IT-04 | Disponibilidade | Geração de horários livres conforme agenda e regras. | Alta |
| IT-05 | Agendamentos | Criação, consulta, cancelamento e exclusão. | Alta |
| IT-06 | Performance | Jornada principal sob diferentes perfis de carga. | Média |

## Ambiente

| Recurso | Configuração |
|---|---|
| Runtime | Node.js |
| Framework API | Express |
| Banco | Memória |
| Porta padrão | `3000` |
| URL local | `http://localhost:3000` |
| Documentação da API | `http://localhost:3000/api-docs` |
| Relatório HTML | `npm run test:report` |

## Ferramentas

| Ferramenta | Uso |
|---|---|
| Mocha | Runner dos testes automatizados de API. |
| Chai | Asserções dos resultados esperados. |
| Supertest | Chamadas HTTP contra a aplicação Express. |
| Mochawesome | Relatório HTML dos testes de API. |
| K6 | Testes de performance. |
| Swagger UI | Consulta e validação da especificação OpenAPI. |

## Critérios de entrada

- API executando localmente ou importável via `src/app.js`.
- Dependências instaladas com `npm install`.
- Dados iniciais disponíveis no banco em memória.
- Usuários de teste `admin` e `cliente` disponíveis.
- Rotas documentadas e acessíveis.

## Critérios de saída

- Todos os testes de API passando.
- Relatório HTML gerado quando solicitado.
- Cenários críticos de negócio cobertos por testes automatizados.
- Testes de performance estruturados e executáveis.
- Defeitos encontrados registrados com evidências e rastreabilidade.

## Riscos do plano

| Risco | Impacto | Mitigação |
|---|---|---|
| Banco em memória mascara problemas de persistência. | Médio | Registrar limitação e revisar quando houver banco real. |
| Datas dependem do dia atual. | Médio | Helpers calculam datas futuras válidas. |
| Testes de performance criam dados repetidos. | Médio | Usar massa controlada e reiniciar a API entre execuções quando necessário. |
| Wiki do GitHub pode estar desabilitada. | Baixo | Manter páginas em Markdown prontas para publicação. |
