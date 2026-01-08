# Sweet Rice Gang Admin

Esta pasta contém a área administrativa (`admin.sweetricegang.com`) do Sweet Rice Gang.  O console é totalmente estático e serve como espaço reservado para notas internas, roadmap e links.

## Estrutura

- `index.html` – página principal do console administrativo.
- `styles.css` – estilos baseados no tema escuro do Hub, porém mais sóbrio.
- `app.js` – script placeholder para interações futuras.

## Publicar no GitHub Pages

1. Crie um repositório no GitHub chamado `srg-admin` e envie o conteúdo desta pasta para o branch `main`.
2. Acesse **Settings → Pages** no repositório e selecione o branch `main` com a pasta raiz `/` como fonte.  Salve para publicar.
3. Em **Custom domain**, informe `admin.sweetricegang.com` e salve.  Isso gera um arquivo `CNAME` no repositório.

## Configurar DNS

1. No Cloudflare, mantenha os registros `A` do domínio raiz apontando para o GitHub Pages (veja README do Hub para os IPs).
2. Crie um registro **CNAME** para o subdomínio `admin` apontando para `<seu-usuario>.github.io` (substitua pelo seu nome de usuário no GitHub).  Ative o proxy (nuvem laranja).

## Proteger com Cloudflare Access

Para restringir o acesso apenas a usuários autorizados via e‑mail:

1. No painel Cloudflare, acesse **Access → Applications** e clique em **Add application → Self‑hosted**.
2. Defina **Domain** como `admin.sweetricegang.com` e escolha um nome para a aplicação.
3. Em **Policies**, crie uma política **Allow** e, na condição **Include**, selecione **Email**.  Informe o endereço de e‑mail autorizado.  A política de exemplo da Cloudflare mostra como restringir o acesso a determinados e‑mails【697542564801190†L801-L808】.
4. Salve.  Quando alguém tentar acessar `admin.sweetricegang.com`, o Cloudflare solicitará autenticação via um código enviado para o e‑mail permitido.

Siga estes passos para manter o conteúdo administrativo protegido enquanto mantém a infraestrutura totalmente estática.