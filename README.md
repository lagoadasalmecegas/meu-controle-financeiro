# Meu Controle Financeiro

App de controle financeiro pessoal (gastos, recebimentos, faturas de cartão, contas fixas, gráficos e lembretes).
Funciona no navegador e também sem internet. Os dados ficam salvos no aparelho e, quando o login está ligado, também na conta da pessoa (Supabase).
Enquanto o login estiver desligado no Supabase, o app abre direto, como antes.

## Atualizar no Netlify (site que você já criou)
1. Descompacte este zip.
2. No Netlify, abra o seu site > aba "Deploys" > arraste a pasta descompactada para a área "Drag and drop your site output folder here".
3. No celular, feche o app e abra de novo (às vezes é preciso abrir duas vezes para carregar a versão nova).

## Criar um site novo no Netlify
Acesse https://app.netlify.com/drop e arraste a pasta descompactada (a que contém o index.html).

## Publicar no GitHub Pages
1. Crie um repositório e envie TODOS os arquivos desta pasta para a raiz dele (Add file > Upload files).
2. Settings > Pages > Source: "Deploy from a branch", branch main, pasta "/ (root)" > Save.
3. O app fica em https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/

## Instalar no Android
Abra o endereço no Chrome > menu (3 pontinhos) > "Instalar app" (ou "Adicionar à tela inicial").

## Importante
- Login desligado: os dados ficam só no aparelho. Use Ajustes > Backup de vez em quando (e antes de trocar de celular).
- Login ligado: em outro aparelho, entre com o mesmo e-mail e os dados aparecem.
- Para testar o login só no seu aparelho, abra o endereço do app com ?login=teste no final. Para sair do modo de teste, use ?login=normal.
- Para ligar o login para todo mundo, rode o PASSO-8 no Supabase depois de subir esta versão. No fim dele está o comando para desligar.
- A política de privacidade é o arquivo privacidade.html e abre em SEU-SITE/privacidade.html.
- Nunca coloque chave secreta do Supabase nesta pasta. A chave que está no app é a pública.
- Lembretes: em Ajustes há o arquivo .ics para a agenda do celular.
