# Arquitetura: Client Hub API

## Visão geral

Projeto Django com dois apps: `users` (cadastro e autenticação JWT) e `core` (clientes e endereços). As rotas usam viewsets do Django REST Framework, e a documentação OpenAPI é gerada a partir do código pelo drf-spectacular.

```mermaid
flowchart LR
    Front[client-hub-app] -->|JWT| API[Django + DRF<br/>main/urls.py]
    API --> Users[app users<br/>token, register]
    API --> Core[app core<br/>ClientViewSet]
    API --> Docs[drf-spectacular<br/>/docs, /api/schema, /api/redoc]
    Users --> DB[(PostgreSQL)]
    Core --> DB
```

## Endpoints

| Método | Endpoint | Descrição |
|---|---|---|
| `POST` | `/token/` | Obtém os tokens JWT de acesso e de renovação |
| `POST` | `/token/refresh` | Renova o token JWT |
| `POST` | `/token/verify` | Verifica a validade do token JWT |
| `POST` | `/register/` | Cadastra um novo usuário |
| `GET` | `/clients/` | Lista todos os clientes |
| `POST` | `/clients/` | Cria um cliente |
| `GET` | `/clients/{id}/` | Busca um cliente |
| `PUT` | `/clients/{id}/` | Atualiza um cliente |
| `DELETE` | `/clients/{id}/` | Exclui um cliente |

Documentação: `/docs/` (Swagger UI), `/api/schema/` (OpenAPI) e `/api/redoc/` (ReDoc). Há também uma coleção do Postman em `postman.json`. As regras de cada módulo para o agente de IA estão em `core/cursor.md` e `users/cursor.md`.

## Módulos

| Módulo | Responsabilidade | Pasta |
|---|---|---|
| main | Configuração do projeto (`settings.py`) e rotas (`urls.py`) | `main/` |
| users | Serializers e viewsets de cadastro e de token | `users/api/` |
| core | Modelos `Client` e `Address`, serializers e viewset de clientes | `core/` |

## Modelo de dados

```mermaid
erDiagram
    ADDRESS ||--o{ CLIENT : "address"
    CLIENT {
        UUID id
        string name
        string phone
        date create_at
    }
    ADDRESS {
        UUID id
        string address
        int number
        string city
        string state
        string country
        int zipCode
        date create_at
    }
```

## CI

O workflow `.github/workflows/ci.yml` roda a cada push, com Python 3.11, os jobs `lint` (flake8 e black), `test`, `build` (imagem Docker) e `security`.

## Pontos de atenção

- `POST`, `PUT` e `PATCH` em `/clients` retornam erro 500: o serializer não trata a escrita aninhada do endereço.
- Não há isolamento de dados: todo usuário autenticado vê e altera todos os clientes.
- Não há testes, então o job `test` do CI não valida comportamento.
- O `Dockerfile` roda `manage.py runserver`; em produção o ideal é o `gunicorn`, que já está nas dependências.
