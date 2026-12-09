# Painel Carteira a Receber

Painel estático da carteira de contas a receber da Petro House.

- Página única (`index.html`), sem dependências e sem build.
- O botão **atualizar agora** lê a planilha diretamente no navegador,
  pelo seletor de arquivo. Nada é enviado a servidor algum.

## Rodar localmente

Basta servir a pasta por HTTP (o seletor de arquivo não funciona
quando a página é aberta direto do disco):

    npx serve .

## Publicação

Hospedado na Vercel como site estático.
