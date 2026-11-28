# Aula 07 — CSS: Box Model e Flexbox

**Disciplina:** Web Design  
**Material-base:** Prof. Me. Deivison S. Takatu — FACENS

[Índice das aulas](../README.md) · [PDF da aula](material.pdf)

## Organização do projeto e da interface

Antes dos conceitos de layout, a aula aborda gestão. Um backlog reúne funcionalidades, correções e outras tarefas. Priorizar esses itens ajuda a organizar entregas e distribuir responsabilidades. O Scrum é apresentado como um framework para desenvolver produtos de forma incremental, com inspeção e adaptação frequentes.

No código, uma organização igualmente clara depende de compreender como cada elemento ocupa espaço e como os elementos se distribuem na página.

## As quatro partes da caixa

| Parte | Significado |
|---|---|
| Conteúdo | Região ocupada por texto, imagens e outros elementos. |
| Padding | Espaço entre o conteúdo e a borda. |
| Border | Contorno que envolve conteúdo e padding. |
| Margin | Espaço externo que separa a caixa de outros elementos. |

Como complemento prático, considere uma caixa com largura de conteúdo de 240 pixels, padding de 16 pixels de cada lado e bordas de 2 pixels. Com `box-sizing: content-box`, sua largura até as bordas será 276 pixels. Com `box-sizing: border-box` e `width: 240px`, padding e bordas estarão incluídos nos 240 pixels. Margens permanecem externas.

## Flexbox e seus eixos

`display: flex` transforma o elemento em um contêiner flexível. Seus filhos diretos passam a ser organizados como itens flexíveis. O eixo principal depende de `flex-direction`: em `row`, os itens seguem a direção da linha; em `column`, a direção da coluna.

`justify-content` distribui os itens no eixo principal. `align-items` alinha no eixo transversal. Portanto, não é correto definir essas propriedades sempre como alinhamento horizontal e vertical: isso depende da direção escolhida.

`flex-wrap` permite quebrar a disposição em novas linhas ou colunas. `gap` define o espaço entre itens. Essas propriedades reduzem a necessidade de ajustar manualmente a posição de cada elemento.

## Exemplo original de cartões flexíveis

```css
* {
  box-sizing: border-box;
}

.programacao {
  display: flex;
  flex-direction: row;
  flex-wrap: wrap;
  justify-content: center;
  align-items: stretch;
  gap: 1rem;
}

.programacao > article {
  flex: 1 1 15rem;
  min-width: 0;
  padding: 1rem;
  border: 2px solid #64748b;
  margin: 0;
}
```

Aplique a classe `programacao` ao contêiner dos artigos. A abreviação `flex`, acrescentada como exemplo didático, permite crescimento e redução a partir de uma base de 15rem. Com a quebra habilitada, os cartões podem ocupar novas linhas quando não há espaço suficiente.

Responsividade também exige observar textos longos, imagens e dimensões mínimas. Ativar Flexbox, por si só, não assegura que toda a página se adapte corretamente.

## Atividades registradas na aula

A primeira atividade solicita preencher o formulário de informações do grupo e anexar uma captura. A segunda pede HTML e CSS externo, vinte elementos com ajustes de conteúdo, padding, borda e margem e vinte aplicações de propriedades de Flexbox, conforme o enunciado. Também exige publicação no GitHub, mais de 400 linhas de HTML, mais de 300 linhas de CSS e documentação comentada com capturas para o Canvas.

## Para revisar

Qual parte da caixa produz o espaço observado? Qual é o eixo principal? Os itens podem quebrar linha? O layout continua utilizável quando a janela diminui?

## Fonte

TAKATU, Deivison S. *Aula 07 - CSS_ Box Model e Flexbox*. Material de aula fornecido em PDF. A redação e os exemplos deste resumo foram elaborados para este caderno; os requisitos das atividades foram sintetizados a partir do material.
