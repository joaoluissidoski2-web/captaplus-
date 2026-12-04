# Site Capta+

Site de apresentação com bate-papo ao vivo e painel administrativo.

- `/` → site
- `/admin` → painel para responder os chats (mesmo endereço do site)

Estrutura:

```
index.html            site + chat
admin/index.html      painel admin
firebase-config.js    chaves do Firebase (você preenche)
firestore.rules       regras de segurança (você cola no Firebase)
logo.png
```

## 1. Criar o projeto no Firebase (grátis)

1. Acesse https://console.firebase.google.com e clique em **Adicionar projeto** (nome: `capta-mais`). Pode desativar o Google Analytics.
2. No menu **Build → Authentication → Começar**:
   - aba **Sign-in method** → ative **Anônimo** (visitantes do chat)
   - ative também **E-mail/senha** (seu login do admin)
   - aba **Users** → **Adicionar usuário** → crie seu e-mail e senha de administrador
3. No menu **Build → Firestore Database → Criar banco de dados** → modo **produção**, região `southamerica-east1` (São Paulo).
4. Ainda no Firestore, aba **Regras**: cole o conteúdo de `firestore.rules`, **troque `SEU_EMAIL@exemplo.com` pelo e-mail do admin** e clique em **Publicar**.

## 2. Pegar as chaves do site

1. Na tela inicial do projeto, clique no ícone **`</>` (Web)** e registre um app (nome: `site`).
2. Copie os valores do `firebaseConfig` e cole em `firebase-config.js`.

## 3. Subir para o GitHub

1. Crie um repositório em https://github.com/new (ex.: `capta-site`), público.
2. Envie os arquivos. Pelo site: **Add file → Upload files**, arraste **todo o conteúdo** da pasta (mantendo a pasta `admin`). Ou pelo terminal:

```bash
git init
git add .
git commit -m "Site Capta+"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/capta-site.git
git push -u origin main
```

3. No repositório: **Settings → Pages → Build and deployment**: Source = **Deploy from a branch**, Branch = `main` / `(root)` → **Save**.
4. Em 1 a 2 minutos o site estará em `https://SEU_USUARIO.github.io/capta-site/` e o painel em `.../capta-site/admin/`.

## 4. Autorizar o domínio no Firebase

Em **Authentication → Settings → Domínios autorizados**, adicione `SEU_USUARIO.github.io` (e seu domínio próprio, se tiver).

## Domínio próprio (opcional)

Em **Settings → Pages → Custom domain**, informe seu domínio (ex.: `captamais.com.br`) e aponte o DNS conforme o GitHub orientar. O `/admin` continuará funcionando no mesmo endereço.

## Como usar o chat

- O visitante clica no balão 💬, informa o nome e escreve.
- Você entra em `/admin`, vê as conversas (a bolinha azul indica mensagem nova) e responde.
- Nenhuma notificação é enviada: deixe o painel aberto durante o horário de atendimento. Quem não for respondido ainda pode usar o botão do WhatsApp.

## Segurança

- As chaves do `firebase-config.js` podem ser públicas. Quem protege os dados são as regras do Firestore.
- Só o e-mail definido nas regras consegue ler todas as conversas. Cada visitante só enxerga a própria.
