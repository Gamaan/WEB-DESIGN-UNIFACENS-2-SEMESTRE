# Aula 03 — Fundamentos do HTML

**Disciplina:** Web Design  
**Material-base:** Prof. Me. Deivison S. Takatu — FACENS

[Índice das aulas](../README.md) · [PDF da aula](material.pdf)

## Marcar o significado do conteúdo

HTML organiza um documento por meio de elementos. A maioria possui uma abertura, um conteúdo e um fechamento. Atributos acrescentam informações, como o destino de um link ou o idioma do documento. Elementos vazios, como `img` e `br`, não possuem conteúdo interno nem tag de fechamento.

A estrutura começa com `<!DOCTYPE html>`. O elemento `html` reúne o documento, `head` contém metadados e `body` recebe o conteúdo apresentado ao visitante. O atributo `lang="pt-BR"` informa o idioma e `meta charset="UTF-8"` define a codificação.

## Escolher elementos pela função

| Elemento | Uso no documento |
|---|---|
| `header` | Introdução ou cabeçalho de uma página ou seção. |
| `nav` | Bloco de navegação. |
| `main` | Conteúdo principal. |
| `section` | Agrupamento temático. |
| `article` | Conteúdo que pode fazer sentido de forma independente. |
| `aside` | Informação complementar ao conteúdo ao redor. |
| `footer` | Informações de encerramento de uma página ou seção. |

Os títulos de `h1` a `h6` expressam níveis de organização. A escolha deve acompanhar a hierarquia do conteúdo; o tamanho visual pode ser ajustado com CSS. Um `p` cria um parágrafo, enquanto `br` insere uma quebra de linha dentro de um conteúdo.

## Exemplo original: agenda de oficinas

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Agenda de oficinas culturais</title>
</head>
<body>
  <header>
    <h1>Oficinas do bairro</h1>
    <nav><a href="#programacao">Consultar programação</a></nav>
  </header>
  <main>
    <section id="programacao">
      <h2>Programação de sábado</h2>
      <article>
        <h3>Introdução ao desenho</h3>
        <p>Encontro para experimentar técnicas com lápis.</p>
        <p><strong>Leve seu caderno.</strong></p>
      </article>
    </section>
    <aside><h2>Informações úteis</h2><p>Chegue dez minutos antes.</p></aside>
  </main>
  <footer><p>Agenda comunitária — exemplo de estudo.</p></footer>
</body>
</html>
```

O link aponta para o `id` da seção. O artigo descreve uma oficina, enquanto o conteúdo complementar apresenta uma orientação geral. O exemplo demonstra estrutura e não representa a execução integral da atividade da aula.

## Texto e apresentação

`strong` indica importância e `em` indica ênfase. `sub` e `sup` representam subscrito e sobrescrito. Comentários usam `<!-- comentário -->` e ajudam a explicar decisões no código.

O material também apresenta recursos antigos, como `font`, `center`, `bgcolor` e alinhamento por atributo. Para os exemplos deste resumo, a apresentação deve ser feita com CSS, separando estilo e estrutura.

## Atividade registrada na aula

Construir a estrutura HTML5, explorar os seis níveis de título e criar navegação interna para posts, lateral e rodapé. Incluir artigo, formatação de texto, subscrito, sobrescrito, estilos, parágrafo com quebra de linha e conteúdo lateral. Comentar o código e documentar código, repositório e capturas para entrega no Canvas. Os textos e identificadores exigidos estão detalhados nas páginas 22–26 do PDF.

## Para revisar

Diferencie `head` de `header`, `section` de `article` e parágrafo de quebra de linha. Confira também se cada destino de navegação interna existe.

## Fonte

TAKATU, Deivison S. *Aula 03 - Fundamentos do HTML*. Material de aula fornecido em PDF. A redação e os exemplos deste resumo foram elaborados para este caderno; os requisitos das atividades foram sintetizados a partir do material.
