# Compilador para um subconjunto da linguagem Nim

Projeto da disciplina de Compiladores: análise léxica, sintática e semântica de um subconjunto da linguagem [Nim](https://nim-lang.org/), com simulação da execução do programa. Dado um código Nim e os parâmetros de entrada, o projeto imprime o valor retornado pela função ou o erro semântico encontrado.

```nim
proc fatorial(n: int): int =
  if n <= 1:
    return 1
  return n * fatorial(n - 1)
```

Com o parâmetro `5`, a saída é `120`.

## Etapas

| Etapa | Diretório | O que faz | Tecnologia |
|---|---|---|---|
| Análise léxica | `lab1/` | Converte o código-fonte em tokens, incluindo `INDENT` e `DEDENT` | Java, JavaCC |
| Análise sintática | `lab2/` | Reconhece a gramática com um parser LR(1) e monta a árvore sintática | C++ |
| Análise semântica e execução | `lab3/` | Verifica tipos e escopos e simula a execução | C++11 |

```
código .nim → léxico → tokens → parser LR(1) → árvore → análise semântica e execução → resultado
```

## Recursos suportados

- Tipos `int`, `float` e `bool`, com promoção de `int` para `float`
- Declaração e atribuição de variáveis
- Operadores aritméticos, relacionais e lógicos
- `if`, `elif`, `else` e `while`
- Blocos por indentação, escopos aninhados e *shadowing*
- Múltiplas funções, chamadas e recursão
- Arrays com verificação de tipo do índice e de limites
- Comentários de linha e multilinha aninhados

### Erros semânticos detectados

- Operadores, atribuições e retornos com tipos incompatíveis
- Variável não declarada ou duplicada no mesmo escopo
- Condição que não é booleana
- Função inexistente ou chamada com parâmetros incorretos
- Índice de array inválido ou fora dos limites

Exemplo:

```nim
proc erroOperador(): int =
  return true + 1
```

```text
ERRO SEMANTICO: Operador aritmetico com tipo incompativel: +
```

## Como executar

Pré-requisitos: `g++` com suporte a C++11 e `make`. Para gerar tokens de novos programas, também é necessário o Java.

```bash
git clone https://github.com/warleyramires/compilador-nim.git
cd compilador-nim/lab3/lab03-atual/lab03-atual
make
./compilador ins/27-chamada_recursiva.params < ins/27-chamada_recursiva.tokens
```

O arquivo `.params` contém um valor por linha, na ordem dos parâmetros da função. As instruções para Windows e para a geração de tokens estão no [README do lab 3](lab3/lab03-atual/lab03-atual/README-lab3.md).

## Testes

O diretório `lab3/lab03-atual/lab03-atual/ins` reúne 59 casos de teste, com programas válidos e casos de erro semântico. Cada caso tem quatro arquivos:

| Extensão | Conteúdo |
|---|---|
| `.ling` | Programa em Nim |
| `.tokens` | Saída da análise léxica |
| `.params` | Parâmetros de entrada |
| `.saida` | Resultado esperado |

Para comparar todos os casos com o resultado esperado:

```bash
for t in ins/*.tokens; do
  b="${t%.tokens}"
  diff -q --strip-trailing-cr <(./compilador "$b.params" < "$t") "$b.saida" > /dev/null \
    && echo "OK    $b" || echo "FALHA $b"
done
```

## Autoria

Desenvolvido por [Warley Ramires](https://github.com/warleyramires) entre fevereiro e maio de 2026, a partir do código-base fornecido na disciplina para os laboratórios 2 e 3. Sobre essa base foram feitos o analisador léxico, a gramática de Nim e a adaptação da análise semântica e da execução para a linguagem.
