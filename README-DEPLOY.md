# MECA AI — publicar com Git (Cloudflare Pages ou GitHub Pages)

## O que está nesta pasta
| Ficheiro | Para quê |
|---|---|
| `index.html` | A aplicação MECA v4 (imagens e vídeo já embutidos) |
| `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png` | Tornam a app instalável e abrível sem rede (a app regista o `sw.js` sozinha em https) |
| `_headers` | Cabeçalhos do Cloudflare Pages (permite Web Serial/microfone; sem cache para `index.html` e `sw.js`) |
| `.nojekyll` | Para o GitHub Pages não processar a pasta |
| `supabase/functions/dynamic-worker/index.ts` | O "cérebro" (Edge Function). NÃO é publicado pelo Pages: continua a ser publicado no Supabase |
| `.gitignore` | Evita enviar segredos (`.env`) |

## 1. Pôr no Git
```bash
cd meca-hosting
git init
git add .
git commit -m "MECA AI v4"
git branch -M main
git remote add origin https://github.com/O_TEU_UTILIZADOR/meca-ai.git
git push -u origin main
```

## 2A. Cloudflare Pages
1. Cloudflare → Workers & Pages → Create → Pages → Connect to Git → escolhe o repositório.
2. Framework preset: None. Build command: (vazio). Build output directory: `/` (ou `.`).
3. Save and Deploy. O endereço fica `https://NOME.pages.dev`.

## 2B. GitHub Pages (alternativa)
Repositório → Settings → Pages → Source: Deploy from a branch → `main` / `/ (root)` → Save.
O endereço fica `https://UTILIZADOR.github.io/REPOSITORIO/`.

## 3. Ligar ao Supabase (obrigatório, senão o login/IA falham)
1. Supabase → Authentication → URL Configuration: põe o teu endereço do Pages em **Site URL** e em **Redirect URLs**.
2. (Recomendado) Edge Functions → Secrets: `ALLOWED_ORIGINS` = `https://NOME.pages.dev` (vários separados por vírgula, incluindo domínio próprio). Sem este segredo a função aceita qualquer origem.
3. Se mudaste o `index.ts`, publica de novo a função `dynamic-worker`.

## 4. Actualizações
Altera os ficheiros, muda `VERSION` em `sw.js` (ex.: `meca-v4-2`), e faz `git add . && git commit -m "..." && git push`. O Pages publica sozinho; a app recarrega uma vez ao detectar a versão nova.

## Notas
- O `index.html` só contém a chave pública (publishable) do Supabase, o que é normal. NUNCA ponhas `GEMINI_API_KEY` nem ficheiros `.env` no Git: ficam só nos Secrets do Supabase.
- Web Serial (placa Arduino) só funciona em https, no Chrome/Edge do computador. O Pages já dá https.
- Verificado: servidor local, service worker activo, manifest e ícones sem 404, app reabre offline, 20 ferramentas do agente carregadas. Não foi testado no teu domínio real.
