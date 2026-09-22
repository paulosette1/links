# paulosette.com

Página de links (estilo Linktree) publicada via **GitHub Pages** a partir de `index.html` na branch `main`. Push em `main` = publicado em ~1 minuto.

## Card "Aula Online Gratuita" — OCULTO desde 21/09/2026

O card está **comentado** no `index.html` (bloco começa em `<!-- Aula Online — OCULTO temporariamente` e termina em `-->` logo após o `</a>`), porque uma aula nova está sendo gravada. Link antigo: `https://joinnow.live/s/nOqPGH`.

### Pra colocar de volta

1. Abra `index.html` e procure `OCULTO temporariamente`.
2. Troque essa linha por `<!-- Aula Online -->` e apague a linha `-->` que vem depois do `</a>` do card.
3. Atualize o `href` pro link da aula nova (e o título/subtítulo, se mudarem).
4. `git commit -am "links: reativa card Aula Online" && git push`
5. Confira: `curl -s https://paulosette.com/ | grep -c OCULTO` deve dar `0`.

Ou peça ao Claude: "coloca a aula de volta no paulosette.com com o link X".
