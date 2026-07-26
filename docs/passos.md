Fazendo um versionamento, seguindo o padrão SemVer no projeto todolist02.
Trocar nome na aba web: seria alterar "To Do List v2" no index.html (decidi não fazer)
Trocar nome no conteúdo web: troquei 2x "To Do List v2" por "To Do List v2 (SemVer)", no App.jsx
Trocar nome no PWA: troquei o "To Do List v2" por "To Do List v2 (SemVer)", no vite.config.js
Alterar a versão nos arquivos packge.json do backend e do frontend para 0.1.2

Vamos gerar a o controle de versão da 0.1.1 para a 0.1.2 da minha máquina até o servidor, passo a passo.

0. Alteras os arquivos no projeto  
- a metodologia CI/CD implica em testes automatizados
- nesse projeto, o ci.yml só builda

1. Conferir as mudanças  
cd /mnt/c/Projetos/00-claudecode-todolist02+CI-CD  
git status  
git diff --stat  

2. Alinhar o "version" nos package.json (exemplo: → "0.2.0")
- no arquivo package.json do frontend  ← FONTE da versão exibida no app e no PWA (build injeta __APP_VERSION__)
- no arquivo package.json do backend   ← só documental (nada o lê no pipeline)
- deve SEMPRE casar com a tag que será criada no passo 6 (v0.2.0 ↔ tag v0.2.0)

3. Testar localmente (obrigatório enquanto não há testes automatizados)
- no windows, em c:\Projetos\00-claudecode-todolist02+CI-CD\, rodar:  
  wsl --cd c:\Projetos\00-claudecode-todolist02+CI-CD\ docker compose up -d --build
- ou, do wsl, em /mnt/c/Projetos/00-claudecode-todolist02+CI-CD, rodar:  
  docker compose up -d --build  
  (--build é essencial: sem ele o compose reaproveita a imagem velha e você testa a versão anterior sem perceber)  
- abrir http://localhost:5174  
- checklist (do VERSIONING.md):  
  - registro de usuário novo funciona
  - login com credencial correta entra; com senha errada é recusado
  - criar/editar/concluir/excluir tarefa
  - filtros por categoria e por tag
  - docker compose restart → dados continuam (persistência)
  - o que a versão MUDOU se comporta como descrito
    (na v0.2.0: título e nome do PWA mostram a versão do package.json
     automaticamente — conferir "v0.2.0" nas telas de login e principal)
- derrubar ao final:  
  docker compose down   (ou via wsl --cd ..., como acima)  


4. Embarcar (stage), gravar no repositório local (commit) e enviar ao remoto (push)  
git add .  
git commit -m "tipo: descrição do que mudou"  
git push  
- Mensagem segue Conventional Commits (ver docs/commits.md):  
  feat (funcionalidade), fix (correção), chore/docs/ci/build...  
  Exemplos reais deste projeto:  
    v0.1.2 → "chore: título com identificação SemVer (App.jsx e manifest PWA)"  
    v0.2.0 → "feat: rede web + versão dinâmica do package.json — habilita HTTPS/PWA"  
- O push dispara SÓ o CI (validação de build na main) — o deploy fica para a tag, no passo 6. Código integrado ≠ versão publicada.

5. Infra nova no VPS (SÓ quando a versão exigir — caso da v0.2.0)
- Regra geral: infra que vive fora do repositório entra ANTES da tag,
  porque o deploy depende dela (ex.: a rede "web" precisa existir
  para o compose subir)
- Conferir DNS: nslookup julibio-todo.duckdns.org → deve responder 147.15.78.254
- Criar a rede compartilhada e o Caddy central (uma única vez):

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

- O que isso cria no VPS: a rede docker "web" + /opt/caddy com dois arquivos
  (Caddyfile = roteamento do domínio; docker-compose.yml = container do Caddy)
- IMPORTANTE: o Caddy ainda NÃO sobe aqui — a porta 80 está ocupada pelo
  frontend antigo; ele sobe no passo 7, após o deploy


6. A versão nasce aqui:
git tag v0.2.0
git push origin v0.2.0
- A primeira linha rotula o commit atual (local); a segunda publica só essa
  tag no GitHub — e é ela que acorda o workflow Deploy: build das duas
  imagens → GHCR (:vX.Y.Z, :sha e :latest) → SSH no VPS → compose pull && up -d
- Acompanhar: gh run watch (se "no in progress runs", já terminou:
  conferir com gh run list --limit 4)

7. Pós-deploy da v0.2.0 (uma única vez): subir o Caddy
ssh -i ~/.ssh/oracle_vps ubuntu@147.15.78.254 "cd /opt/caddy && sudo docker compose up -d"
- Só APÓS o deploy verde (antes, o frontend antigo ainda ocupa a porta 80)

8. Smoke test em produção (checklist do VERSIONING.md)
- https://julibio-todo.duckdns.org (1º acesso ~30 s: emissão do certificado)
- Cadeado válido; título mostra a versão (v0.2.0 — automático desde que
  o package.json alimenta app e PWA); login; tarefa criada persiste
- PWA: ícone de instalar na barra do Chrome (o objetivo da v0.2.0!)
- Falhou? Rollback: IMAGE_TAG no /opt/todolist02/.env + compose pull/up

9. Registrar a release (vitrine/changelog)
gh release create vX.Y.Z --notes "o que mudou"

10. Trilha de auditoria do versionamento

O mesmo fato — "uma versão foi publicada" — visto por quatro ângulos:

- `gh run list --limit 10` → **quando** cada versão foi ao ar (e se o processo passou);
- `git tag` → **qual código** cada versão contém;
- `gh release list` → **o que mudou** (changelog humano);
- GHCR → **o artefato executável** de cada uma, pronto para pull.

As linhas `CI` intercaladas na lista de runs mostram a outra metade do fluxo:
pushes na main validados sem gerar release — a separação limpa entre
"integrar código" e "publicar versão". (E um X ocasional, como o da v0.1.0,
também é auditoria: registro de um deploy que não aconteceu.)

Completando o mapa — cada vista com seu endereço no site e o comando equivalente:

| Vista | No navegador | No terminal |
|---|---|---|
| **Quando foi ao ar** (runs) | `github.com/julibio/todolist02/actions` | `gh run list --limit 10` |
| **Qual código** (tags) | `github.com/julibio/todolist02/tags` | `git tag` (local) · `git ls-remote --tags origin` (remoto) |
| **O que mudou** (releases) | `github.com/julibio/todolist02/releases` | `gh release list` · `gh release view vX.Y.Z` |
| **Artefato executável** (GHCR) | `github.com/julibio?tab=packages` (→ `todolist02-backend`/`-frontend`) | `docker pull ghcr.io/julibio/todolist02-backend:vX.Y.Z` |

E três de bônus que amarram as pontas:

| Vista | No navegador | No terminal |
|---|---|---|
| **O que roda em produção** | `https://julibio-todo.duckdns.org` (título mostra a versão) | `ssh -i ~/.ssh/oracle_vps ubuntu@147.15.78.254 "grep IMAGE_TAG /opt/todolist02/.env && sudo docker ps --format '{{.Names}}: {{.Image}}'"` |
| **Código de uma versão específica** | `github.com/julibio/todolist02/tree/vX.Y.Z` | `git checkout vX.Y.Z` (e `git checkout main` para voltar) |
| **Rollback em produção** | — | editar IMAGE_TAG no /opt/todolist02/.env → `docker compose -f docker-compose.prod.yml pull && up -d` |

Com essas vistas, você responde qualquer pergunta de versionamento do projeto:
o que existe, quando subiu, o que mudou, onde está o binário, o que está no ar
e como era o código em qualquer ponto da história.