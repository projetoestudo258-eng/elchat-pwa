ELCHAT PWA — INSTRUÇÕES

FICHEIROS
- index.html.txt: página principal que abre a aplicação Apps Script.
- manifest.json.txt: configuração de instalação da PWA.
- sw.js.txt: cache apenas dos ficheiros estáticos deste repositório.
- icon.svg.txt: ícone da aplicação.

PASSO 1 — PREPARAR OS NOMES
Depois de descarregar, renomeie os ficheiros retirando apenas o sufixo final ".txt":
- index.html.txt -> index.html
- manifest.json.txt -> manifest.json
- sw.js.txt -> sw.js
- icon.svg.txt -> icon.svg

PASSO 2 — ENVIAR PARA O GITHUB
1. Abra https://github.com/projetoestudo258-eng/elchat-pwa
2. Clique em "Add file" e depois "Upload files".
3. Arraste os quatro ficheiros já renomeados para a página.
4. No fim da página, clique em "Commit changes".

Os quatro ficheiros devem ficar na raiz do repositório, ao mesmo nível do README.md.

PASSO 3 — ATIVAR GITHUB PAGES
1. No repositório, abra Settings.
2. No menu lateral, clique em Pages.
3. Em "Build and deployment", escolha "Deploy from a branch".
4. Em Branch, escolha "main" e pasta "/ (root)".
5. Clique em Save.
6. Aguarde a publicação. O endereço esperado será:
   https://projetoestudo258-eng.github.io/elchat-pwa/

PASSO 4 — TESTAR
Abra o endereço publicado no telemóvel. No menu do navegador escolha "Adicionar ao ecrã inicial" ou "Instalar aplicação", conforme o navegador.

IMPORTANTE — SEGURANÇA E LIMITAÇÕES
- Não coloque a chave Gemini, dados financeiros, palavras-passe ou tokens no GitHub.
- O iframe abre o Google Apps Script. A privacidade e o acesso continuam dependentes das permissões configuradas na implementação Apps Script.
- O ELCHAT precisa de internet para consultar/guardar dados e usar o Gemini. O cache da PWA guarda apenas o invólucro estático; não guarda conversas nem dados financeiros.
- Para permitir que a página GitHub incorpore a aplicação, o doGet() do Apps Script deve permitir iframe com:
  .setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL)
  Só altere isso se ainda não estiver presente no seu Codigo.gs.
