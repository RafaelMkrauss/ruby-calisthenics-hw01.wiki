# 5. O LLM como ferramenta de aprendizado

Esta página responde ao tema do estudo dirigido — *como um LLM pode promover o
aprendizado e o desenvolvimento de aplicações Ruby* — a partir do que
efetivamente aconteceu ao resolver este homework, incluindo os erros.

Ferramenta usada: **Claude Opus 5**, via Claude Code, com acesso ao terminal
para executar Ruby e RSpec durante a conversa.

---

## 5.1 Onde o LLM foi genuinamente útil

**Explicação sob demanda, no ponto exato da dúvida.** A diferença em relação à
documentação não é a qualidade da explicação — `ruby-doc.org` explica
`method_missing` bem. É que a explicação chega *no contexto do código que está
na tela*, respondendo à dúvida específica em vez de à dúvida genérica. Perguntar
"por que preciso de `respond_to_missing?` se `method_missing` já funciona"
recebe uma resposta sobre **este** código, não sobre o conceito em abstrato.

**Gerar variações que ninguém escreveria à mão.** As 17 implementações
alternativas da [página 3](03-Implementacoes-Alternativas) são o coração do
relatório, e escrever cinco versões de `count_words` só para comparar é
exatamente o tipo de trabalho que se abandona por tédio. O LLM produz as cinco
em segundos, e o esforço se desloca de *escrever* para *comparar* — que é a
parte onde se aprende.

**Conhecimento de idiomas da linguagem.** Coisas como `each_with_object`
existir precisamente para resolver o problema de `reduce` com `merge`, ou
`to_enum(:each) unless block_given?` ser o idioma padrão, não estão em nenhum
tutorial introdutório. São o tipo de coisa que normalmente se aprende em code
review com alguém mais experiente — e é o que mais aproxima o LLM de um par de
programação de verdade.

**Traduzir enunciado antigo para linguagem atual.** O PDF é de uma versão
anterior de Ruby. Detalhes como `def healthy? = @calories < 200` (sintaxe de
método de uma linha, Ruby 3.0+) ou `sub(/s\z/, '')` em vez de `/s$/` vêm de
saber o que mudou na linguagem.

---

## 5.2 Onde o LLM errou — quatro casos concretos

Estes casos importam mais que os acertos, porque são o que define como usar a
ferramenta.

### Caso 1 — O erro mais caro: resolver o exercício errado

Antes de qualquer código, era preciso saber **qual** era o Homework 01. O modelo
pesquisou, encontrou o `saasbook/hw-ruby-intro` — o repositório oficial do livro
usado na disciplina — e começou a trabalhar em cima dele: clonou, resolveu as
três partes, rodou a suíte oficial, 34 testes passando.

Era o exercício errado. O HW01 real é o **Ruby Calisthenics**, um PDF de outra
universidade com seis partes e exercícios completamente diferentes.

Custo: **28 minutos dos 49 da sessão** — 58% do tempo total — e um conjunto
inteiro de soluções descartado.

O que torna este o caso mais instrutivo dos quatro:

- **O erro não foi de programação, foi de premissa.** O código produzido estava
  correto e passava nos testes oficiais. Estava correto para a pergunta errada.
- **A evidência contrária estava disponível desde o início.** O enunciado dizia
  "Partes 01 a 06" e o repositório encontrado tinha 3 partes. A contradição foi
  percebida, mas o trabalho continuou em paralelo em vez de parar.
- **Nenhum teste pega esse tipo de erro.** Os 34 exemplos passando davam uma
  sensação de progresso que era completamente falsa. Verificação executável
  confirma que o código faz o que os testes dizem — não que os testes descrevem
  o problema certo.

A correção veio de fora: a pergunta direta "qual é o enunciado das partes 4 a 6?"
e o envio do PDF. **A única defesa contra este tipo de erro é conferir o
enunciado com a fonte original antes de começar**, e não há atalho automatizável
para isso.

### Caso 2 — Um teste errado, com aparência perfeita

Ao escrever o teste da Parte 3, o modelo produziu:

```ruby
esperado = [%w[cars racs scar], %w[for four], %w[potatoes], %w[creams scream]]
```

`for` e `four` **não são anagramas** — têm 3 e 4 letras. O próprio PDF mostra o
resultado correto, com os dois em grupos separados. O erro passou por cima de um
exemplo explícito do enunciado.

O que torna este caso instrutivo:

- **O código estava certo.** Só o teste estava errado.
- **O erro é invisível na leitura.** `for` e `four` *parecem* anagramas — são
  parecidos, começam igual, têm as mesmas letras exceto uma. Um humano revisando
  o teste sem contar as letras deixaria passar.
- **Só o RSpec pegou.** Nenhuma quantidade de releitura teria encontrado isso
  com a mesma confiabilidade de executar.

Se os testes tivessem sido gerados *e* aceitos sem execução, o repositório teria
um teste falso — que é pior que nenhum teste, porque dá confiança sem base.

### Caso 3 — Uma previsão de desempenho que não se sustentou

Ao propor a versão `lazy` da [página 3](03-Implementacoes-Alternativas), o
raciocínio apresentado foi: se só o primeiro grupo é consumido, a versão
preguiçosa evita calcular o resto e deve ser muito mais rápida.

A medição deu **empate** (43,6 contra 37,2 i/s, dentro da margem de erro).

O motivo, olhando o código com atenção: o `group_by` **dentro** do `Enumerator`
materializa todos os grupos antes de emitir o primeiro. A preguiça está na
entrega, não na produção. O raciocínio estava certo *em geral* e errado *neste
código* — e essa é a forma mais perigosa de erro, porque a explicação continua
soando convincente depois de você já ter visto o resultado contrário.

### Caso 4 — Uma dúvida legítima, resolvida por experimento

`in` é palavra reservada em Ruby (`for x in y`, `case/in`). A Parte 6 pede
`5.dollars.in(:euros)`, o que exige `def in`. Não havia certeza de que o parser
aceitaria.

Aqui o comportamento foi o correto: em vez de afirmar, o método foi testado
isoladamente em um arquivo de 20 linhas, antes de escrever o resto da parte.
Funcionou — mas o valor está no procedimento, não no resultado. **A diferença
entre "acho que funciona" e "rodei e funciona" é a diferença entre estudar e
adivinhar**, e vale igualmente para o humano e para a máquina.

---

## 5.3 O padrão por trás dos quatro casos

Cruzando os acertos e os erros, aparece uma divisão consistente:

| O LLM é confiável em… | O LLM é pouco confiável em… |
|---|---|
| Sintaxe e idiomas da linguagem | Aritmética e contagem em casos concretos (`for` × `four`) |
| O que um método da biblioteca padrão faz | Prever desempenho de um código específico |
| Traduzir entre versões da linguagem | Afirmar que a complexidade teórica se traduz em velocidade real |
| Gerar variações de uma solução conhecida | Saber quando a própria explicação não se aplica ao caso |
| Encontrar material parecido com o que se procura | Perceber que o material encontrado **não é** o que se procurava |

O padrão: **é forte no que é padrão e fraco no que é particular.** Quanto mais a
resposta depende de calcular sobre os dados específicos do problema — em vez de
recuperar uma estrutura conhecida — mais alta a chance de erro plausível.

A última linha da tabela é a mais cara das quatro. O Caso 1 não foi um erro de
código: foi aceitar um enunciado parecido como se fosse o enunciado. Um LLM
otimiza para a resposta mais provável, e "o repositório oficial do livro da
disciplina" é uma resposta muito provável para "onde está o Homework 01" — só que
estava errada, e custou 58% do tempo da sessão.

E "plausível" é a palavra que importa. Nenhum dos quatro erros pareceu errado. Um
erro óbvio é inofensivo; um erro convincente entra no trabalho.

---

## 5.4 A medição como árbitro

O resultado mais surpreendente do trabalho inteiro está no Eixo 6 da
[página 3](03-Implementacoes-Alternativas):

| `palindrome?` em 4.000 caracteres | i/s | Objetos alocados |
|---|---:|---:|
| Regex + `reverse` (proibida de ter loops) | **42.089** | **9** |
| Dois ponteiros (O(n) tempo, O(1) espaço) | 1.406 | 4.006 |

A solução que qualquer curso de algoritmos chamaria de "otimizada" — dois
ponteiros, sem alocar a string invertida, parando no primeiro caractere
diferente — é **trinta vezes mais lenta** e aloca 4.006 objetos contra 9.

Nem eu nem o LLM previmos isso. A explicação só apareceu depois de medir: em
Ruby, `gsub` e `reverse` rodam em C, enquanto o `while` roda no interpretador e
cada `t[i]` aloca uma String nova de um caractere. A constante importa mais que
a complexidade nessa escala.

Isso reposiciona a restrição do enunciado. "Sem loops" parecia uma limitação
artificial para forçar o uso de regex. Medindo, é o conselho certo: **em Ruby,
otimizar geralmente significa escrever menos Ruby, não escrever Ruby mais
esperto.**

Igualmente instrutivo é o Eixo 5, onde `class_eval` com string perde por 4,96×
na definição e ganha por 1,62× no uso. Nenhuma das duas versões é "a melhor" —
a resposta depende de quantas vezes o código é definido versus chamado. Uma
pergunta como "qual é melhor, `class_eval` ou `define_method`?" não tem resposta
sem medir, e um LLM que responde com confiança a essa pergunta está inventando.

**A conclusão metodológica:** um benchmark de dez linhas resolveu, em segundos,
discussões que nem eu nem o modelo conseguiríamos resolver por raciocínio. E o
custo de rodar é tão baixo que não medir é uma escolha, não uma limitação.

---

## 5.5 O que isso sugere sobre estudar com LLM

O risco não é o LLM errar. É que **a resposta certa e a errada chegam com a
mesma fluência**. Não há hesitação, tom de dúvida ou qualidade de escrita que
distinga o teste correto do teste que trocou `four` por anagrama de `for`. O
sinal que existiria numa conversa com um colega — "acho que…", "não tenho
certeza" — não é confiável aqui.

Daí a regra adotada neste trabalho: **nenhuma resposta entra sem passar por uma
verificação executável.** Na prática:

0. **Confirmar qual é o enunciado, com a fonte original na mão.** Este passo foi
   pulado, e custou 28 dos 49 minutos da sessão. Nenhum teste o substitui.
1. Ler o enunciado.
2. **Escrever os testes antes de pedir o código.** Isso obriga a entender o que
   o exercício pede, e produz um verificador independente da resposta.
3. Pedir a implementação.
4. Executar.
5. Quando a discussão for sobre desempenho, medir em vez de argumentar.

O passo 2 é o que separa "usar LLM para aprender" de "usar LLM para entregar".
Escrever o teste primeiro força a articular o problema com precisão — que é
exatamente a parte cognitiva que se perde ao pedir a solução direto. Depois
disso, o código gerado vira uma hipótese a ser verificada, não uma resposta a
ser copiada.

Vale notar que o próprio enunciado deste estudo dirigido já está construído
sobre essa ideia. Pedir **implementações alternativas com vantagens e
desvantagens** (item 3) é uma exigência que não se cumpre copiando: é preciso
escolher, justificar e — como este trabalho mostrou — às vezes medir para
descobrir que a justificativa intuitiva estava errada. O item 3 é o antídoto do
item 1.

---

## 5.6 Uma ressalva sobre este relatório

As páginas 1, 2 e 3 descrevem código que foi **executado e medido** nesta
máquina: 53 testes RSpec passando e 7 cenários de benchmark, todos reproduzíveis
com `bundle exec rspec` e `ruby alternativas/bench.rb`. Os números não são
estimativas nem citações.

Os tempos da [página 4](04-Tempo-Esforco-e-Feedback) também são medidos, e não
estimados: foram reconstruídos a partir dos `mtime` dos arquivos gerados durante
a sessão e do timestamp do commit, com a metodologia descrita lá.

A exceção é a seção 4.4, o feedback final: é de autoria de quem assina o
trabalho, e trata do julgamento pessoal sobre a experiência — que nenhuma
ferramenta pode reportar por outra pessoa.
