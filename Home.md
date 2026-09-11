# Estudo dirigido — Como um LLM pode promover o aprendizado e o desenvolvimento de aplicações Ruby?

Relatório do **Homework 01: Ruby Calisthenics**, Partes 1 a 6.

---

## Índice

1. **[Resolução dos exercícios](01-Resolucao-dos-Exercicios)** — o código das seis partes, com os testes que comprovam cada regra do enunciado.
2. **[Explicação dos algoritmos](02-Explicacao-dos-Algoritmos)** — o que cada solução faz e por que essa estrutura foi escolhida.
3. **[Implementações alternativas](03-Implementacoes-Alternativas)** — funcional × imperativo, outras Collections, com e sem mixins, com e sem `yield` — todas medidas.
4. **[Tempo, esforço e feedback](04-Tempo-Esforco-e-Feedback)** — quanto custou cada etapa e o que a experiência ensinou.
5. **[O LLM como ferramenta de aprendizado](05-O-LLM-como-Ferramenta)** — onde ajudou, onde errou, e o que isso diz sobre estudar com essas ferramentas.

---

## Resumo

O Homework 01 pede nove métodos e quatro classes que cobrem, em ordem crescente
de dificuldade, quase tudo que distingue Ruby de uma linguagem imperativa comum:
expressões regulares, blocos e iteradores, `Hash` com valor default, herança,
`method_missing`, `class_eval`, classes abertas e duck typing.

O estudo foi conduzido usando um LLM (Claude Opus 5, via Claude Code) como par de
programação, com uma regra fixa: **nenhuma resposta do modelo entra no
repositório sem passar por um teste que eu mesmo escrevi.** Essa regra é o que
transforma o exercício de "pedir a resposta" em "aprender a linguagem", e é o
fio condutor de todo o relatório.

## Números

| | |
|---|---|
| Partes resolvidas | 6 de 6 (a Parte 7 foi removida do enunciado) |
| Métodos e classes entregues | 9 métodos, 4 classes |
| Testes escritos | 53 exemplos RSpec, 0 falhas |
| Implementações alternativas comparadas | 17, todas provadas equivalentes |
| Medições de desempenho | 7 cenários, com `benchmark-ips` |
| Duração medida da sessão | 49m04s, dos quais 28m perdidos com o enunciado errado |

## Ambiente

Ruby 3.4.10 (x64-mingw-ucrt) no Windows 11, RSpec 3.13, benchmark-ips 2.15.
Os números de desempenho deste relatório vieram desta máquina; em outra máquina
as proporções tendem a se manter, mas os valores absolutos não.

## O repositório

```
lib/            as soluções entregues
spec/           os testes
alternativas/   as outras formas de resolver + o benchmark
```

Para reproduzir tudo:

```sh
bundle install
bundle exec rspec
ruby alternativas/bench.rb
```
