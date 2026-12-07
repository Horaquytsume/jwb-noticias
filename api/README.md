# JWB Notícias API

API pública com as notícias do painel JWB Notícias, em JSON.

## Endpoints

| Endpoint | O que retorna |
| --- | --- |
| `api/noticias.json` | Todas as notícias (24), com categorias e conteúdo completo |
| `api/categorias.json` | Lista de categorias com a quantidade de notícias |

Base: `https://horaquytsume.github.io/jwb-noticias/`

## Exemplo de uso

```js
// Buscar todas as notícias
const res = await fetch('https://horaquytsume.github.io/jwb-noticias/api/noticias.json');
const dados = await res.json();
console.log(dados.total); // 24
console.log(dados.noticias[0].titulo);

// Filtrar por categoria
const concursos = dados.noticias.filter(n => n.categoria === 'Concursos Públicos');
```

## Campos de cada notícia

| Campo | Tipo | Descrição |
| --- | --- | --- |
| `id` | número | Identificador da notícia |
| `categoria` | texto | Ex.: Concursos Públicos, Brasil, Mundo, Economia |
| `regiao` | texto | Brasil ou Mundo |
| `titulo` | texto | Título da notícia |
| `resumo` | texto | Resumo curto |
| `data` | texto | Data (Hoje, Ontem ou data) |
| `imagem` | texto | Imagem da notícia em base64 (data URI), pronta para usar em `<img src>` |
| `fonte` | texto | URL da fonte original (quando houver) |
| `conteudo` | texto | Texto completo da notícia |

## Atualização

O conteúdo é atualizado junto com o painel JWB Notícias.
