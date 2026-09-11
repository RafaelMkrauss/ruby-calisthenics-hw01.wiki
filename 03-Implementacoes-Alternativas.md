# 3. Implementações alternativas

Cada exercício foi reescrito de várias formas para comparar paradigmas,
estruturas de dados e recursos da linguagem. **17 implementações alternativas**,
todas em `alternativas/`.

## Antes de comparar: provar que são a mesma coisa

Comparar desempenho de implementações que não fazem exatamente a mesma coisa não
significa nada. Por isso existe `spec/alternativas_spec.rb`, que verifica a
equivalência antes de qualquer medição:

```ruby
it 'as 5 versoes de count_words concordam' do
  TEXTOS.each do |texto|
    resultados = CountWords::IMPLEMENTACOES.map { |m| CountWords.send(m, texto) }
    expect(resultados.uniq.size).to eq(1), "divergiram em #{texto.inspect}"
  end
end
```

As medições vieram de `alternativas/bench.rb`, com a gem `benchmark-ips`
(iterações por segundo, com aquecimento e margem de erro). Ruby 3.4.10, Windows
11. **Os valores absolutos são desta máquina; as proporções é que interessam.**

---

## Eixo 1 — Funcional × imperativo

Cinco versões de `count_words`, do estilo mais imperativo ao mais funcional:

```ruby
# 1. Imperativa: acumulador externo, estado mutável explícito
def imperativa(texto)
  contagem = Hash.new(0)
  texto.downcase.scan(/\w+/).each { |p| contagem[p] += 1 }
  contagem
end

# 2. Funcional com método pronto
def tally(texto)
  texto.downcase.scan(/\w+/).tally
end

# 3. each_with_object: o acumulador viaja no bloco
def each_with_object(texto)
  texto.downcase.scan(/\w+/).each_with_object(Hash.new(0)) { |p, h| h[p] += 1 }
end

# 4. reduce: funcional clássica, sem mutar nada visível
def reduce(texto)
  texto.downcase.scan(/\w+/).reduce(Hash.new(0)) { |h, p| h.merge(p => h[p] + 1) }
end

# 5. group_by + transform_values: agrupa primeiro, conta depois
def group_by(texto)
  texto.downcase.scan(/\w+/).group_by(&:itself).transform_values(&:size)
end
```

### Medição — texto de 5.000 palavras

| Implementação | i/s | Relativo | Objetos alocados |
|---|---:|---|---:|
| `tally` | **208,2** | referência | 10.009 |
| `group_by` | 193,4 | dentro da margem de erro | 10.020 |
| `imperativa` | 167,6 | 1,24× mais lenta | 10.012 |
| `each_with_object` | 164,0 | 1,27× mais lenta | 10.009 |
| `reduce` | 92,7 | **2,24× mais lenta** | **21.102** |

### O que os números dizem

**A versão mais funcional é a mais rápida.** `tally` ganha porque é implementada
em C dentro do interpretador. Em Ruby, "usar o método pronto do Enumerable"
quase sempre bate "escrever o loop equivalente" — o custo não está no paradigma,
está em quantas voltas o código dá dentro do interpretador.

**Mas `reduce` é a mais lenta de todas, e é a mais funcional.** O motivo está na
coluna de alocações: **o dobro de objetos**. `h.merge(...)` cria um hash novo a
cada palavra, em vez de modificar o acumulador. Imutabilidade cobra caro quando
a estrutura é grande e o número de passos é alto.

A lição não é "funcional é mais rápido" nem o contrário. É que **`reduce` com
uma operação que copia a estrutura inteira é um antipadrão**, e `each_with_object`
existe exatamente para isso: dá a forma funcional (sem variável livre) mantendo
a mutação eficiente do acumulador.

| | Vantagens | Desvantagens |
|---|---|---|
| **Imperativa** | Familiar para quem vem de C/Java; fácil de depurar passo a passo | Estado mutável solto no escopo; 3 linhas onde caberia 1 |
| **`tally`** | Mais rápida, mais curta, intenção óbvia | Só serve para contar; não generaliza |
| **`each_with_object`** | Forma funcional sem custo de cópia; generaliza para qualquer acumulador | Ordem dos parâmetros do bloco é `(elemento, acumulador)` — invertida em relação a `reduce`, e é fonte constante de erro |
| **`reduce`** | Sem mutação alguma; a mais "matemática" | 2,24× mais lenta, 2× mais alocações |
| **`group_by`** | Separa agrupar de contar; fácil trocar `size` por outra agregação | Materializa todos os elementos antes de contar |

---

## Eixo 2 — Outras Collections do Ruby

Quatro formas de agrupar anagramas, com estruturas de dados diferentes:

```ruby
def group_by(palavras)          # Hash montado pelo Enumerable
  palavras.group_by { |p| p.downcase.chars.sort }.values
end

def hash_default(palavras)      # Hash com bloco default
  grupos = Hash.new { |h, k| h[k] = [] }
  palavras.each { |p| grupos[p.downcase.chars.sort] << p }
  grupos.values
end

def each_with_object(palavras)  # mesma ideia, sem variável livre
  palavras.each_with_object(Hash.new { |h, k| h[k] = [] }) do |p, h|
    h[p.downcase.chars.sort] << p
  end.values
end

def sort_chunk(palavras)        # sem Hash nenhum: só ordenação
  palavras
    .sort_by { |p| p.downcase.chars.sort }
    .chunk_while { |a, b| a.downcase.chars.sort == b.downcase.chars.sort }
    .to_a
end
```

### Medição — 4.000 palavras

| Implementação | i/s | Relativo | Complexidade |
|---|---:|---|---|
| `group_by` | **45,5** | referência | O(n·k log k) |
| `hash_default` | 45,3 | dentro da margem | O(n·k log k) |
| `each_with_object` | 44,2 | dentro da margem | O(n·k log k) |
| `sort_chunk` | 9,9 | **4,6× mais lenta** | O(n log n · k log k) |

As três versões com Hash são **indistinguíveis** — `group_by` é literalmente
`each_with_object(Hash.new { |h,k| h[k]=[] })` implementado em C, e a diferença
não aparece no ruído da medição. A escolha entre elas é de legibilidade, não de
desempenho.

Já `sort_chunk` é 4,6× mais lenta, e o motivo é estrutural: **trocar tabela hash
por ordenação troca O(n) por O(n log n)**. Além disso ela recalcula a assinatura
dentro do `chunk_while`, e perde a ordem original das palavras.

Vale como demonstração de que "agrupar" não exige um Hash — mas em Ruby, com
`Hash` sendo tão bem otimizado, é o caminho errado.

---

## Eixo 3 — Com e sem mixins

A Parte 4 usa herança. A alternativa transforma cada comportamento em módulo:

```ruby
# --- Com herança (a do enunciado) ---
class Dessert
  def healthy?   = @calories < 200
  def delicious? = true
end
class JellyBean < Dessert
  def delicious? = flavor != 'black licorice'
end

# --- Com mixins ---
module Nutritious
  def healthy? = calories < 200
end
module Delicious
  def delicious? = true
end
module Flavored
  attr_accessor :flavor
  def delicious? = !['black licorice'].include?(flavor)
end

class Dessert
  include Nutritious
  include Delicious
end
class JellyBean < Dessert
  include Flavored   # incluído DEPOIS, então vence Delicious na cadeia
end
```

Ambas passam exatamente nos mesmos testes. A diferença aparece quando o
comportamento precisa sair da hierarquia:

```ruby
# Só o mixin permite isto — uma classe que não tem nada a ver com sobremesas:
avulsa = Class.new { include ComMixin::Flavored }
objeto = avulsa.new
objeto.flavor = 'black licorice'
objeto.delicious?   # => false
```

| | Vantagens | Desvantagens |
|---|---|---|
| **Herança** | Hierarquia explícita e legível; `super` funciona naturalmente; um lugar só para procurar cada método | Ruby não tem herança múltipla — se `JellyBean` também precisasse ser `Perishable`, não haveria como |
| **Mixin** | Comportamento reutilizável em classes não relacionadas; composição em vez de árvore | A ordem de `include` determina quem vence, e isso é invisível lendo a classe — só `ancestors` revela |

O `ancestors` da versão com mixin mostra o problema:

```ruby
ComMixin::JellyBean.ancestors
# => [JellyBean, Flavored, Dessert, Delicious, Nutritious, Object, ...]
```

`Flavored` está antes de `Delicious`, então `delicious?` de `Flavored` vence.
Trocar a ordem dos `include` mudaria o comportamento **sem mudar uma linha dos
métodos**. Numa hierarquia de duas classes isso é controlável; em uma de vinte
módulos, é a origem de bugs que ninguém consegue localizar lendo o código.

**Conclusão para este exercício:** herança, sem dúvida. São duas classes, a
relação "jujuba é uma sobremesa" é verdadeira, e não há reuso fora da
hierarquia. Mixin aqui é resolver um problema que não existe. O caso onde o
mixin ganha é o do `Enumerable`, no eixo seguinte.

---

## Eixo 4 — Com e sem `yield`

Três formas de entregar os grupos de anagramas a quem chamou:

```ruby
# 1. SEM yield: monta tudo e devolve
def grupos_array(palavras)
  palavras.group_by { |p| p.downcase.chars.sort }.values
end

# 2. COM yield: entrega um por vez
def cada_grupo(palavras)
  return to_enum(:cada_grupo, palavras) unless block_given?

  palavras.group_by { |p| p.downcase.chars.sort }.each_value { |g| yield g }
end

# 3. Enumerator preguiçoso
def grupos_lazy(palavras)
  Enumerator.new do |y|
    palavras.group_by { |p| p.downcase.chars.sort }.each_value { |g| y << g }
  end.lazy
end
```

### Uma previsão que não se confirmou

A expectativa era clara: se só o primeiro grupo interessa, a versão preguiçosa
deveria ganhar de longe. **Não ganhou.**

| Cenário: pegar só o primeiro grupo de 4.000 palavras | i/s |
|---|---:|
| array completo | 37,2 |
| lazy | 43,6 — *dentro da margem de erro* |

O motivo, olhando o código: **o `group_by` dentro do `Enumerator` materializa
todos os grupos antes do primeiro `y <<`**. A preguiça está na entrega, não na
produção. Um `Enumerator.lazy` envolvendo um cálculo ansioso não é preguiçoso —
é um cálculo ansioso com uma casca preguiçosa.

Para ser realmente lazy, seria preciso produzir os grupos incrementalmente, o
que para anagramas é impossível: só dá para saber que um grupo está completo
depois de ver a última palavra da entrada.

Este foi o resultado mais útil do trabalho inteiro, e está detalhado como caso
de estudo na [página 5](05-O-LLM-como-Ferramenta) — o LLM afirmou que a versão
lazy seria mais rápida, e a medição desmentiu.

### O que `yield` realmente entrega

O ganho de `yield` não é desempenho — é **controle de quem chama**:

```ruby
Iteradores.cada_grupo(palavras) do |grupo|
  break grupo if grupo.size > 3   # dá para parar no meio
end
```

E, sobretudo, o acesso ao `Enumerable` inteiro. Definindo `each` com `yield`:

```ruby
class GruposDeAnagramas
  include Enumerable
  def each
    return to_enum(:each) unless block_given?

    @palavras.group_by { |p| p.downcase.chars.sort }.each_value { |g| yield g }
  end
end
```

...a classe ganha `map`, `select`, `count`, `sort_by`, `min_by`, `first`,
`take`, `zip`, `lazy` e mais algumas dezenas de métodos. **Um método definido,
cinquenta de brinde.** É o melhor argumento a favor de mixins do homework
inteiro, e o contraste exato com a Parte 4, onde o mixin não pagava nada.

| | Vantagens | Desvantagens |
|---|---|---|
| **Sem `yield`** | Mais simples; o resultado é um Array e dá para inspecionar | Calcula tudo mesmo que só uma parte interesse |
| **Com `yield`** | Quem chama controla o consumo, inclusive parar no meio; abre a porta do `Enumerable` | Precisa lembrar do `to_enum` quando não há bloco |
| **Lazy** | Encadeia transformações sem materializar os intermediários | Só compensa se a **produção** também for preguiçosa — não foi o caso aqui |

---

## Eixo 5 — `class_eval` com string × `define_method` com bloco

O enunciado da Parte 5 sugere `class_eval` com uma string. A alternativa é
`define_method` recebendo um bloco:

```ruby
# A: string interpolada, compilada em tempo de execução
class_eval %Q{
  def #{attr_name}=(valor)
    @#{attr_name}_history ||= [nil]
    @#{attr_name} = valor
    @#{attr_name}_history << valor
  end
}

# B: bloco, que é uma closure sobre 'ivar' e 'hist'
define_method(:"#{attr_name}=") do |valor|
  historico = instance_variable_get(hist) || instance_variable_set(hist, [nil])
  instance_variable_set(ivar, valor)
  historico << valor
  valor
end
```

### O resultado que inverte no meio do caminho

| Medição | `class_eval` string | `define_method` bloco |
|---|---:|---:|
| **Definir** a classe | 20.755 i/s | **103.049 i/s** — 4,96× mais rápido |
| **Usar** o setter | **5,01 M i/s** | 3,09 M i/s — 1,62× mais lento |

Os dois vencem em momentos diferentes, e o motivo é o mesmo nos dois casos:

- **Definir**: a versão com string precisa ser *parseada e compilada* toda vez
  que a classe é carregada. A versão com bloco não — o bloco já é código
  compilado.
- **Usar**: a string gera `@bar = valor`, acesso direto à variável de instância,
  que é uma instrução do interpretador. O bloco gera
  `instance_variable_set(ivar, valor)`, que é uma chamada de método com o nome
  resolvido em tempo de execução.

Ou seja: **a string paga uma vez, na carga, e o bloco paga sempre, a cada
chamada.** Para código de biblioteca, que é definido uma vez e chamado milhões
de vezes, a string ganha — e é por isso que Rails e outras bibliotecas usam
`class_eval` com string em vários pontos críticos, apesar de ser a forma mais
feia.

| | Vantagens | Desvantagens |
|---|---|---|
| **`class_eval` string** | Setter 1,62× mais rápido; gera código idêntico ao escrito à mão | Nenhuma ferramenta analisa a string: sem realce de sintaxe, sem autocompletar, sem linter; erro de sintaxe só aparece quando a classe é carregada; interpolar nome vindo de fora é injeção de código |
| **`define_method` bloco** | 4,96× mais rápido para definir; é código Ruby de verdade, verificável; o escopo léxico vem de graça pela closure | Cada acesso passa por `instance_variable_get/set`; não dá para definir métodos que recebem bloco de forma tão direta |

**Para este exercício**, a versão com bloco é a melhor escolha: são poucas
chamadas, e a legibilidade e a segurança valem muito mais que 200 nanossegundos.
A versão do enunciado foi mantida em `lib/` por ser a pedida; a alternativa está
em `alternativas/attr_history_alt.rb`.

---

## Eixo 6 — A restrição do enunciado estava certa

A Parte 1(a) proíbe loops. Parece uma limitação artificial. Quatro
implementações depois, a medição mostra que é a melhor solução:

| Implementação | i/s | Relativo | Objetos alocados |
|---|---:|---|---:|
| `regex_reverse` (a exigida) | **42.089** | referência | **9** |
| `dois_ponteiros` (com `while`) | 1.406 | 29,9× mais lenta | 4.006 |
| `com_zip` | 632 | 66,6× mais lenta | 8.011 |
| `recursiva` | 353 | **119,1× mais lenta** | 6.009 |

A versão com dois ponteiros é a que qualquer curso de algoritmos ensinaria:
O(n) tempo, O(1) espaço, para no primeiro caractere diferente. **É 30 vezes mais
lenta** que a versão "ingênua" que aloca a string invertida inteira.

O motivo é que em Ruby a constante importa mais que a complexidade em escalas
pequenas. `gsub` e `reverse` rodam em C, percorrendo memória contígua; o
`while` roda no interpretador, e cada `t[i]` é uma chamada de método que aloca
uma String nova de um caractere — daí os 4.006 objetos contra 9.

**A lição geral:** em Ruby, o código idiomático — encadear métodos de
`String`, `Array` e `Enumerable` — costuma ser mais rápido que o código
"otimizado" à mão, porque delega para C. Otimizar em Ruby quase sempre significa
*escrever menos Ruby*, não escrever Ruby mais esperto.

---

## Resumo das escolhas

| Exercício | Implementação entregue | Por quê |
|---|---|---|
| `palindrome?` | regex + `reverse` | Exigida pelo enunciado — e, medindo, a mais rápida por 30× |
| `count_words` | `Hash.new(0)` + `each` | Mais explícita para quem lê; `tally` está registrado como alternativa |
| `combine_anagrams` | `group_by` | Empata com as outras e é a mais curta |
| `Dessert` | Herança | Duas classes, relação "é um" verdadeira; mixin não pagaria nada |
| `attr_accessor_with_history` | `class_eval` string | Pedida pelo enunciado; `define_method` está como alternativa e seria minha escolha em código real |
| `palindrome?` em coleções | Reabrir `Enumerable` | Um método, todas as coleções presentes e futuras |
