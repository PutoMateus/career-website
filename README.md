# joaomateus · site pessoal

Site estático de uma página (HTML + CSS + JS, sem build). Ficheiros:

- `index.html`: o site todo
- `og.jpg`: imagem de pré-visualização quando o link é partilhado
- `vercel.json`: configuração da Vercel

## 1. Notion

O Career Portfolio já está publicado em `scarlet-brand-ce2.notion.site`. Os links estão no topo do `<script>` em `index.html`, no objeto `LINKS`.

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

## Línguas (EN · PT · ES)

- Inglês por defeito. O botão de língua fica no topo (ou tecla `L`), e a escolha fica guardada.
- Links diretos: `?lang=pt` e `?lang=es`.
- As traduções estão no objeto `I18N` do `<script>`, com a frase em inglês como chave. Se mudares um texto em inglês, muda também a chave em `I18N.pt` e `I18N.es`; se não, essa frase aparece em inglês nas outras línguas.

## Contacto

"Start a project" e "Email me" abrem uma janela com Gmail, Outlook, app de email, copiar endereço e LinkedIn. Assim funciona mesmo para quem não tem uma app de email configurada.

## Extras

- Modo claro e escuro (botão no topo ou tecla `T`), que lembra a escolha.
- Pesquisa rápida com `/` ou `Ctrl/⌘ + K`.
- Passaporte com 6 carimbos que o visitante ganha ao explorar o site.
