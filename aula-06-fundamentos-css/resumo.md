# Aula 06 — CSS: seletores, cores, tipografia e layouts básicos

**Disciplina:** Web Design  
**Material-base:** Prof. Me. Deivison S. Takatu — FACENS

[Índice das aulas](../README.md) · [PDF da aula](material.pdf)

## Planejar antes de estilizar

A aula aproxima CSS do planejamento de uma aplicação. Benchmarking consiste em observar soluções semelhantes e comparar escolhas de interface, navegação e funcionalidades. O objetivo é identificar necessidades e oportunidades de melhoria. Prototipar transforma essas observações em propostas visuais que podem ser discutidas antes da programação.

## Como uma regra funciona

CSS associa seletores a declarações de propriedade e valor. Um seletor de elemento, como `p`, alcança parágrafos. Uma classe, como `.oficina`, pode ser reutilizada. Um ID, como `#agenda`, identifica um elemento específico no documento.

Há três formas apresentadas na aula: estilo inline no atributo `style`, bloco interno com `style` e arquivo externo ligado por `link`. O arquivo externo facilita aplicar o mesmo padrão visual a várias páginas.

```html
<link rel="stylesheet" href="style.css">
<article class="oficina">
  <h2>Desenho de observação</h2>
  <p>Atividade aberta a iniciantes.</p>
</article>
```

```css
/* Exemplo original de uma regra reutilizável. */
.oficina {
  background-color: #f1f5f9;
  color: #172033;
  font-family: Arial, sans-serif;
  font-size: 1rem;
  line-height: 1.6;
  max-width: 36rem;
  padding: 1.25rem;
  margin: 1rem auto;
  border: 1px solid #64748b;
}
```

A classe concentra o estilo do cartão. O preenchimento interno afasta o texto da borda; a margem cria distância externa. `max-width` e `line-height` são complementos didáticos ao exemplo para limitar a largura e melhorar a leitura.

## Famílias de propriedades

| Finalidade | Propriedades apresentadas |
|---|---|
| Cor e fundo | `color`, `background-color` |
| Tipografia | `font-family`, `font-size`, `text-align` |
| Dimensões | `width`, `height` |
| Espaçamento e contorno | `margin`, `padding`, `border` |
| Exibição | `display` |
| Posicionamento | `position`, `top`, `right`, `bottom`, `left` |

As regras podem atuar sobre o mesmo elemento. Entender a cascata evita assumir que a última declaração escrita sempre vencerá: a prioridade também depende de fatores como especificidade. Classes ajudam a manter estilos reutilizáveis sem criar um ID para cada componente.

## Requisitos gerais do projeto apresentados na aula

O material pede ao menos cinco páginas interligadas, vinte mídias, trinta estilizações, dez funcionalidades e um menu interativo. Também exige responsividade para desktop, tablet e celular, trinta commits no GitHub, README e deploy. Esses requisitos pertencem ao projeto da disciplina; a presença deles neste resumo não declara que o projeto já os cumpre.

## Atividade registrada na aula

Criar `index.html` e `style.css`, vinculando a folha externa. Aplicar as propriedades estudadas e pelo menos dez adicionais. Publicar o projeto no GitHub e expandi-lo para mais de 300 linhas de HTML e mais de 200 linhas de CSS. Comentar o código e entregar documentação com código, repositório e capturas no Canvas.

## Para revisar

A mesma classe pode ser reutilizada? Os espaços internos e externos têm funções claras? A leitura continua confortável em uma tela estreita?

## Fonte

TAKATU, Deivison S. *Aula 06 - CSS_ Seletores, Cores, Tipografia e Layouts Básicos*. Material de aula fornecido em PDF. A redação e os exemplos deste resumo foram elaborados para este caderno; os requisitos das atividades foram sintetizados a partir do material.
