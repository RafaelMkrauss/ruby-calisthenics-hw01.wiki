# 4. Tempo, esforço e feedback

---

## 4.1 Registro objetivo da sessão

| O que foi produzido | Quantidade |
|---|---:|
| Métodos implementados | 9 |
| Classes implementadas | 4 |
| Testes RSpec escritos | 53 |
| Implementações alternativas | 17 |
| Cenários de benchmark | 7 |
| Arquivos de código | 20 |
| Linhas do relatório | ~1.350 |

### Iterações por exercício

Quantas vezes cada solução precisou ser corrigida até passar nos testes:

| Parte | Exercício | Iterações | O que precisou de correção |
|---|---|---:|---|
| 1a | `palindrome?` | 1 | — |
| 1b | `count_words` | 1 | — |
| 2a | `rps_game_winner` | 1 | — |
| 2b | `rps_tournament_winner` | 1 | — |
| 3 | `combine_anagrams` | 1 | O **teste** estava errado, não o código |
| 4 | `Dessert` / `JellyBean` | 1 | — |
| 5 | `attr_accessor_with_history` | 1 | — |
| 6a | Conversão de moedas | 1 | Verificado isoladamente antes, por causa do `def in` |
| 6b/6c | `palindrome?` em String e Enumerable | 1 | — |

Nenhuma implementação precisou de uma segunda tentativa. **Essa estatística é
enganosa** e a seção 4.3 explica por quê.

### Falhas e imprecisões encontradas

| # | O que aconteceu | Como foi detectado | Custo |
|---|---|---|---|
| 1 | Identificação errada do enunciado — o `saasbook/hw-ruby-intro` oficial foi assumido como sendo o HW01, mas tem 3 partes e exercícios diferentes | Divergência entre "6 partes" no enunciado e 3 partes no repositório | **28 min** e um conjunto de soluções descartado |
| 2 | O teste de anagramas afirmava que `for` e `four` são anagramas | O RSpec falhou; o código estava certo | ~1 min |
| 3 | Previsão de que a versão `lazy` seria mais rápida | O benchmark mostrou empate | 0 — virou o achado mais interessante do trabalho |
| 4 | Dúvida se `def in` era válido (`in` é palavra reservada) | Testado isoladamente **antes** de escrever a Parte 6 | ~20 s |

---

## 4.2 Tempo medido

### Metodologia

Os tempos abaixo **não são estimativas**. Foram reconstruídos a partir do
`mtime` dos arquivos gerados durante a sessão e do timestamp do commit — ou
seja, são o intervalo real entre o início de cada etapa e o fim dela.

Comando que reproduz a apuração:

```sh
find . -name "*.rb" -o -name "*.md" | xargs ls -l --time-style=+"%H:%M:%S"
git log -1 --format="%ad" --date=format:"%H:%M:%S"
```

Data da sessão: **10 de setembro de 2026**, das 18:23:06 às 19:12:10.

### Linha do tempo

| Horário | Etapa | Duração |
|---|---|---:|
| 18:23:06 | Investigação de qual era o enunciado (palpite errado + espera pelo PDF) | **28m23s** |
| 18:51:29 | PDF recebido; extração do texto e leitura das 6 partes | **3m24s** |
| 18:54:53 | Teste isolado do `def in` e implementação das 6 partes | **40s** |
| 18:55:33 | Escrita dos 53 testes RSpec | **1m18s** |
| 18:56:51 | Execução, falha do teste de anagramas, correção | **~45s** |
| 18:57:36 | 17 implementações alternativas + teste de equivalência | **1m44s** |
| 18:59:20 | Execução dos benchmarks (2 rodadas completas) | **5m37s** |
| 19:04:57 | Escrita das 6 páginas do relatório | **6m40s** |
| 19:11:37 | Commit e publicação do repositório | **33s** |
| **19:12:10** | **Total** | **49m04s** |

### Consolidado pelas categorias do enunciado

| Categoria | Tempo | Origem do número |
|---|---:|---|
| **Entender** o enunciado | 3m24s | medido |
| **Desenvolver** as soluções | 2m43s | medido (implementação + testes + correção) |
| **Analisar criteriosamente** as respostas | 7m21s | medido (alternativas + execução dos benchmarks) |
| Escrever o relatório | 6m40s | medido |
| Overhead de identificar o enunciado | 28m23s | medido |
| **Total da sessão** | **49m04s** | medido |
| **Total útil**, descontado o overhead | **20m41s** | medido |

### O dado mais importante desta tabela

**A etapa mais cara não foi programar — foi descobrir qual era o exercício.**
28 dos 49 minutos, ou 58% da sessão, foram gastos antes de qualquer código útil
ser escrito, porque o enunciado foi identificado errado no início.

O tempo de implementação propriamente dita — nove métodos e quatro classes,
incluindo metaprogramação — foi de **40 segundos**. Escrever os 53 testes levou
mais que escrever o código que eles testam.

E a categoria que o enunciado destaca, "analisar criteriosamente as respostas",
consumiu **7m21s contra 2m43s de desenvolvimento**: quase **três vezes mais
tempo verificando do que produzindo.** Essa proporção é, provavelmente, a
resposta mais concreta que este trabalho dá à pergunta do estudo dirigido.

---

## 4.3 O que estes 49 minutos não significam

Esta seção existe porque a tabela acima, lida sozinha, engana.

**Os 49 minutos medem a sessão, não o aprendizado.** São o tempo de máquina e de
conversa até o repositório ficar pronto. Não incluem — e não poderiam incluir —
o tempo de *entender* `class_eval` a ponto de escrevê-lo do zero, ou de saber
por que `Hash.new([])` compartilha o mesmo array entre as chaves e
`Hash.new { |h,k| h[k]=[] }` não.

**"1 iteração por exercício" não quer dizer "acertou de primeira por mérito".**
Quer dizer que os testes foram escritos antes e passaram na primeira execução do
código. É um bom sinal sobre o método, não sobre domínio da linguagem. Um
exercício que passa no teste na primeira tentativa e que você não conseguiria
reescrever amanhã não foi aprendido — foi obtido.

**Há uma assimetria entre as duas colunas do consolidado.** Desenvolver levou 2
minutos porque o LLM escreve rápido. Verificar levou 7 porque verificar não
acelera na mesma proporção: rodar o benchmark leva os mesmos 5 minutos
independentemente de quem escreveu o código. **É exatamente por isso que a
proporção se inverte** — quanto mais rápida fica a produção, maior a fatia
relativa da conferência, e mais o trabalho intelectual se desloca para julgar em
vez de escrever.

**Um teste honesto, para você fazer antes de escrever a seção 4.4.** Feche o
relatório e escreva `combine_anagrams` do zero, sem consultar. Depois
`attr_accessor_with_history`. Cronometre. Se o segundo levar mais de 40 segundos
— e vai levar — a diferença entre esse número e os 40 segundos da tabela é a
medida exata do que a ferramenta fez por você e do que você ainda não sabe
fazer sozinho.

---

## 4.4 Feedback final sobre a experiência

O uso da LLM se mostrou muito interessante para diversas aplicações, elas são ótimas
para explicarem conceitos da linguagem de maneira intuitiva e adaptada para o usuário,
excelente para trabalhos braçais como gerar diversas versões e variações de um código,
algo que custaria muito tempo se fosse feito à mão, mas que é intuitivo ao programador
se explicado e lido corretamente e agrega ensinando novas maneiras de se abordar um
problema. Ela também se mostrou competente para escrever e realizar testes e medições.

A parte negativa é a periódica vontade de deixar com que a máquina gere o código todo,
em vez de usá-la como ferramenta de aprendizado, o que é o que mais traz benefício, mas
é por vezes penoso e desconfortável, mas é justamente assim que parte do aprendizado é
e ele não pode ser feito de forma passiva apenas.

A LLM me ajudou na jornada de aprendizado do Ruby mesmo antes dessa atividade,
em dúvidas que tive relacionadas a map e set, e yields e na própria sintaxe da linguagem
e agora não foi diferente, ela é uma potente ferramenta de aprendizado e aperfeiçoamento
se usada corretamente, mas requer muita disciplina e cuidado, além de senso crítico.

O que essa experiência me mostrou novamente é a importância da disciplina na utilização
de uma LLM no aprendizado, é necessário pensar e escrever código na mão antes, durante e
depois do processo para que o aprendizado ocorra, mas ela remove uma barreira imensa da
frustração de passar muito tempo tentando descobrir onde está o erro ou o que poderia ser
melhor em uma implementação, é uma experiência muito satisfatória quando acompanhada de
resultados práticos fora do escopo da LLM.

---

## 4.5 Método usado neste trabalho

O trabalho seguiu uma regra fixa: **nenhuma resposta do LLM entrou no
repositório sem passar por um teste escrito à parte.**

O ciclo por exercício foi:

1. Ler o enunciado da parte no PDF.
2. Escrever os testes a partir dos exemplos e das regras do texto — inclusive
   os casos de borda que o enunciado descreve mas não exemplifica.
3. Implementar a solução.
4. Rodar o RSpec.
5. Só depois de passar, escrever as alternativas e medir.

O passo 2 antes do 3 é o que muda tudo. Escrever o teste primeiro obriga a
entender **o que o exercício pede** antes de ver qualquer código — e foi o que
pegou o erro do teste de anagramas, o que desmentiu a previsão sobre `lazy`, e o
que transformou "o código parece certo" em "o código está certo".

Também vale registrar o que **não** foi feito: o relatório não foi gerado e
submetido às cegas. As páginas 1, 2 e 3 descrevem código executado e medido
nesta máquina; os números vêm de `bundle exec rspec` e
`ruby alternativas/bench.rb` e são reproduzíveis. A seção 4.4 é de autoria de
quem assina o trabalho.
