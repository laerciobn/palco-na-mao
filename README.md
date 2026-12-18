# Palco na Mão — publicar no GitHub Pages

Este kit é a versão web completa e vazia do **Palco na Mão**. Cada usuário preenche os próprios dados, que ficam somente no navegador do aparelho dele. Não há usuário, senha nem banco de dados do criador.

Criado por **Laércio Nascimento** · Suporte no WhatsApp: **86 9 9998 9999**

## O que já vem pronto

- Agenda semanal/mensal e imagem da agenda com foto/logo e nome do grupo
- Financeiro por ano, saldo, relatórios por mês, pessoa da equipe e contratante
- Músicos fixos/freelance e Staff/Roadie, com marcação de quem tocou/trabalhou e cachê por festa
- Orçamentos com etiqueta de contrato fechado
- Contrato editável em PDF, com logomarca no cabeçalho/rodapé, marca d’água e opção de som por conta do contratado ou do contratante
- Recibo profissional em PDF, com valor por extenso, logomarca e marca d’água
- Despesas por categoria: gasolina, lanche, cordas, peles, som, transporte, hospedagem e outras
- Backup e restauração dos dados
- Nome e logo próprios ao adicionar à tela inicial (PWA)

## Passo a passo simples

### 1. Criar a conta no GitHub

1. Abra **https://github.com/signup** no navegador.
2. Informe seu e-mail, crie uma senha e escolha um nome de usuário.
   - Esse nome entra no link final. Exemplo: se o usuário for `laercio-nascimento`, o link será `https://laercio-nascimento.github.io/palco-na-mao/`.
3. Confirme o código enviado para o e-mail e termine o cadastro gratuito.

> Nunca passe sua senha do GitHub para ninguém.

### 2. Criar o repositório

1. Entre no GitHub e toque/clique no **+** no canto superior, depois em **New repository**.
2. Em **Repository name**, escreva exatamente: `palco-na-mao`
3. Marque **Public**.
4. Não marque nenhuma opção de arquivo inicial.
5. Clique em **Create repository**.

### 3. Subir os arquivos deste kit

1. Descompacte o arquivo `palco-na-mao-github-pages.zip` no computador ou celular.
2. No repositório `palco-na-mao`, clique em **uploading an existing file** ou em **Add file → Upload files**.
3. Envie **os arquivos de dentro da pasta descompactada**, e não o ZIP:
   - `index.html`
   - `sw.js`
   - `README.md`
   - pasta `assets` inteira, com a logo/ícones e o `manifest.webmanifest`
4. Confira se o `index.html` ficou na raiz do repositório, sem outra pasta por cima dele.
5. Clique em **Commit changes**.

### 4. Ativar o GitHub Pages

1. No repositório, abra **Settings**.
2. No menu lateral, abra **Pages**.
3. Em **Build and deployment → Source**, escolha **Deploy from a branch**.
4. Em **Branch**, escolha **main** e a pasta **/(root)**.
5. Clique em **Save**.
6. Aguarde alguns minutos e atualize a página de **Settings → Pages**.
7. O GitHub mostrará o link publicado, neste formato:

   `https://SEU-USUARIO.github.io/palco-na-mao/`

### 5. Testar e colocar na tela inicial

1. Abra o link publicado no Chrome (Android) ou Safari (iPhone).
2. Confira se abre vazio e preencha um perfil de teste.
3. Android/Chrome: menu **⋮ → Instalar aplicativo** ou **Adicionar à tela inicial**.
4. iPhone/Safari: **Compartilhar → Adicionar à Tela de Início**.
5. O atalho deve ficar com o nome **Palco na Mão** e a logo do calendário com microfone.

## Atualizações futuras

Quando houver uma versão nova, substitua no repositório principalmente o `index.html` e o `sw.js` (e a pasta `assets`, se ela mudar), usando **Add file → Upload files** e confirmando o **Commit changes**. Depois, o usuário fecha e abre o atalho de novo; se precisar, atualiza a página. Os dados preenchidos não são apagados pela atualização.

## Atenção aos dados

- Os dados ficam no navegador de cada aparelho. Trocar de link, navegador ou aparelho começa vazio naquele novo lugar.
- Antes de trocar, use **Mais → Perfil e dados → Baixar backup dos meus dados** e depois **Restaurar backup** no novo endereço/aparelho.
- Não suba arquivo de backup, contrato preenchido nem dados pessoais para o GitHub. O repositório é público; só entram os arquivos deste kit.
