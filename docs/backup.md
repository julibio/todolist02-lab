# Backup e recuperação de desastre (VPS Oracle)

> Princípio: cada peça tem um dono. Código = GitHub. Imagens = GHCR.
> O VPS só é insubstituível em DUAS coisas: os dados do Postgres e o /opt (.env + Caddyfile).
> Backup que mora só dentro do VPS não é backup — tem que sair de lá.

## O que proteger (e o que não precisa)

| Peça | Onde vive | Backup? |
|---|---|---|
| Código-fonte | GitHub (repo + tags) | já garantido |
| Imagens por versão | GHCR (:vX.Y.Z, :sha) | já garantido |
| Definição do deploy (.env com segredos, Caddyfile) | /opt/todolist02 e /opt/caddy | SIM — pequeno e crítico |
| **Dados do Postgres** | volume Docker | **SIM — a joia da coroa** |
| Certificados TLS | volume do Caddy | não (reemite sozinho em ~30 s) |

Regra técnica: NUNCA copiar o diretório do Postgres com o container rodando
(arquivos mudam durante a cópia = backup corrompido). Banco se salva com pg_dump.

## Rotina no VPS (uma única vez)

```bash
ssh -i ~/.ssh/oracle_vps ubuntu@147.15.78.254
mkdir -p ~/backups
crontab -e    # adicionar a linha:
0 3 * * * docker exec todolist02-db pg_dump -U todouser todolist02 | gzip > ~/backups/todolist02-$(date +\%F).sql.gz && ls -t ~/backups/*.gz | tail -n +8 | xargs rm -f
```

- Dump diário às 3h da manhã, comprimido, mantendo os últimos 7
- Conferir depois de um dia: `ls -lh ~/backups/`

## Tirar do VPS (da WSL, periodicamente ou agendado)

```bash
mkdir -p /mnt/c/Claude/backups-vps
scp -i ~/.ssh/oracle_vps ubuntu@147.15.78.254:"~/backups/*.gz" /mnt/c/Claude/backups-vps/
scp -i ~/.ssh/oracle_vps -r ubuntu@147.15.78.254:/opt /mnt/c/Claude/backups-vps/opt-$(date +%F)/
```

- O primeiro traz os dumps do banco; o segundo, /opt inteiro (.env + Caddyfile + composes)
- Frequência sugerida: semanal, ou antes/depois de qualquer mudança de infra

## Recuperação de desastre (VPS perdido → app de volta)

1. **Recriar a VM** — comando de launch da micro (documentado em VPS-Oracle.md);
   anotar o IP novo
2. **Preparar o host** — rodar scripts/setup-vps.sh (Docker, iptables, anti-idle)
   + swap (VPS-Oracle.md) + `sudo docker network create web`
3. **Restaurar o /opt** — copiar de volta o backup:
   `scp -r /mnt/c/Claude/backups-vps/opt-<data>/opt/* ubuntu@IP_NOVO:/tmp/` e mover para /opt
4. **Subir as aplicações** — em /opt/todolist02: `docker compose -f docker-compose.prod.yml up -d`
   (imagens vêm do GHCR na versão do IMAGE_TAG); em /opt/caddy: `docker compose up -d`
5. **Restaurar o banco** (com os containers de pé):
   `gunzip < todolist02-<data>.sql.gz | sudo docker exec -i todolist02-db psql -U todouser todolist02`
6. **Reapontar o mundo** — DuckDNS: atualizar o IP do subdomínio;
   GitHub: atualizar o secret SSH_HOST para o IP novo
7. Smoke test: https://julibio-todo.duckdns.org → login → dados no lugar

Perda máxima com essa rotina: as mudanças desde o último dump (até 24 h).
Aceitável para app de teste; para dados valiosos, aumentar a frequência do cron.
