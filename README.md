# myguito-site

Página de apresentação do MyGuito, publicada com o GitHub Pages. HTML, CSS e um pouco de JavaScript, sem passo de
construção e sem pedidos a serviços externos.

Este repositório é público. Não pôr aqui dados reais, domínios, endereços de rede nem código da aplicação. As imagens em
`img/` são tiradas com dados inventados (`python -m app.demo`), e o relatório do Assistente que aparece nelas também é
inventado.

## Ver localmente

```sh
python3 -m http.server 8000
```

## Publicar

Em **Settings > Pages**, escolher "Deploy from a branch", branch `main` e pasta `/ (root)`. Cada push em `main`
atualiza a página.

O tipo de letra é o [Inter](https://github.com/rsms/inter), com a licença em `fonts/LICENSE-Inter.txt`.
