# 1. Resolução dos exercícios

Todo o código desta página está em `lib/` no repositório e é coberto pelos
testes em `spec/`. Estado atual: **53 exemplos, 0 falhas**.

---

## Parte 1 — Fun with strings

### (a) `palindrome?`

O enunciado impõe uma restrição forte: **sem loops nem iteração de nenhum tipo**.
Isso elimina `while`, `for`, `each` e até `map`, e obriga a resolver o problema
com transformação de string.

```ruby
def palindrome?(string)
  string.downcase.gsub(/\W/, '').then { |limpa| limpa == limpa.reverse }
end
```

Três operações encadeadas: baixa a caixa, remove tudo que não é caractere de
palavra (`\W` é a negação de `\w`, que cobre letras, dígitos e `_`), e compara o
resultado com ele mesmo invertido.

O `.then` existe só para dar um nome ao valor intermediário sem precisar de uma
variável local — sem ele, seria preciso repetir `downcase.gsub(...)` duas vezes
ou quebrar a cadeia. É o `yield_self`, disponível desde o Ruby 2.6.

### (b) `count_words`

```ruby
def count_words(string)
  contagem = Hash.new(0)
  string.downcase.scan(/\w+/).each { |palavra| contagem[palavra] += 1 }
  contagem
end
```

`Hash.new(0)` cria um hash cujo valor default é zero. Sem isso,
`contagem[p] += 1` quebraria na primeira ocorrência de cada palavra, porque
`nil + 1` é erro. Com ele, toda chave nova já "existe" valendo 0.

`scan(/\w+/)` devolve direto o array de palavras — resolve de uma vez o `\b`
(fronteira de palavra) que o enunciado sugere e o descarte da pontuação.

---

## Parte 2 — Rock-Paper-Scissors

### (a) `rps_game_winner`

```ruby
BEATS = { 'R' => 'S', 'S' => 'P', 'P' => 'R' }.freeze

def rps_game_winner(game)
  raise WrongNumberOfPlayersError unless game.length == 2

  jogador1, jogador2 = game
  jogada1 = jogador1[1].upcase
  jogada2 = jogador2[1].upcase

  unless BEATS.key?(jogada1) && BEATS.key?(jogada2)
    raise NoSuchStrategyError
  end

  BEATS[jogada2] == jogada1 ? jogador2 : jogador1
end
```

A decisão inteira do jogo cabe em uma tabela de três entradas. A alternativa
óbvia seria um encadeamento de `if`s cobrindo os nove pares possíveis; a tabela
troca esses nove ramos por uma consulta.

O detalhe que resolve o empate de graça: o segundo jogador só vence se a jogada
dele derrota a do primeiro. Empate cai no `else` e o primeiro ganha — que é
exatamente o que o enunciado pede, sem precisar de um caso separado.

`BEATS.key?` faz duas coisas ao mesmo tempo: valida a jogada e serve de tabela.
Uma jogada inválida simplesmente não é chave do hash.

### (b) `rps_tournament_winner`

```ruby
def rps_tournament_winner(tournament)
  return tournament if tournament.first.is_a?(String)

  rps_game_winner([rps_tournament_winner(tournament[0]),
                   rps_tournament_winner(tournament[1])])
end
```

Um torneio é uma árvore binária, então a solução natural é recursiva. A única
sutileza é o caso base: como distinguir um jogador de uma partida?

- Um jogador é `["Kristen", "P"]` — o primeiro elemento é uma **String**.
- Uma partida é `[[...], [...]]` — o primeiro elemento é um **Array**.

Um teste de tipo em um elemento resolve, e funciona em qualquer profundidade de
aninhamento, que é o que o enunciado exige.

---

## Parte 3 — Anagramas

```ruby
def combine_anagrams(words)
  words.group_by { |palavra| palavra.downcase.chars.sort }.values
end
```

A ideia central: duas palavras são anagramas se, ordenando suas letras,
chega-se à mesma sequência. Essa sequência ordenada vira a **assinatura** da
palavra.

`group_by` recebe um bloco, aplica em cada elemento e monta um hash
`assinatura => [palavras com essa assinatura]`. `.values` descarta as
assinaturas e devolve só os grupos.

O `downcase` entra na assinatura, e não na saída — por isso a caixa é ignorada
na classificação mas preservada no resultado, como o enunciado pede.

> **Um erro que o LLM cometeu aqui.** Ao escrever o teste, o modelo colocou
> `for` e `four` no mesmo grupo. Não são anagramas — têm 3 e 4 letras. O código
> estava certo e o **teste** é que estava errado. O caso está detalhado na
> [página 5](05-O-LLM-como-Ferramenta).

---

## Parte 4 — OO básica

```ruby
class Dessert
  attr_accessor :name, :calories

  def initialize(name, calories)
    @name     = name
    @calories = calories
  end

  def healthy?
    @calories < 200
  end

  def delicious?
    true
  end
end

class JellyBean < Dessert
  attr_accessor :flavor

  def initialize(name, calories, flavor)
    super(name, calories)
    @flavor = flavor
  end

  def delicious?
    flavor != 'black licorice'
  end
end
```

`attr_accessor` gera getter e setter para cada símbolo — é a primeira aparição
de metaprogramação no homework, e prepara a Parte 5, que pede exatamente para
reimplementá-lo.

`super(name, calories)` chama o construtor da superclasse com os argumentos
indicados. Sem os parênteses, `super` sozinho repassaria **todos** os argumentos
recebidos, incluindo `flavor`, e `Dessert#initialize` reclamaria de aridade.

`JellyBean#delicious?` sobrescreve o método herdado. É polimorfismo em uso: quem
chama `delicious?` não precisa saber com qual das duas classes está falando.

---

## Parte 5 — `attr_accessor_with_history`

```ruby
class Class
  def attr_accessor_with_history(attr_name)
    attr_name = attr_name.to_s
    attr_reader attr_name

    class_eval %Q{
      def #{attr_name}=(valor)
        @#{attr_name}_history = [nil] unless defined?(@#{attr_name}_history) && @#{attr_name}_history
        @#{attr_name} = valor
        @#{attr_name}_history << valor
      end

      def #{attr_name}_history
        @#{attr_name}_history ||= [nil]
      end
    }
  end
end
```

Três ideias empilhadas:

**Classes são objetos.** `Foo` é uma instância de `Class`. Reabrir `Class` e
definir um método de instância nela faz esse método ficar disponível para ser
chamado no corpo de qualquer classe — que é exatamente como `attr_accessor`
funciona.

**`class_eval` avalia código no contexto de quem chamou.** A string é montada
por interpolação, com o nome real do atributo, e depois compilada dentro da
classe que chamou. Definir `bar=` e `bar_history` na classe certa sai de graça.

**O histórico mora no objeto.** `@bar_history` é variável de instância, então
cada objeto tem o seu — o enunciado exige isso explicitamente, e é o que o teste
`mantem historico separado por instancia` verifica.

O getter usa `||= [nil]` para que `bar_history` devolva um Array mesmo antes de
qualquer atribuição, como o enunciado pede.

---

## Parte 6 — Metaprogramação, classes abertas e duck typing

### (a) Conversão de moedas

```ruby
class Numeric
  CURRENCIES = { 'dollar' => 1.0, 'euro' => 1.292,
                 'rupee' => 0.019, 'yen' => 0.013 }.freeze

  def method_missing(nome, *args, &bloco)
    moeda = Numeric.singularizar(nome)
    CURRENCIES.key?(moeda) ? self * CURRENCIES[moeda] : super
  end

  def respond_to_missing?(nome, incluir_privados = false)
    CURRENCIES.key?(Numeric.singularizar(nome)) || super
  end

  def in(moeda)
    nome = Numeric.singularizar(moeda)
    raise ArgumentError, "moeda desconhecida: #{moeda}" unless CURRENCIES.key?(nome)

    self / CURRENCIES[nome]
  end

  def self.singularizar(nome)
    nome.to_s.sub(/s\z/, '')
  end
end
```

`5.dollars` não existe como método. Ruby, antes de levantar `NoMethodError`,
chama `method_missing` com o nome que foi tentado — e é aí que a conversão
acontece.

O truque que faz `.in` funcionar: **todo valor é normalizado para dólares**.
`5.dollars` devolve `5.0` (já em dólares) e `.in(:euros)` só divide pela cotação
do euro. Sem essa normalização, seria preciso carregar a moeda de origem junto
com o número, o que exigiria uma classe `Money` em vez de um `Float`.

Dois detalhes que o enunciado não pede, mas que separam código que funciona de
código correto:

- **`respond_to_missing?`** — sem ele, `5.respond_to?(:dollars)` responderia
  `false` mesmo com o método funcionando, e `5.method(:dollars)` falharia.
  Sempre que se implementa `method_missing`, implementa-se este também.
- **O `super` no `else`** — sem ele, `5.qualquer_coisa` devolveria `nil` em
  silêncio em vez de levantar `NoMethodError`. Um erro de digitação viraria um
  bug mudo em qualquer código que use números.

Uma observação sobre `def in`: `in` é palavra reservada em Ruby (`for x in y`,
e o casamento de padrões `case/in`). Definir um método com esse nome funciona
porque, depois de `def`, o parser espera um nome de método, e a chamada
`valor.in(:euros)` é inequívoca por causa do ponto e dos parênteses. Foi a
primeira coisa que testei isoladamente antes de escrever o resto.

### (b) e (c) `palindrome?` como método de instância

```ruby
class String
  def palindrome?
    downcase.gsub(/\W/, '').then { |limpa| limpa == limpa.reverse }
  end
end

module Enumerable
  def palindrome?
    lista = to_a
    lista == lista.reverse
  end
end
```

São duas definições porque **String não é Enumerable** em Ruby desde a versão
1.9 — `"abc".each` não existe. Uma implementação só não cobriria os dois casos.

Reabrir `Enumerable` faz `palindrome?` valer para Array, Range, Set, Hash e
qualquer classe que inclua o módulo — inclusive classes que ainda nem foram
escritas. É duck typing: o método só exige que o objeto saiba responder `to_a`.

Em `Hash`, `to_a` devolve pares `[chave, valor]`, então `palindrome?` não faz
sentido semântico — mas também não quebra, que é o que o enunciado pede.

---

## Os testes

O enunciado não fornece suíte de testes. Os 53 exemplos em `spec/` foram
escritos a partir dos exemplos e das regras do PDF, incluindo casos de borda que
o enunciado descreve em texto mas não exemplifica:

| Caso de borda | Onde o enunciado menciona |
|---|---|
| `palindrome?('')` e `palindrome?('!!!')` | implícito em "ignorando caracteres não-palavra" |
| Empate no pedra-papel-tesoura | "se ambos usarem a mesma estratégia, o primeiro vence" |
| Jogada em minúsculo | "case-insensitive" |
| `bar_history` antes de qualquer atribuição | "deve sempre retornar um Array" |
| Histórico separado por instância | o exemplo com dois `Foo.new` |
| Vários atributos na mesma classe | o exemplo `SomeOtherClass` |
| `palindrome?` em Hash | "não precisa fazer sentido, mas não deve dar erro" |
| Singular e plural nas moedas | "1.dollar.in(:rupees) e 10.rupees.in(:euro)" |

Há ainda um teste incomum, que verifica a **restrição** e não o
comportamento — o enunciado proíbe iteração na Parte 1(a), e isso é verificável:

```ruby
it 'nao usa loop nem iteracao (exigencia do enunciado)' do
  fonte = File.read(File.expand_path('../lib/part1_strings.rb', __dir__))
  corpo = fonte[/def palindrome\?.*?^end/m]
  expect(corpo).not_to match(/\b(for|while|until|each|map|loop)\b/)
end
```
