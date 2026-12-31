# Spotizul — Interface web de streaming musical

Projeto educacional desenvolvido por [Marco Caparra](https://github.com/marcocaparra) no DevClub para praticar HTML, CSS e JavaScript puro. A interface se inspira na página inicial do Spotify e apresenta um catálogo visual de artistas e álbuns. **O projeto não reproduz áudio.**

## Demonstração

[Vídeo original do Spotizul no YouTube](https://youtu.be/e3_w-oMW2GA) — o YouTube indicou que o vídeo estava indisponível na última verificação.

## Como funciona

- [index.html](index.html) organiza a barra lateral, o campo de busca, as seções do catálogo e o banner de assinatura.
- [scripts.js](scripts.js) aguarda o evento `DOMContentLoaded` e percorre duas listas locais para criar seis cartões de artistas e seis de álbuns. Cada cartão de álbum exibe a capa, o título e o nome do artista.
- [styles.css](styles.css) usa Flexbox para distribuir as áreas da página e CSS Grid para ajustar as colunas ao espaço disponível. Botões e cartões mudam de cor ao passar o mouse.
- [img/](img/) reúne as fotos dos artistas, as capas dos álbuns e o ícone da página.

Para incluir outro álbum, salve a capa em `img/` e adicione um objeto com `name`, `artist` e `image` à lista `albumsData`. O JavaScript cria o cartão ao recarregar a página.

## Execução local

Com Git instalado, execute os comandos abaixo ou baixe e extraia o ZIP do repositório.

```bash
git clone https://github.com/marcocaparra/SpotizulDevClub.git
cd SpotizulDevClub
```

Abra [index.html](index.html) no navegador a partir da pasta local. A página dispensa servidor e instalação de pacotes. A fonte Poppins e os ícones do Font Awesome dependem de acesso à internet.

## Validação manual e limites

1. Confira se aparecem seis artistas e seis álbuns com suas respectivas imagens.
2. Redimensione a janela e observe a reorganização das colunas. Em telas estreitas, as margens fixas do cabeçalho podem exigir rolagem horizontal na área principal.
3. Passe o mouse sobre os cartões e o botão **Entrar** para conferir as mudanças de cor.

A busca, o login, a criação de playlists e a assinatura são elementos visuais. O catálogo usa dados locais e não se conecta à API do Spotify.
