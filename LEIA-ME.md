# Site da Lucilene Sousa · Consultora Automotiva

Site de divulgação de carros com painel protegido por senha.

- **Site público:** `https://SEU-NOME.netlify.app`
- **Painel da Lucilene:** `https://SEU-NOME.netlify.app/painel`

Os anúncios e as fotos ficam guardados no próprio Netlify. Quem abre o link vê sempre a lista atual. A Lucilene não precisa de conta no Claude nem de nenhuma ferramenta além da senha do painel.

## Publicar (uma vez só, uns 15 minutos)

Não use "arrastar a pasta" no Netlify. O site tem uma parte de servidor (login e fotos) que precisa ser instalada pelo Netlify, e isso só acontece pelo caminho abaixo.

### 1. Colocar os arquivos no GitHub
1. Crie uma conta gratuita em github.com (ou entre na sua).
2. Clique em **New repository**, dê o nome `site-lucilene`, deixe **Private** e crie.
3. Na página do repositório, clique em **uploading an existing file**.
4. Descompacte o `.zip` no computador e arraste **o conteúdo da pasta** (`public`, `netlify`, `test`, `netlify.toml`, `package.json`…) para a página. Clique em **Commit changes**.

### 2. Criar o site no Netlify
1. Crie uma conta gratuita em netlify.com (pode entrar com o GitHub).
2. **Add new site → Import an existing project → GitHub** e escolha `site-lucilene`.
3. Não precisa mudar nada: o `netlify.toml` já informa tudo. Clique em **Deploy**.

### 3. Definir a senha do painel (obrigatório)
1. No Netlify: **Site configuration → Environment variables → Add a variable**.
2. Nome: `ADMIN_PASSWORD`. Valor: a senha da Lucilene (use 12 caracteres ou mais, misturando letras e números, e não repita senha de outros sites).
3. Salve e vá em **Deploys → Trigger deploy → Deploy site**. Sem esse passo o painel não deixa ninguém entrar.

### 4. Escolher o endereço
**Site configuration → Change site name**, por exemplo `lucilenesousa`. O endereço fica `lucilenesousa.netlify.app`.

### 5. Conferir
- Abra `…netlify.app/api/site`. Deve aparecer `{"cars":[],"config":{…}}`.
- Abra `…netlify.app/painel`, entre com a senha e cadastre um carro com foto.
- Abra o site em outro aparelho e confira se o carro aparece.

## Uso diário
- Entre em `/painel`, toque em **+ Novo veículo**, preencha, envie as fotos e toque em **Publicar veículo**. O site é atualizado na hora, sem esperar.
- Cada carro tem um link direto (botão **Copiar link do carro** na janela do carro) para divulgar no WhatsApp e no Instagram.
- **Vendido** deixa o carro em cinza no site. **Excluir** remove o anúncio e as fotos.
- Em **WhatsApp do site** ela troca o número e as mensagens prontas. Use `{carro}` e `{preco}` na mensagem dos carros.
- **Trocar a senha:** altere `ADMIN_PASSWORD` no Netlify e faça um novo deploy. Todas as sessões abertas caem.

## O que protege o site
- A senha fica só no Netlify, nunca no código. Só quem tem a senha consegue salvar, apagar ou enviar fotos.
- Depois de 8 senhas erradas, o acesso é bloqueado por 15 minutos.
- O login vale 12 horas e a assinatura não pode ser falsificada.
- O servidor confere cada dado salvo (tamanhos, números, endereços das fotos) e só aceita fotos JPG, PNG ou WebP de até 4 MB.
- O texto dos anúncios nunca é executado como código no navegador.
- O Netlify entrega o site por HTTPS e o `netlify.toml` ativa cabeçalhos de segurança, como política de conteúdo, proteção contra embutir o site em outras páginas e HSTS.
- A página `/painel` não aparece nos buscadores.

## Domínio próprio (quando quiserem)
Em **Domain management → Add a domain** no Netlify. Nada do site precisa mudar.

## Testes
`npm install` e depois `npm test` roda 10 testes da parte de servidor.
