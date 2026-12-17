# Estúdio SÃO · página de links

Página de links do Estúdio SÃO | arquitetura (Maceió, Brasil): obras entregues, mostras e imprensa.

Site estático, sem build: `index.html` + pasta `obras/` (fotos e vídeos).

## Editar obras

No final do `index.html`, a lista `OBRAS` guarda cada projeto (nome, tipo, local, ano, crédito e fotos).
Para adicionar uma obra, coloque as fotos/vídeos em `obras/` e acrescente um item na lista.

## Rodar localmente

```
python -m http.server 5173
```

Publicado na Vercel: https://estudiosao.vercel.app
