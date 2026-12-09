# Modo Carreira — Batalha de Rima

Jogo web completo estilo RPG sobre carreira em batalhas de rima e freestyle brasileiro, pronto para hospedar no **GitHub Pages** ou instalar como **PWA** no celular e no computador.

## Como publicar no GitHub Pages

1. Crie um repositório no **GitHub** (por exemplo: `batalha-de-rima-carreira`).
2. Envie os arquivos deste projeto (`index.html`, `manifest.json`, `sw.js`, `icon.svg`) para a branch principal (`main`).
3. No GitHub, vá em **Settings > Pages**.
4. Em **Build and deployment > Source**, selecione **Deploy from a branch**, escolha a branch `main` e a pasta `/ (root)`, depois clique em **Save**.
5. Aguarde alguns instantes e acesse o link gerado (`https://seu-usuario.github.io/batalha-de-rima-carreira/`).

## Estrutura do Repositório

- `index.html`: Jogo completo em arquivo único com interface responsiva, simulação diária, sistema de treino, chaves de torneio, 7 atributos e progresso salvo no `localStorage`.
- `manifest.json`: Manifesto PWA para permitir adicionar o atalho à tela inicial do celular/PC.
- `sw.js`: Service worker básico para suporte offline dos arquivos estáticos.
- `icon.svg`: Ícone do aplicativo.
