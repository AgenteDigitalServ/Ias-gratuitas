# IAs gratuitas do dia — página de links da bio (@agentedigitalserv)

Página mobile-first tipo link-in-bio com as 4 IAs gratuitas do dia
(Produtividade, Vídeos, Design e Vibe coding), cada botão com o limite
do gratuito e link original abrindo em nova aba.

## Arquivos do pacote
- `index.html` — a página (pronta para GitHub Pages)
- `avatar.jpg` — avatar Agente Digital usado no topo
- `README.md` — este arquivo

## Como publicar (GitHub Pages)
Destino recomendado: GitHub Pages, porque os links externos não abrem
na hospedagem do Muse (bloqueio CSP) e ainda não existe repositório
principal `agentedigitalserv.github.io`.

Passo manual de AGENTE (uma vez só):
1. No GitHub, criar um repositório público novo, ex.: `ias-gratuitas`
   (nome a confirmar; a URL final será
   `https://agentedigitalserv.github.io/<nome-do-repo>/`).
2. Autorizar o acesso de escrita para Muse enviar os arquivos
   (deploy key com "Allow write access", como no APP GECOR),
   ou subir `index.html` + `avatar.jpg` pela interface do GitHub.
3. Em Settings → Pages: Branch `main`, pasta `/ (root)`, Save.
4. Conferir a URL pública e só então colocar o link na bio do Instagram.

Nenhuma URL final é prometida antes do repositório existir.

## Como atualizar todo dia
No `index.html`, editar o objeto `EDICAO` (JS no topo do script):
trocar a data e os 4 itens (nome, tema, descrição, limite do gratuito e URL)
a partir do boletim de IAs gratuitas do dia, e republicar (push).
Manter: link original de cada ferramenta e limite do gratuito dito
na página, sem prometer "grátis para sempre".
