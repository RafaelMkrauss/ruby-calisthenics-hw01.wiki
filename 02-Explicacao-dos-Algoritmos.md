# 2. Explicação das estruturas e dos algoritmos

A [página 1](01-Resolucao-dos-Exercicios) mostra cada solução isoladamente. Esta
aqui olha para o que atravessa o homework inteiro: as estruturas de Ruby que
aparecem repetidamente e o custo dos algoritmos escolhidos.

---

## Complexidade das soluções

| Método | Complexidade | Estrutura que domina o custo |
|---|---|---|
| `palindrome?` | O(n) | `gsub` + `reverse`, ambos em C |
| `count_words` | O(n) | uma passada de `scan`, inserção O(1) no Hash |
| `rps_game_winner` | O(1) | consulta em hash de 3 entradas |
| `rps_tournament_winner` | O(n) | visita cada nó da árvore uma vez |
| `combine_anagrams` | O(n · k log k) | ordenar as k letras de cada uma das n palavras |
| `Dessert#healthy?` | O(1) | comparação |
| `attr_accessor_with_history` | O(1) por atribuição | `Array#<<` amortizado |
| `Numeric#method_missing` | O(1) | consulta em hash + uma regex curta |
| `Enumerable#palindrome?` | O(n) | `to_a` + `reverse` + comparação |

Em `combine_anagrams`, o `k log k` é a ordenação das letras. Para palavras
reais, `k` é pequeno e constante na prática, então o comportamento observado é
linear no número de palavras — o benchmark da
[página 3](03-Implementacoes-Alternativas) confirma isso.

---

## Bloco: a estrutura mais frequente do homework

Um bloco é um pedaço de código passado como argumento. Aparece em quase toda
solução:

```ruby
palavras.group_by { |p| p.downcase.chars.sort }
scan(/\w+/).each { |palavra| contagem[palavra] += 1 }
string.gsub(/\W/, '').then { |limpa| limpa == limpa.reverse }
```

O que o bloco muda em relação a um loop: **quem controla a iteração é o método,
não quem chama**. `each` sabe percorrer a coleção; o bloco só diz o que fazer
com cada elemento. Isso é o que permite trocar `each` por `map`, `select` ou
`group_by` sem reescrever a lógica de percurso.

Do lado de quem **recebe** o bloco, `yield` o executa:

```ruby
def cada_grupo(palavras)
  return to_enum(:cada_grupo, palavras) unless block_given?

  palavras.group_by { |p| p.downcase.chars.sort }.each_value { |grupo| yield grupo }
end
```

O `return to_enum(...) unless block_given?` é o idioma padrão de Ruby: se
ninguém passou bloco, devolve um Enumerator em vez de estourar. É o que faz
`array.each` sem bloco funcionar.

Blocos também são **closures** — capturam o escopo onde foram escritos. É isso
que faz a versão com `define_method` da Parte 5 funcionar sem interpolar strings:

```ruby
def attr_accessor_with_history_block(attr_name)
  ivar = :"@#{attr_name}"          # variável local
  define_method(:"#{attr_name}=") do |valor|
    instance_variable_set(ivar, valor)   # o bloco ainda enxerga 'ivar'
  end
end
```

`ivar` sobrevive ao fim do método porque o bloco a capturou.

---

## Hash: três usos diferentes no mesmo homework

**Como acumulador com default** (Parte 1b):

```ruby
Hash.new(0)              # toda chave nova vale 0
Hash.new { |h, k| h[k] = [] }   # toda chave nova vale um array novo
```

A diferença importa: `Hash.new([])` compartilharia **o mesmo array** entre todas
as chaves, e todos os grupos acabariam iguais. Com bloco, cada chave ganha um
array próprio. É uma pegadinha clássica de Ruby.

**Como tabela de decisão** (Parte 2a):

```ruby
BEATS = { 'R' => 'S', 'S' => 'P', 'P' => 'R' }.freeze
```

Substituir ramos condicionais por consulta em tabela é uma técnica geral: os
nove pares possíveis de jogadas viram três entradas, e acrescentar uma jogada
nova (o clássico "lizard, Spock") custaria duas linhas em vez de reescrever a
cadeia de `if`s.

**Como agrupador** (Parte 3): `group_by` constrói o hash internamente e devolve
só os valores.

O `.freeze` congela a constante. Sem ele, Ruby só emite um aviso quando alguém
reatribui a constante — mas não impede que o conteúdo seja modificado.

---

## Enumerable: um método em troca de cinquenta

`Enumerable` é o exemplo mais claro de mixin no homework. Uma classe que define
`each` e inclui o módulo ganha `map`, `select`, `reject`, `count`, `min`, `max`,
`sort_by`, `group_by`, `reduce`, `first`, `take`, `zip`, `lazy` — dezenas de
métodos, todos implementados em cima de `each`.

```ruby
class GruposDeAnagramas
  include Enumerable

  def each
    return to_enum(:each) unless block_given?

    @palavras.group_by { |p| p.downcase.chars.sort }.each_value { |g| yield g }
  end
end
```

Com esse único método definido:

```ruby
grupos.count                      # funciona
grupos.select { |g| g.size > 1 }  # funciona
grupos.map(&:size)                # funciona
grupos.first                      # funciona
```

Isso é composição sobre herança levada ao extremo, e é o argumento central a
favor de mixins discutido na [página 3](03-Implementacoes-Alternativas).

---

## Expressões regulares

O homework usa três construções, cada uma com um papel:

| Construção | Significado | Onde |
|---|---|---|
| `\w` | caractere de palavra: `[a-zA-Z0-9_]` | `scan(/\w+/)` em `count_words` |
| `\W` | a negação de `\w` | `gsub(/\W/, '')` em `palindrome?` |
| `\z` | fim absoluto da string | `sub(/s\z/, '')` nas moedas |

E três métodos diferentes que as consomem:

- `gsub(regex, '')` — **remove** tudo que casa. Usado para limpar a string.
- `scan(regex)` — **extrai** todas as ocorrências como array. Usado para
  quebrar o texto em palavras.
- `sub(regex, '')` — remove **a primeira** ocorrência. Usado para singularizar
  `dollars` → `dollar`.

Um detalhe que vale registrar: usei `\z` e não `$` na singularização. Em Ruby,
`$` casa fim de **linha**, não fim de string — em `"dollars\nfoo"`, `/s$/`
casaria no meio. `\z` é fim absoluto. Em entrada controlada dá no mesmo; em
entrada vinda de fora, é a diferença entre um bug e nenhum.

---

## O modelo de objetos

Três fatos de Ruby que o homework explora, em ordem de estranheza:

**1. Tudo é objeto, inclusive as classes.** `Foo` é uma instância de `Class`.
Por isso `class Class; def attr_accessor_with_history; end; end` funciona: está
se definindo um método de instância numa classe cujas instâncias são classes.

**2. Classes são abertas.** `class String` num arquivo qualquer não cria uma
String nova — reabre a que já existe e acrescenta o método. É o que permite
`"foo".palindrome?` na Parte 6. Poder e perigo na mesma construção: o método
passa a existir em toda String do programa, incluindo dentro de bibliotecas de
terceiros.

**3. Nomes de método são resolvidos em tempo de execução.** Se o método não
existe, Ruby chama `method_missing` antes de desistir. É o que faz `5.dollars`
funcionar sem que ninguém tenha escrito `def dollars`.

A ordem de busca é a **cadeia de ancestrais**, visível com `ancestors`:

```ruby
JellyBean.ancestors
# => [JellyBean, Dessert, Object, Kernel, BasicObject]
```

Ruby percorre essa lista da esquerda para a direita e usa a primeira definição
que encontrar. Módulos incluídos entram na cadeia logo depois da classe que os
incluiu — e o **último** `include` fica mais perto do início, o que explica por
que, na versão com mixins da Parte 4, `Flavored` vence `Delicious`.

---

## As três ferramentas de metaprogramação, comparadas

| Ferramenta | O que recebe | Quando o código é compilado | Onde aparece |
|---|---|---|---|
| `attr_accessor` | símbolos | na definição da classe | Parte 4 |
| `class_eval` | uma **string** | em tempo de execução, ao avaliar | Parte 5 |
| `define_method` | um **bloco** | na definição, o bloco vira método | alternativa da Parte 5 |
| `method_missing` | — | nunca; intercepta a chamada | Parte 6a |

A diferença entre `class_eval` com string e `define_method` com bloco é o
assunto central da [página 3](03-Implementacoes-Alternativas), e tem uma
consequência de desempenho que eu não teria adivinhado sem medir.
