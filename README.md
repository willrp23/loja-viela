# Viela Roleplay — Loja

Loja front-end para o servidor Viela Roleplay, com identidade visual azul e branca.

## Arquivos

- `index.html` — página da loja, catálogo, filtros e painel administrativo.
- `assets/viela_background_clean.jpg` — imagem de fundo sem a faixa “Carregando a cidade”.

## Como publicar no GitHub Pages

1. Crie um repositório no GitHub.
2. Envie todos os arquivos e pastas deste projeto, mantendo a estrutura.
3. No repositório, abra **Settings → Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**.
5. Selecione a branch `main` e a pasta `/ (root)`, depois salve.
6. Aguarde a publicação e abra o endereço informado pelo GitHub Pages.

## Painel administrativo

- Abra **Painel admin** no topo ou no rodapé.
- Senha inicial: `viela2026`.
- É possível adicionar, editar, ocultar e excluir produtos, editar preços, categorias, descrições, benefícios e imagens.
- Também é possível configurar WhatsApp, mensagem de compra, Discord e senha administrativa.
- Use **Exportar catálogo** para fazer backup e **Importar catálogo** para restaurá-lo.

## Importante: limitações desta versão

Esta versão é somente front-end. Os produtos e configurações são salvos no `localStorage` do navegador. Isso significa que alterações feitas no painel aparecem apenas naquele navegador/dispositivo e não são sincronizadas com outros jogadores ou administradores.

A senha do painel também está no código do site e **não é uma autenticação segura**. Antes de usar comercialmente, conecte um backend com banco de dados e autenticação administrativa real.

O botão de compra encaminha para o WhatsApp configurado. Esta versão não processa Pix ou cartão automaticamente; para isso, integre um provedor de pagamentos no backend.

## Personalização

Para trocar a imagem de fundo, substitua `assets/viela_background_clean.jpg` mantendo o mesmo nome, ou ajuste a referência no CSS do `index.html`.
