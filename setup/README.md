# How I run n8n locally

All projects run on a self-hosted n8n in Docker.

```bash
docker compose up -d      # then open http://localhost:5678
```

- `n8n_data` volume keeps workflows and credentials when the container is recreated.
- Telegram triggers, Google OAuth callbacks and Chat Trigger webhooks need a public HTTPS URL. I used a **Cloudflare quick tunnel** (`cloudflared tunnel --url http://localhost:5678`) and set `WEBHOOK_URL` on the n8n container to the tunnel address.
- RAG projects use a separate **pgvector** container (`pgvector/pgvector:pg16`); n8n reaches it at `host.docker.internal`.

```bash
docker run -d --name pgvector -p 5434:5432 \
  -e POSTGRES_USER=n8n -e POSTGRES_PASSWORD=change-me -e POSTGRES_DB=rag \
  pgvector/pgvector:pg16
```
