# Aula 02 — Introdução ao Web Design e controle de versões

**Disciplina:** Web Design  
**Material-base:** Prof. Me. Deivison S. Takatu — FACENS

[Índice das aulas](../README.md) · [PDF da aula](material.pdf)

## Interface, experiência e organização

Web Design envolve decidir como o conteúdo será apresentado e como o visitante conseguirá utilizá-lo. Cores e tipografia fazem parte do trabalho, mas navegação, acessibilidade e adaptação a diferentes dispositivos também precisam ser planejadas.

UI corresponde aos componentes e às formas de interação da interface. UX abrange a experiência de realizar uma tarefa. Um botão pode ter boa aparência e ainda causar dificuldade se seu texto não explicar a ação ou se estiver em um local inesperado.

Equilíbrio, contraste, proximidade, repetição e hierarquia visual ajudam a organizar informações. Elementos relacionados devem parecer relacionados; informações prioritárias precisam receber destaque coerente.

## As três tecnologias da página

| Tecnologia | Exemplo em um catálogo de oficinas |
|---|---|
| HTML | Nome, descrição e link de cada oficina. |
| CSS | Cores, tamanho dos textos e espaçamento dos cartões. |
| JavaScript | Atualização de uma mensagem após uma escolha. |

## Histórico com Git

Git registra estados dos arquivos em commits. Esse histórico permite comparar mudanças, investigar problemas e recuperar trabalhos anteriores. GitHub é uma plataforma que hospeda repositórios e apoia a colaboração; não é o mesmo que Git.

O fluxo básico consiste em editar arquivos, conferir as alterações, selecionar o que será registrado e criar um commit com uma mensagem clara. Publicar o histórico em um repositório remoto permite compartilhar o trabalho.

```bash
# Execute na pasta do seu projeto, após configurar o Git.
git init
git add index.html style.css script.js
git commit -m "Cria estrutura inicial do catálogo de oficinas"
git status
```

Esse exemplo registra arquivos localmente. O envio ao GitHub depende de um repositório remoto configurado. No VS Code, a aula demonstra a inicialização pelo controle de código-fonte e a publicação da branch.

## Versões, tags e mudanças

O padrão MAJOR.MINOR.PATCH comunica a natureza de uma versão: alteração incompatível, funcionalidade compatível ou correção compatível. Uma refatoração interna não implica automaticamente uma versão MAJOR; o efeito na compatibilidade é que orienta a classificação.

Tags identificam pontos do histórico, como uma entrega. Uma tag leve é uma referência simples; uma tag anotada inclui metadados e mensagem.

```bash
# Marca o commit atual; o envio pressupõe um remoto chamado origin.
git tag -a v0.1.0 -m "Primeira organização do catálogo"
git push origin v0.1.0
```

O segundo comando envia uma tag que já existe; ele não cria a tag nem muda o commit marcado.

## Atividade registrada na aula

Preparar o VS Code, criar os arquivos HTML, CSS e JavaScript a partir dos códigos disponibilizados na aula e publicar o projeto no GitHub. Depois, modificar o projeto e registrar uma nova versão com commits e tags. A entrega inclui documentação no Canvas.

## Para revisar

- Um commit descreve uma mudança compreensível e delimitada?
- Qual é a diferença entre registrar localmente e enviar ao remoto?
- A versão informada corresponde ao impacto da alteração?

## Fonte

TAKATU, Deivison S. *Aula 02 - Introdução a Web Design e Controle de Versões*. Material de aula fornecido em PDF. A redação e os exemplos deste resumo foram elaborados para este caderno; os requisitos das atividades foram sintetizados a partir do material.
