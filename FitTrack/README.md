# FitTrack

Aplicativo pessoal de acompanhamento de treinos, hidratação e medidas.

## Estrutura
- `index.html`: aplicativo principal (era `FitTrack.html`).
- `manifest.json`: identifica o app para instalação.
- `service-worker.js`: permite abrir o app offline após a primeira visita online.
- `icons/`: ícones usados na instalação.

## Publicação
Publique o conteúdo desta pasta em um endereço HTTPS (por exemplo, GitHub Pages).
Acesse o endereço pelo Chrome no Android, aguarde carregar uma vez e use o menu do navegador
para instalar/adicionar à tela inicial.

## Dados e privacidade
Os registros do FitTrack ficam no `localStorage` do navegador/dispositivo. Eles não são
sincronizados com outros aparelhos e não são enviados para um banco de dados pelo código atual.
Se limpar os dados do navegador ou desinstalar/limpar os dados do app, poderá perder os registros.
Faça uma cópia de segurança antes de limpar o armazenamento.

A hospedagem do site pode ser pública: outras pessoas que obtiverem o endereço poderão abrir
a aplicação e criar seus próprios dados no próprio navegador. Os dados salvos no seu celular
não ficam visíveis para elas por causa disso.

## Atualizações
Quando alterar o app, publique os arquivos atualizados e mude `CACHE_NAME` em `service-worker.js`
(por exemplo, de `fittrack-v1` para `fittrack-v2`) para renovar o cache offline.
