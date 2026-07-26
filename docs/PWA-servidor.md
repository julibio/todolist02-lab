# PWA no servidor (precisa domínio + HTTPS)

> Desenho final: **Caddy central** em /opt/caddy (infra do VPS, fora do repositório)
> + rede Docker compartilhada **web**. O domínio fica no Caddyfile do servidor —
> NÃO existe variável DOMAIN no .env do app (isso era do desenho antigo, descartado).

## Resumo

### DuckDNS (subdomínio gratuito)
- Entrei com a conta GitHub em www.duckdns.org
- Criei o subdomínio gratuito: julibio-todo.duckdns.org
- Apontei o "current ip" para o IP DO VPS: 147.15.78.254
  (atenção: o site preenche com o IP de quem acessa — trocar manualmente!)
- Conferência: `nslookup julibio-todo.duckdns.org` deve responder 147.15.78.254
- A URL https://julibio-todo.duckdns.org só funcionará após o deploy v0.2.0
  + Caddy no ar (ele emite o certificado no primeiro acesso)

### Redes Docker (explícitas nos composes)
- todolist02_dev — interna do ambiente local (db, backend, frontend se falam por hostname)
- todolist02_internal — interna de produção no VPS (mesmo papel)
- web — compartilhada do VPS, criada à mão (sudo docker network create web);
  só o frontend do todolist entra; é onde o Caddy encontra os apps
- Regra: banco e backend NUNCA entram na web — só o container de borda de cada app
- Ver na prática: sudo docker network ls | sudo docker network inspect web

### Caddy (proxy reverso com HTTPS automático)
- Roda SÓ no VPS, como infraestrutura central: /opt/caddy (compose próprio, fora do repositório)
- É o único dono das portas 80/443; encaminha cada domínio para o container certo (rede "web")
- Emite e renova sozinho os certificados Let's Encrypt — zero manutenção
- Fluxo: internet → Caddy (443, TLS) → nginx do frontend → /api → backend → Postgres
- Cada app do repositório NÃO publica porta; apenas entra na rede "web"
- Primeiro acesso ao domínio demora ~30 s (emissão do certificado); depois é instantâneo
- Local (dev): Caddy não existe — localhost já é contexto seguro para o PWA

### Mudanças no repositório (v0.2.0)
- docker-compose.prod.yml — frontend sem "ports", nas redes default (todolist02_internal) + web (external)
- docker-compose.yml (dev) — rede default nomeada todolist02_dev (só transparência)
- .env.example — nota: domínio/HTTPS é responsabilidade do /opt/caddy
- frontend — versão dinâmica: vite.config.js injeta __APP_VERSION__ do package.json;
  App.jsx e manifest PWA exibem "To Do List v<versão>" automaticamente
- Nenhuma linha de lógica de app alterada

## Execução (a ordem importa — porta 80 e rede)

**1. DuckDNS**: subdomínio criado e apontando para 147.15.78.254 (ver Resumo).

**2. Infra central no VPS** (uma única vez — rede + Caddy AINDA PARADO):

```bash
ssh -i ~/.ssh/oracle_vps ubuntu@147.15.78.254 'sudo docker network create web; sudo mkdir -p /opt/caddy && sudo chown ubuntu:ubuntu /opt/caddy
cat > /opt/caddy/Caddyfile <<EOF
julibio-todo.duckdns.org {
    reverse_proxy todolist02-frontend:80
}
EOF
cat > /opt/caddy/docker-compose.yml <<EOF
services:
  caddy:
    image: caddy:2-alpine
    container_name: caddy
    restart: unless-stopped
    ports: ["80:80", "443:443"]
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data
      - caddy_config:/config
    networks: [web]
volumes:
  caddy_data:
  caddy_config:
networks:
  web:
    external: true
EOF'
```

**3. Release v0.2.0** (deploy libera a porta 80 e põe o frontend na rede web) —
seguir docs/passos.md: commit → push → tag v0.2.0 → push da tag → gh run watch.

**4. Subir o Caddy** (SÓ depois do deploy verde — antes, o frontend antigo ainda ocupa a 80):

```bash
ssh -i ~/.ssh/oracle_vps ubuntu@147.15.78.254 "cd /opt/caddy && sudo docker compose up -d"
```

**5. Teste**: https://julibio-todo.duckdns.org (~30 s no 1º acesso) → cadeado válido →
título "To Do List v0.2.0" → ícone de INSTALAR na barra do Chrome = PWA funcionando.

## Daqui em diante: app novo no VPS

1. Compose do app entra na rede `web` (sem publicar portas) — só o container de borda
2. +3 linhas no /opt/caddy/Caddyfile: `novoapp.duckdns.org { reverse_proxy container:porta }`
3. `sudo docker exec caddy caddy reload --config /etc/caddy/Caddyfile`

Notas de capacidade: DuckDNS dá até 5 subdomínios grátis; o limite real é a RAM
(1 GB + 2 GB swap) — apps Alpine pequenos cabem vários; compartilhar um Postgres
entre apps de teste economiza ~80 MB por app.
