# 💼 DeiviTech — Freelancer Dev & DevOps

[![Deploy](https://img.shields.io/badge/Deploy-Caddy%20%2B%20Docker-blue.svg)](#deploy-caddy--docker)
[![Stack](https://img.shields.io/badge/Stack-Full%20Stack%20%26%20DevOps-cyan.svg)](#stack)
[![Stack](https://img.shields.io/badge/Status-Online-success.svg)](https://deivisan.github.io/FreelancerDeiviTech/)

## 🌐 Acesso

**GitHub Pages:** https://deivisan.github.io/FreelancerDeiviTech/  
**Hub oficial:** https://deivi.tech

## 🚀 Sobre

Site profissional do Deivison / DeiviTech, focado em **Full-Stack** e **DevOps**, com destaque para Docker, Caddy, Linux, automação e entrega rápida. Integrado ao ecossistema `deivi.tech` e ao portfolio principal.

## 🛠️ Stack

- Frontend: Next.js, React, Tailwind CSS, TypeScript
- Automação: Python, scraping, scripts locais
- DevOps: Docker, Docker Compose, Caddy, CI/CD
- Infra: Linux/Arch, CachyOS, Nginx/Caddy, terminais

## 📦 Projetos

Repositórios públicos com foco em código aberto e deploy limpo:
- Site de serviços e conversão
- Coleção de scripts de automação
- Práticas com containerização
- Portfolio pessoal e hub `deivi.tech`

## 🐳 Deploy / Docker + Caddy

O site pode ser servido estaticamente pelo Pages ou via Docker+Caddy.

### Estrutura

- `Dockerfile` com `caddy:2-alpine`
- `Caddyfile` com `file_server` + `try_files`
- `docker-compose.caddy.yml` com volume ro e rede externa

### Uso rápido

```bash
docker compose -f docker-compose.caddy.yml up -d
```

### Variável de ambiente

`CADDY_HTTP_PORT` define a porta HTTP interna padrão.

## 📞 Contato

- WhatsApp: https://wa.me/5575981231019
- Email: deivilsantana@outlook.com
- GitHub: https://github.com/Deivisan
- LinkedIn: https://linkedin.com/in/deivisonlsantana
- Localização: Feira de Santana, BA

## 📄 Licença

MIT
