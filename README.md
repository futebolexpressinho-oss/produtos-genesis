# Produtos Gênesis — Página Pública

Site estático com os 6 empreendimentos da Gênesis em Teresópolis-RJ (Solar do Bosque, Flow Residencial, Nature, Vita Residencial, Vibrant e Solar Bella Vista), com galerias, tabelas de preços, simulador Minha Casa Minha Vida e contato por WhatsApp.

O site é 100% estático: um único `index.html` + a pasta `assets/` com as imagens. Não precisa de build, servidor ou banco de dados.

## Como publicar no GitHub Pages

1. Crie um repositório no GitHub (ex.: `produtos-genesis`).
2. Envie **todo o conteúdo desta pasta** para a raiz do repositório (o `index.html` precisa ficar na raiz):
   - Pela interface web: **Add file → Upload files**, arraste os arquivos e confirme o commit.
   - Ou pelo Git:
     ```bash
     git init
     git add .
     git commit -m "Publicação inicial do site"
     git branch -M main
     git remote add origin https://github.com/SEU-USUARIO/produtos-genesis.git
     git push -u origin main
     ```
3. No repositório, vá em **Settings → Pages**:
   - **Source:** Deploy from a branch
   - **Branch:** `main` · pasta **/ (root)**
   - Clique em **Save**.
4. Em alguns minutos o site estará no ar em `https://SEU-USUARIO.github.io/produtos-genesis/`.

> O arquivo `.nojekyll` já está incluído — ele impede que o GitHub Pages processe o site com Jekyll, garantindo que todos os arquivos sejam servidos como estão.

## Como atualizar o site

1. Substitua o `index.html` e/ou os arquivos da pasta `assets/` pelos novos.
2. Faça commit e push para a branch `main` (ou envie os arquivos pela interface web do GitHub).
3. O GitHub Pages republica automaticamente em 1–2 minutos. Se não atualizar de imediato, force a recarga no navegador (Ctrl+Shift+R).

## Estrutura

```
index.html      → página completa (HTML, CSS e JS embutidos)
assets/clone/   → imagens dos empreendimentos (capas, galerias e plantas)
.nojekyll       → desativa o processamento Jekyll do GitHub Pages
```
