# Aula 04 — Mídias em HTML

**Disciplina:** Web Design  
**Material-base:** Prof. Me. Deivison S. Takatu — FACENS

[Índice das aulas](../README.md) · [PDF da aula](material.pdf)

## Conteúdo além do texto

Imagens, vídeos e áudios ajudam a explicar informações que seriam difíceis de comunicar somente com parágrafos. A escolha da mídia deve acompanhar o objetivo da página. Caminhos incorretos impedem o carregamento, enquanto dimensões inadequadas podem distorcer imagens ou prejudicar o layout.

Em `img`, `src` identifica o arquivo e `alt` fornece uma alternativa textual. `width` e `height` informam dimensões. Em HTML, `img` é um elemento vazio: não recebe `</img>` e a barra final de `<img />` é opcional.

```html
<!-- Caminho ilustrativo: forneça o arquivo antes de executar. -->
<img src="midias/oficina-desenho.jpg"
     alt="Mesa preparada com cadernos e lápis para a oficina"
     width="800" height="450">
```

A descrição deve comunicar o que importa naquela imagem. Para uma imagem meramente decorativa, `alt=""` evita uma descrição desnecessária.

## Reprodução no navegador

`video` e `audio` incorporam arquivos de mídia. O atributo `controls` oferece comandos de reprodução. No vídeo, `poster` define uma imagem de apresentação. Elementos `source` permitem indicar alternativas de formato, sem garantir compatibilidade absoluta com qualquer navegador ou codec.

```html
<audio controls>
  <source src="midias/apresentacao.mp3" type="audio/mpeg">
  <source src="midias/apresentacao.ogg" type="audio/ogg">
  A reprodução de áudio não está disponível neste navegador.
</audio>
```

Os arquivos citados são nomes ilustrativos, não mídias incluídas neste repositório. Uma transcrição textual também ajuda a tornar a informação acessível.

## Formulários e links

Um formulário reúne campos. `label` identifica um controle, e seu `for` deve corresponder ao `id` desse controle. `name` identifica o dado no envio; `required` solicita preenchimento. `action` define o destino e `method` informa o método de envio.

```html
<label for="email-contato">E-mail para contato</label>
<input id="email-contato" name="email" type="email" required>
```

O trecho demonstra um campo; não implementa envio nem armazenamento. Uma aplicação completa precisa definir o processamento dos dados.

Links usam `a` e `href`. Podem levar a outra página, a um arquivo ou a uma seção identificada por `id`. Para destinos externos, use a URL completa, incluindo `https://`.

## Listas, tabelas e agrupamentos

| Recurso | Finalidade |
|---|---|
| `ol` e `li` | Sequência em que a ordem importa. |
| `ul` e `li` | Conjunto de itens sem ordem obrigatória. |
| `table`, `tr`, `th`, `td` | Dados organizados em linhas e colunas, com cabeçalhos identificados. |
| `thead` e `tbody` | Separação entre cabeçalho e corpo da tabela. |
| `id` | Identificação única no documento. |
| `class` | Classificação reutilizável em vários elementos. |
| `div` | Agrupamento genérico quando não há um significado semântico específico. |

## Atividade registrada na aula

Criar três imagens, um vídeo com controles e poster e um áudio com fontes MP3 e OGG. Incluir formulário com nome e e-mail obrigatórios, mensagem e envio; três formas de link; listas ordenada e não ordenada com três itens; tabela de três colunas e três linhas; IDs, classes e uma `div` com conteúdo. Testar dimensões e controles, comentar o código e entregar documentação com repositório e capturas no Canvas.

## Para revisar

A mídia carrega? A descrição alternativa é útil? Os campos têm rótulos? A tabela representa dados, em vez de servir apenas para posicionar elementos?

## Fonte

TAKATU, Deivison S. *Aula 04 - Mídias em HTML*. Material de aula fornecido em PDF. A redação e os exemplos deste resumo foram elaborados para este caderno; os requisitos das atividades foram sintetizados a partir do material.
