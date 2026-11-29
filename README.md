# joaomateus · site pessoal

Site estático de uma página (HTML + CSS + JS, sem build). Ficheiros:

- `index.html`: o site todo
- `og.jpg`: imagem de pré-visualização quando o link é partilhado
- `vercel.json`: configuração da Vercel

## 1. Tornar o Notion público (antes de publicar)

1. No Notion, abre a página **Career Portfolio** → **Share** → **Publish** → **Publish to web**.
2. As subpáginas (LUGGit, Siemens, etc.) ficam públicas automaticamente.
3. Copia o link `...notion.site/...` de cada página e cola-os no topo do `<script>` em `index.html`, no objeto `LINKS`:

```js
const LINKS={
  cv:"https://drive.google.com/file/d/13EbSVa8EOM21NI8witerwqTQB7NJxIqS/view",
  linkedin:"https://www.linkedin.com/in/joaosmateus01/",
  notion:"https://<o-teu>.notion.site/Career-Portfolio-...",
  luggit:"https://<o-teu>.notion.site/LUGGit-...",
  siemens:"https://<o-teu>.notion.site/Siemens-..."
};
```

(Os links `notion.so/<id>` que lá estão também funcionam quando a página estiver publicada, mas os `notion.site` ficam mais bonitos.)

## 2. Publicar na Vercel

**Opção A: arrastar e largar (mais rápido)**
1. Cria conta em vercel.com (podes entrar com o GitHub).
2. Add New → Project → faz upload desta pasta. Framework: **Other**. Sem build command.

**Opção B: GitHub (atualizações automáticas)**
1. Cria um repositório (ex.: `joaomateus-site`) e faz upload destes ficheiros.
2. Na Vercel: Add New → Project → Import do repositório → Deploy.
3. Cada alteração que fizeres no GitHub publica sozinha.

**Opção C: terminal**
```bash
npm i -g vercel
cd pasta-do-site
vercel --prod
```

## 3. Domínio (opcional)

Na Vercel: Project → Settings → Domains. Podes usar o `*.vercel.app` gratuito ou ligar um domínio teu (ex.: `joaomateus.pt`).

## Editar conteúdo

Os textos estão em listas no fim do `index.html`: `LV` (níveis e painel de partidas), `CF` (case files), `INV` (skills), `LG` (línguas), `AC` (achievements) e `STAMPS` (carimbos do passaporte). Basta editar o texto no GitHub: a Vercel publica sozinha.

## Extras

- Modo claro e escuro (botão no topo ou tecla `T`), que lembra a escolha.
- Pesquisa rápida com `/` ou `Ctrl/⌘ + K`.
- Dois mini-jogos: *Dispatch rush* (teclas 1, 2, 3) e *Kaizen race*.
- Passaporte com 8 carimbos que o visitante ganha ao explorar o site.
