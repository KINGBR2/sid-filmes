# SID FILMES

Catálogo de descoberta de filmes, séries e animes com interface roxo neon.

## Catálogo ampliado

O site integra a API do [TMDB](https://www.themoviedb.org/) para pesquisar títulos, carregar páginas adicionais e consultar opções de disponibilidade por país. A disponibilidade de streaming é fornecida via dados do JustWatch exibidos pelo TMDB.

1. Crie uma conta no TMDB.
2. Nas configurações da conta, abra a área **API** e solicite uma chave de desenvolvedor.
3. Abra o SID FILMES, cole a chave **API v3** no campo de conexão e escolha o país.
4. Use a busca e o botão **Carregar mais títulos** para explorar o catálogo.

A chave é guardada no armazenamento local do navegador. Como o site é estático, a chave usada no navegador não é um segredo de servidor. Não cole tokens privados ou senhas nesse campo.

## Limites importantes

Não existe um catálogo único que contenha literalmente todos os filmes já produzidos nem um serviço que tenha todos disponíveis para assistir. O TMDB fornece metadados e dados regionais de disponibilidade, não os vídeos. Os links levam às páginas oficiais de opções de exibição; alguns títulos exigem assinatura, aluguel ou compra. O SID FILMES não hospeda nem desbloqueia conteúdo.

A disponibilidade varia por país e pode mudar. A API de desenvolvedor do TMDB é gratuita para usos não comerciais, sujeita aos termos e à atribuição exigida. Consulte a [documentação oficial](https://developer.themoviedb.org/docs/faq).

## Publicar no Render

- New + → Static Site
- Repositório: `KINGBR2/sid-filmes`
- Branch: `main`
- Build Command: vazio
- Publish Directory: `.`

## Recursos

- Busca global de filmes e séries.
- Catálogo paginado.
- Disponibilidade regional por país.
- Lista de favoritos no navegador.
- Layout responsivo.
