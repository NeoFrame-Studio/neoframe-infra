# NeoFrame Infra

Repositório de infraestrutura do ecossistema NeoFrame.

Responsável por:

- Docker Compose
- versionamento de deploy
- variáveis de ambiente
- serviços externos
- orquestração local/prod

## Serviços

- Backend Spring Boot
- Frontend React
- PostgreSQL
- RabbitMQ
- MinIO

---

## Rodando ambiente completo

```bash
docker compose up -d
````

---

## Parar ambiente

```bash
docker compose down
```

---

## Atualizar versão backend/frontend

Editar:

```yaml
image: seuusuario/neoframe-backend:1.0.0
image: seuusuario/neoframe-frontend:1.0.0
```

---

## Estrutura

```text
docker-compose.yml
.env
nginx/
volumes/
scripts/
```

---

## Roadmap

* CI/CD deploy automático
* observabilidade
* logs centralizados
* nginx reverse proxy
* HTTPS
* staging / production environments

---

## Author

NeoFrame Project