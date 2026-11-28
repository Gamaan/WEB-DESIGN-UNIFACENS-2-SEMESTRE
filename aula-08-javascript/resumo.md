# Aula 08 — JavaScript: sintaxe, variáveis e estruturas

**Disciplina:** Web Design  
**Material-base:** Prof. Me. Deivison S. Takatu — FACENS

[Índice das aulas](../README.md) · [PDF da aula](material.pdf)

## Dar comportamento à interface

JavaScript permite processar informações e responder às ações do visitante. Na aula, a linguagem aparece ligada à atualização de conteúdo, validação de formulários e manipulação do DOM. O código pode estar em um bloco `script`, em arquivo externo ou em atributos de eventos. Separar o script em arquivo favorece a organização.

```html
<script src="script.js" defer></script>
```

Neste exemplo, `defer` permite que um script externo clássico execute após o HTML ser analisado. Assim, os elementos da página estarão disponíveis para seleção.

## Variáveis, valores e operadores

`let` permite reatribuição e possui escopo de bloco. `const` também possui escopo de bloco, mas não permite reatribuir a referência. Isso não torna automaticamente imutáveis os objetos e arrays associados. `var` tem escopo de função, uma diferença importante em relação a blocos de `if` e repetição.

Os nomes distinguem maiúsculas de minúsculas. Entre os tipos estudados estão string, number, boolean, undefined, null, object, symbol e bigint. Arrays são objetos especializados que organizam valores por índices, começando em zero.

| Grupo | Exemplos e uso |
|---|---|
| Aritméticos | `+`, `-`, `*`, `/`, `%` e `**` calculam valores. |
| Comparação | `===`, `!==`, `>`, `<`, `>=` e `<=` comparam valores. |
| Lógicos | `&&`, `||` e `!` combinam ou invertem condições. |
| Atribuição | `=`, `+=` e `-=` atribuem ou atualizam valores. |

`==` permite conversão de tipos; `===` compara sem essa conversão. `typeof` ajuda a inspecionar valores, mas possui particularidades: por exemplo, `typeof null` retorna `"object"`.

## Condições, repetição e funções

`if`, `else if` e `else` selecionam caminhos. O operador ternário pode expressar uma escolha curta. `for` e `while` repetem operações; `do...while` executa ao menos uma vez antes de testar a condição. `break` encerra a repetição e `continue` avança para a próxima iteração.

Funções recebem parâmetros e podem devolver resultados com `return`. Podem ser declaradas com `function` ou como arrow functions. Arrays oferecem recursos como `forEach` e `filter`; objetos agrupam propriedades e métodos.

```javascript
// Exemplo original: contar oficinas que ainda têm vagas.
const oficinas = [
  { titulo: "Desenho", vagas: 4 },
  { titulo: "Cerâmica", vagas: 0 },
  { titulo: "Fotografia", vagas: 2 }
];

function contarDisponiveis(lista) {
  return lista.filter(oficina => oficina.vagas > 0).length;
}

console.log(contarDisponiveis(oficinas)); // Resultado: 2
```

## DOM e eventos

O DOM representa a estrutura do documento por objetos. `getElementById`, `querySelector` e `querySelectorAll` localizam elementos. `textContent` altera texto; `value` acessa valores de campos; `classList` modifica classes. `createElement` e `appendChild` permitem criar e inserir elementos.

```html
<button id="consultar" type="button">Consultar disponibilidade</button>
<p id="retorno" aria-live="polite"></p>
```

```javascript
// Use após o HTML ou no script externo carregado com defer.
const consultar = document.querySelector("#consultar");
const retorno = document.querySelector("#retorno");
consultar.addEventListener("click", () => {
  retorno.textContent = "Confira as vagas de cada oficina na programação.";
});
```

A aula menciona Virtual DOM no contexto do React. Trata-se de uma representação usada na reconciliação da interface, não de uma garantia automática de desempenho superior em qualquer situação.

## Atividade registrada na aula

Criar HTML, CSS e JavaScript separados, com pelo menos cinco funcionalidades. O README deve ter no mínimo 100 linhas. Publicar no GitHub e desenvolver mais de 500 linhas de HTML, mais de 400 de CSS e mais de 300 de JavaScript. Comentar o código e entregar documentação com repositório e capturas no Canvas. Os pequenos exemplos deste resumo são explicativos e não substituem essa implementação.

## Para revisar

Diferencie declaração de variável, comparação e atribuição. Explique o retorno de uma função e identifique qual evento provoca uma alteração no DOM.

## Fonte

TAKATU, Deivison S. *Aula 08 - JS_ Sintaxe, Variáveis e Estruturas*. Material de aula fornecido em PDF. A redação e os exemplos deste resumo foram elaborados para este caderno; os requisitos das atividades foram sintetizados a partir do material.
