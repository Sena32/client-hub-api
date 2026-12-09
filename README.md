<div align="center">

# Client Hub API

**API REST em Django para cadastro de clientes com autenticação JWT, usada pelo front-end Client Hub.**

![Linguagem](https://img.shields.io/github/languages/top/Sena32/client-hub-api)
![CI](https://github.com/Sena32/client-hub-api/actions/workflows/ci.yml/badge.svg)
![Status](https://img.shields.io/badge/status-estudo-yellow)

[Documentação](docs/) · [Reportar problema](https://github.com/Sena32/client-hub-api/issues)

</div>

## Sobre

API RESTful desenvolvida com Django e Django REST Framework, criada para aprendizado e como desafio técnico. Ela fornece autenticação e gerenciamento de clientes para o front-end [client-hub-app](https://github.com/Sena32/client-hub-app).

## Funcionalidades

- Autenticação JWT (obter, renovar e verificar token) e cadastro de usuário
- CRUD de clientes com endereço
- Documentação interativa da API em `/docs/` (Swagger, gerada com drf-spectacular)
- Painel administrativo do Django
- CORS configurável para o front-end

## Stack

Python 3.11 · Django · Django REST Framework · SimpleJWT · PostgreSQL · drf-spectacular · Docker Compose · GitHub Actions

## Como rodar

Pré-requisito: Docker com Docker Compose.

```bash
cp .env.sample .env
docker-compose up -d
docker-compose exec web python manage.py migrate
```

A API abre em http://localhost:8000 e a documentação em http://localhost:8000/docs/. Variáveis, produção e comandos úteis em [docs/SETUP.md](docs/SETUP.md).

## Testes

Ainda não há testes automatizados (`core/tests.py` e `users/tests.py` estão vazios). Próximo passo: testes `APITestCase` de autenticação e do CRUD de clientes.

## Documentação

- [Arquitetura](docs/ARCHITECTURE.md): endpoints, apps Django, modelo de dados, CI e pontos de atenção
- [Setup](docs/SETUP.md): variáveis de ambiente, Docker, produção e comandos úteis

## O que estudei aqui

- APIs REST com Django REST Framework (serializers e viewsets)
- Autenticação JWT com SimpleJWT
- Documentação OpenAPI gerada a partir do código
- Containerização com Docker Compose e pipeline de CI com lint, testes, build e segurança

## Roadmap

- [x] Autenticação JWT, cadastro de usuário e CRUD de clientes
- [x] Docker Compose para desenvolvimento e produção
- [x] CI com lint, build e verificação de segurança
- [ ] Corrigir o erro 500 em `POST`, `PUT` e `PATCH` de `/clients` (escrita aninhada do endereço no serializer)
- [ ] Associar cada cliente a um dono e filtrar a listagem por `request.user`
- [ ] Testes de autenticação e do CRUD

---
<div align="center">

Feito por <a href="https://github.com/Sena32">Ailton Sena</a>

[![GitHub Badge](https://img.shields.io/badge/Ailton_Sena-000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Sena32/)
[![Linkedin Badge](https://img.shields.io/badge/Ailton_Sena-000?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ailtonsenap/)

</div>
