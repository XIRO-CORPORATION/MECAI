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

## Supabase "congelado" (projecto pausado)
O plano gratuito pausa o projecto após cerca de 1 semana sem actividade. Para o reactivar: Supabase → o teu projecto → botão **Restore project** → espera alguns minutos. Depois confirma que a função `dynamic-worker` e os Secrets continuam lá.
Para não voltar a acontecer, este repositório inclui `.github/workflows/supabase-keepalive.yml`: faz uma leitura leve de 3 em 3 dias. No GitHub, abre o separador **Actions** e activa os workflows se pedir. (O GitHub desliga tarefas agendadas se o repositório ficar 60 dias sem alterações: faz um commit pequeno de vez em quando.)

## Actualização v4.3 — parceiro «pro max» + Laboratório TFC
1. **GitHub:** substitui `index.html` e `sw.js` pelos novos e faz commit (o Cloudflare publica sozinho).
2. **Supabase:** cola o novo `supabase/functions/dynamic-worker/index.ts` no editor da função `dynamic-worker` e faz **Deploy**. Sem isto a MECA não usa as ferramentas novas.
3. Novidades: abrir uma conversa no histórico já a mostra (bug corrigido); botão ↻ no chat retoma o que ficou a meio; a MECA dá opinião, procura no histórico e conclui ideias; **Ferramentas → 🎓 Laboratório TFC** (ideias de mecatrónica pura, avaliação, estrutura, plano e bibliografia só com obras reais).
4. Opcional: no Supabase → Secrets, define `GEMINI_MODEL_DEEP` para o modelo mais forte disponível na tua conta Gemini.
