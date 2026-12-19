# Bíblia em 365 Dias — como publicar o app

Esta pasta já está pronta. Ela contém o app (`index.html`), o ícone, a configuração para instalar na tela inicial do celular (`manifest.webmanifest`) e o arquivo que faz o app funcionar sem internet (`sw.js`). Você não precisa editar nada.

## Opção A: Netlify (a mais simples)

1. Descompacte o arquivo .zip no computador. Vai aparecer a pasta `biblia365`.
2. Abra o site `app.netlify.com/drop` no navegador.
3. Arraste a pasta `biblia365` inteira para a área indicada na página.
4. Aguarde alguns segundos. O site mostrará um endereço parecido com `https://nome-aleatorio.netlify.app`.
5. Crie uma conta gratuita quando o site pedir. Sem conta, o site pode ser apagado depois de algum tempo.
6. (Opcional) Em "Site configuration", procure "Change site name" e troque o nome aleatório por algo como `biblia365`. O endereço vira `https://biblia365.netlify.app`.
7. Abra o endereço no celular e teste.

## Opção B: GitHub Pages (gratuita e estável)

1. Crie uma conta gratuita em `github.com`.
2. Clique em "New repository". Dê o nome `biblia365`, deixe como **Public** e crie.
3. Na página do repositório, clique em "uploading an existing file".
4. Arraste os arquivos que estão DENTRO da pasta `biblia365` (não a pasta em si) e clique em "Commit changes".
5. Vá em "Settings" > "Pages". Em "Build and deployment", escolha "Deploy from a branch", a branch `main` e a pasta `/ (root)`. Clique em "Save".
6. Espere 1 a 2 minutos. O endereço será `https://SEU-USUARIO.github.io/biblia365/`.

As telas desses serviços podem mudar com o tempo. Se algo estiver diferente, procure a opção equivalente.

## Como as pessoas instalam no celular

- **Android (Chrome):** abrir o endereço, tocar nos três pontinhos e escolher "Instalar app" ou "Adicionar à tela inicial".
- **iPhone (Safari):** abrir o endereço no Safari, tocar no botão de compartilhar e escolher "Adicionar à Tela de Início". No iPhone, precisa ser o Safari.

Depois de instalado, o app abre como um aplicativo comum e funciona sem internet.

## Como atualizar o app depois

1. Substitua o arquivo `index.html` pela versão nova.
2. Abra o arquivo `sw.js` e troque `biblia365-v1` por `biblia365-v2` (e assim por diante).
3. Envie os arquivos novamente (Netlify: arraste a pasta de novo no mesmo site; GitHub: faça upload e commit).

As pessoas recebem a atualização quando abrirem o app com internet. Pode ser necessário abri-lo duas vezes.

## Pontos importantes

- **Sem login:** o progresso, as anotações e a tradução escolhida ficam só no celular de cada pessoa. Quem trocar de celular ou limpar os dados do navegador perde o progresso.
- **Créditos:** não remova o texto de créditos do rodapé do app.
- **Direitos autorais:** antes de divulgar, vale confirmar com um advogado a situação das duas traduções e guardar o registro das fontes abaixo.

## Registro das fontes do texto bíblico (consultadas em 19/12/2026)

- **Bíblia Portuguesa Mundial (BPM):** tradução em português do Brasil, listada em domínio público pelo eBible.org. Arquivo usado: `por-bpm.usfx.xml`, do repositório público `seven1m/open-bibles` (GitHub).
- **Almeida Revista e Corrigida, edição de Lisboa, 1911:** listada em domínio público. Arquivo usado: `por-arc1911.usfx.xml`, do mesmo repositório.
- Os devocionais e as perguntas de reflexão foram escritos para este app.
