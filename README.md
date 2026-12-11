# Viela Roleplay — Loja Oficial

Versão atualizada com o banner original da cidade como fundo e cartões de produtos em azul-claro e branco.

## Estrutura
- `index.html` — loja, catálogo, filtros e painel administrativo.
- `assets/viela_background_clean.jpg` — imagem de fundo sem a mensagem e o indicador de carregamento.

## Publicar no GitHub Pages
1. Envie `index.html` e a pasta `assets` para a raiz do repositório `loja-viela` (substituindo os arquivos existentes).
2. Mantenha a pasta `assets` e o arquivo de imagem com esses nomes.
3. Em Settings → Pages, use `main` e `/(root)`.

## Atenção
Esta versão é front-end: catálogo e configurações são salvos no navegador (localStorage), não sincronizam entre dispositivos. A senha do painel fica no código e não é autenticação segura. O botão de compra encaminha para WhatsApp quando configurado; não processa pagamentos automaticamente.
