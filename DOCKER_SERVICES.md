# 📋 Docker / Caddy — Serviços

Objetivo: servir o site com Caddy, com opção estática para GitHub Pages.

## Comandos

```bash
# Subir
docker compose -f docker-compose.caddy.yml up -d

# Parar
docker compose -f docker-compose.caddy.yml down
```

## Observações

- Volume `./dist` deve conter o site compilado/estático.
- Rede `caddy_web` deve existir ou ser substituída pela rede do seu orquestrador.
- `reverse_proxy @api` é exemplo; desative se não houver API.
