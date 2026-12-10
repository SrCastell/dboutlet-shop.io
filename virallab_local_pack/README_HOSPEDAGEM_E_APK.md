# ViralLab Free — Como Rodar Localmente, Hospedar Grátis ou Gerar APK

## 1. Rodar no Computador (100% Local e Offline após carregar)
- **Forma mais simples:** Dê um duplo clique no arquivo `index.html` para abrir no Chrome ou Edge.
- **Com servidor local Python:** Execute `python3 server_local.py` no terminal e acesse `http://localhost:8080`.
- **Dica de velocidade (FFmpeg):** Ao subir seus clipes no Gerador, clique em **"Baixar Script FFmpeg (Ultra-Rápido PC)"** e rode o arquivo `.sh` (Mac/Linux/Git Bash) na pasta dos seus vídeos para gerar todas as 64 combinações em segundos sem re-encodar.

## 2. Hospedar em Servidor Gratuito (Sem Pagar Nada)
Como toda a aplicação roda no navegador do usuário (sem backend pago), você pode publicar de graça em segundos:
1. **GitHub Pages:** Crie um repositório gratuito no GitHub, suba o `index.html` e o `manifest.json`, vá em *Settings → Pages* e ative a branch `main`.
2. **Cloudflare Pages / Netlify Drop / Vercel:** Basta arrastar a pasta `virallab_local_pack` para o painel do Netlify Drop ou Cloudflare Pages para ganhar um link HTTPS gratuito na hora.

## 3. Usar no Celular ou Transformar em APK Android (Grátis)
- **Como App (PWA) direto no celular:** Hospede no GitHub Pages/Netlify (HTTPS), abra o link no Chrome do Android e toque em **"Adicionar à tela inicial" / "Instalar aplicativo"**.
- **Gerar arquivo `.apk` real (sem programar):**
  1. Publique a pasta em um link HTTPS gratuito (GitHub Pages ou Netlify).
  2. Acesse **pwabuilder.com**, cole o seu link e clique em **Package for Stores → Android** para baixar o `.apk` pronto para instalar no celular.
  3. Alternativa offline via Capacitor: `npx @capacitor/cli create` apontando para a pasta com `index.html`, seguido de `npx cap add android` e build no Android Studio.
