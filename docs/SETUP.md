# Setup: Client Hub API

## Pré-requisitos

| Ferramenta | Versão | Como verificar |
|---|---|---|
| Docker | com Docker Compose | `docker-compose --version` |
| Python | 3.11 (só para rodar fora do Docker) | `python3 --version` |

## Variáveis de ambiente

Copie `.env.sample` para `.env`. As principais:

| Variável | Obrigatória | Descrição | Exemplo |
|---|---|---|---|
| `SECRET_KEY` | sim | Chave do Django; gere uma nova para produção | `<gerada>` |
| `DEBUG` | sim | Modo de depuração (`False` em produção) | `True` |
| `ALLOWED_HOSTS` | sim | Hosts aceitos | `localhost,127.0.0.1` |
| `DB_ENGINE` | sim | Backend do banco | `django.db.backends.postgresql` |
| `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT` | sim | Conexão com o PostgreSQL | `db`, `postgres`, `<senha>`, `127.0.0.1`, `5432` |
| `CORS_ORIGIN_ALLOW_ALL` | não | Libera todas as origens (`False` em produção) | `True` |
| `CORS_ALLOWED_ORIGINS` | não | Origens permitidas quando a liberação geral está desligada | `http://localhost:3000` |
| `SITE_ID` | não | ID do site (django-allauth) | `1` |
| `JWT_ACCESS_TOKEN_LIFETIME_MINUTES` | não | Validade do token de acesso | `60` |
| `JWT_REFRESH_TOKEN_LIFETIME_DAYS` | não | Validade do token de renovação | `1` |
| `LANGUAGE_CODE`, `TIME_ZONE` | não | Idioma e fuso horário | `pt-br`, `America/Sao_Paulo` |

O `.env.sample` traz também as demais opções do SimpleJWT (`JWT_ALGORITHM`, `JWT_AUTH_HEADER_TYPES` e outras) e `ACCOUNT_EMAIL_REQUIRED`.

Para gerar uma `SECRET_KEY`:

```bash
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

## Rodando com Docker Compose

```bash
git clone https://github.com/Sena32/client-hub-api.git
cd client-hub-api
cp .env.sample .env
docker-compose up -d
docker-compose exec web python manage.py migrate
docker-compose exec web python manage.py createsuperuser   # opcional
```

| O quê | Endereço |
|---|---|
| API | http://localhost:8000 |
| Swagger | http://localhost:8000/docs/ |
| Admin | http://localhost:8000/admin |
| PostgreSQL | localhost:5432 |

## Comandos úteis

```bash
docker-compose down                 # parar os containers
docker-compose down -v              # parar e apagar os volumes (apaga o banco)
docker-compose logs -f web          # logs da API
docker-compose logs -f db           # logs do banco
docker-compose exec web python manage.py <comando>
docker-compose build --no-cache     # reconstruir as imagens
docker-compose exec web sh          # shell no container
```

## Produção

```bash
cp .env.sample .env.production      # edite com os valores de produção
docker-compose -f docker-compose.prod.yml up -d
```

Antes de publicar:
- gere uma nova `SECRET_KEY`;
- use `DEBUG=False`;
- configure `ALLOWED_HOSTS` com o seu domínio e `CORS_ALLOWED_ORIGINS` com o front-end;
- use senhas fortes no banco e configure backups do PostgreSQL.

## Problemas comuns

| Sintoma | Solução |
|---|---|
| Erro de conexão com o banco ao subir | Aguarde o container `db` ficar pronto e rode o `migrate` de novo. |
| Erro 500 ao criar ou editar cliente | Bug conhecido na escrita aninhada do endereço (veja o roadmap no README). |
| O front-end recebe erro de CORS | Ajuste `CORS_ALLOWED_ORIGINS` ou `CORS_ORIGIN_ALLOW_ALL` no `.env`. |
