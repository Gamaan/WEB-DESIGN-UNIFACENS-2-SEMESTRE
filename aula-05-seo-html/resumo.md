# Aula 05 — SEO com HTML

**Disciplina:** Web Design  
**Material-base:** Prof. Me. Deivison S. Takatu — FACENS

[Índice das aulas](../README.md) · [PDF da aula](material.pdf)

## Tornar o conteúdo encontrável e compreensível

SEO reúne práticas de organização, conteúdo e implementação que favorecem a descoberta de páginas em mecanismos de busca. A aula relaciona esse trabalho à intenção de pesquisa do usuário, à qualidade das informações, à arquitetura do site e ao desempenho.

Resultados orgânicos e anúncios são formas diferentes de visibilidade. Uma campanha paga depende do investimento e das regras da plataforma; o trabalho de SEO busca melhorar a presença orgânica ao longo do tempo, sem garantir uma posição específica.

## Descoberta, indexação e navegação

No rastreamento, robôs descobrem ou revisitam páginas. Na indexação, o conteúdo é analisado para possível inclusão no índice do buscador. Links internos coerentes e um sitemap ajudam a apresentar a estrutura do site, mas não asseguram indexação.

URLs descritivas e links com textos claros facilitam a navegação. Um caminho como “Início / Oficinas / Desenho” permite compreender a localização de uma página na estrutura do site.

## Elementos trabalhados no HTML

| Elemento ou atributo | Contribuição |
|---|---|
| `title` | Identificação específica da página. |
| `meta name="description"` | Resumo do conteúdo que pode ser utilizado na apresentação do resultado. |
| `link rel="canonical"` | Indicação da URL preferida para conteúdos equivalentes. |
| `meta name="viewport"` | Configuração da área de visualização em dispositivos móveis. |
| `lang` | Identificação do idioma, relevante para acessibilidade. |
| Títulos e elementos semânticos | Organização do assunto e das regiões da página. |
| `alt`, `width` e `height` | Alternativa textual e reserva de espaço para imagens. |

## Exemplo original de metadados

```html
<title>Oficina de desenho para iniciantes | Agenda cultural</title>
<meta name="description"
      content="Conheça a oficina de desenho: materiais necessários, proposta do encontro e orientações para participar.">
<meta name="viewport" content="width=device-width, initial-scale=1">
```

O título identifica o assunto e a descrição antecipa o que o visitante encontrará. Os valores de cerca de 60 e 155 caracteres apresentados na aula são referências de redação; não devem ser tratados como limites obrigatórios do HTML.

## Outros pontos da aula

Dados estruturados em JSON-LD descrevem entidades como artigos e produtos. Sua presença não garante destaque na busca. A diretiva `noindex` solicita que uma página não seja indexada; `nofollow` trata do seguimento dos links. Elas têm finalidades distintas.

A aula também discute links recebidos, autoridade, HTTPS, responsividade e velocidade. Ao registrar uma avaliação feita por ferramenta externa, é necessário identificar a ferramenta e o indicador. Uma nota de auditoria não deve ser apresentada automaticamente como o PageRank do Google.

Acessibilidade integra essa revisão: rótulos, navegação por teclado e contraste tornam a página mais utilizável. Evitar textos importantes somente dentro de imagens ajuda a manter o conteúdo disponível em formato textual.

## Atividade registrada na aula

Produzir uma página HTML com pelo menos 200 linhas, aproveitando recursos anteriores e aplicando melhorias de interface e SEO. O enunciado pede avaliação em uma ferramenta descrita como de PageRank. Documentar o resultado efetivamente obtido, comentar as técnicas utilizadas e enviar o trabalho no Canvas. Este resumo não atribui uma nota fictícia a uma página.

## Para revisar

O título diferencia a página? A hierarquia dos títulos é lógica? Os links explicam seu destino? As informações visíveis correspondem aos metadados?

## Fonte

TAKATU, Deivison S. *Aula 05 - SEO com HTML(1)*. Material de aula fornecido em PDF. A redação e os exemplos deste resumo foram elaborados para este caderno; os requisitos das atividades foram sintetizados a partir do material.
