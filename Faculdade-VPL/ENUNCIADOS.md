# Enunciados dos exercícios (Faculdade-VPL)

Enunciados reconstruídos a partir dos códigos em C desta pasta. Não são os textos originais: descrevem o que o programa faz ou, quando o código tem bug ou está incompleto, o que ele parece querer fazer.

- **⚠️** marca enunciados em que precisei supor parte do problema.
- O arquivo original aparece ao lado de cada título.
- As [notas sobre os códigos originais](#notas-sobre-os-códigos-originais), no final, apontam bugs e **podem dar spoiler**.
- Quando houver mensagens como "Digite um número", elas são opcionais: os exemplos mostram só os dados.

## Sumário

1. [Entrada, saída e aritmética](#1-entrada-saída-e-aritmética)
2. [Condicionais](#2-condicionais)
3. [Repetição](#3-repetição)
4. [Vetores](#4-vetores)
5. [Strings](#5-strings)
6. [Conversão de bases](#6-conversão-de-bases)
7. [Recursão](#7-recursão)
8. [Matrizes](#8-matrizes)
9. [Arquivos](#9-arquivos)
10. [Projetos com structs](#10-projetos-com-structs)

---

## 1. Entrada, saída e aritmética

### 1.1 Hello World (`hello.c`)
Imprima `Hello World`.

### 1.2 Soma simples (`soma.c`, `soma(funcao).c`, `p1.c`, `teste.c`)
Leia dois inteiros A e B e imprima a soma no formato `X = soma`. Faça a soma em uma função separada.

| Entrada | Saída |
|---|---|
| `10 9` | `X = 19` |

### 1.3 Leitura de tipos diferentes (`apostila.c`)
Leia um inteiro, um número real e um caractere, nessa ordem. Imprima um por linha, com o real em 1 casa decimal.

| Entrada | Saída |
|---|---|
| `7 3.14 x` | `7`<br>`3.1`<br>`x` |

### 1.4 Área do círculo (`area_circulo.c`)
Leia 4 raios. Para cada um, imprima a área com 4 casas decimais, no formato `A= valor`. Use π = 3.14159.

| Entrada | Saída |
|---|---|
| `2.00`<br>`100.64`<br>`150.00`<br>`1.00` | `A= 12.5664`<br>`A= 31819.3103`<br>`A= 70685.7750`<br>`A= 3.1416` |

### 1.5 Média com pesos 3.5 e 7.5 (`media_simples.c`, `media_s.c`)
Leia duas notas. A primeira tem peso 3.5 e a segunda, peso 7.5. Imprima a média ponderada com 5 casas decimais.

**Variação:** faça o mesmo para 3 pares de notas, um resultado por linha.

| Entrada | Saída |
|---|---|
| `5.0 7.1` | `MEDIA= 6.43182` |

### 1.6 Salário com bônus (`salario.c`, `sal_bonus.c`)
Leia o primeiro nome de um vendedor, o salário fixo e o total de vendas no mês. O vendedor recebe 15% de comissão sobre as vendas. Imprima o nome, o salário fixo, as vendas e o total a receber, um por linha, com 2 casas decimais.

| Entrada | Saída |
|---|---|
| `JOAO 500.00 1000.00` | `JOAO`<br>`500.00`<br>`1000.00`<br>`TOTAL = R$ 650.00` |

### 1.7 Gasto de combustível (`gasto_combustivel.c`, `littlejoao.c`)
Um carro faz 12 km por litro. Leia o tempo da viagem, em horas, e a velocidade média, em km/h (dois inteiros). Imprima quantos litros são necessários, com 3 casas decimais.

| Entrada | Saída |
|---|---|
| `10 85` | `70.833` |

### 1.8 Distância entre dois pontos (`distancia_2pt.c`, `distancia.c`)
Leia x1, y1, x2 e y2 e imprima a distância entre os pontos (x1, y1) e (x2, y2) com 4 casas decimais.

**Variação:** antes da distância, imprima cada ponto em uma linha, com 1 casa decimal.

| Entrada | Saída |
|---|---|
| `1.0 7.0`<br>`5.0 9.0` | `4.4721` |

### 1.9 Conversão de tempo (`conversao_tempo.c`)
Leia uma duração em segundos e imprima no formato `horas:minutos:segundos`, sem zeros à esquerda.

| Entrada | Saída |
|---|---|
| `556` | `0:9:16` |
| `140153` | `38:55:53` |

### 1.10 Idade em dias (`idade_dias.c`)
Leia uma idade em dias e converta para anos, meses e dias. Considere todo ano com 365 dias e todo mês com 30.

| Entrada | Saída |
|---|---|
| `400` | `1 ano(s)`<br>`1 mes(es)`<br>`5 dia(s)` |

### 1.11 Cédulas (`cedulas.c`)
Leia um valor inteiro em reais e decomponha-o na menor quantidade possível de notas de 100, 50, 20, 10, 5, 2 e 1. Imprima o valor lido e depois a quantidade de cada nota, inclusive as que forem zero.

| Entrada | Saída |
|---|---|
| `576` | `576`<br>`5 nota(s) de R$ 100,00`<br>`1 nota(s) de R$ 50,00`<br>`1 nota(s) de R$ 20,00`<br>`0 nota(s) de R$ 10,00`<br>`1 nota(s) de R$ 5,00`<br>`0 nota(s) de R$ 2,00`<br>`1 nota(s) de R$ 1,00` |

---

## 2. Condicionais

### 2.1 Par ou ímpar (`par_impar.c`)
Leia um inteiro e imprima `PAR` ou `IMPAR`.

| Entrada | Saída |
|---|---|
| `7` | `IMPAR` |

### 2.2 Intervalo (`intervalo.c`)
Leia um número real e diga a qual intervalo ele pertence: `[0,25]`, `(25,50]`, `(50,75]` ou `(75,100]`. Se não pertencer a nenhum, imprima `Fora de intervalo`.

| Entrada | Saída |
|---|---|
| `25.01` | `Intervalo (25,50]` |
| `25.00` | `Intervalo [0,25]` |
| `-25.02` | `Fora de intervalo` |

### 2.3 Fórmula de Bhaskara (`baskhara.c`)
Leia os coeficientes reais A, B e C de uma equação do segundo grau. Imprima as duas raízes com 5 casas decimais, primeiro a que usa `+√Δ`. Se A for zero ou não houver raízes reais, imprima `Impossivel calcular`.

| Entrada | Saída |
|---|---|
| `10.0 20.1 5.1` | `R1 = -0.29788`<br>`R2 = -1.71212` |
| `0.0 20.0 5.0` | `Impossivel calcular` |

### 2.4 Calculadora (`apostilacap6.c`)
Leia dois inteiros e um operador (`+`, `-` ou `*`). Imprima o resultado da operação. Para qualquer outro operador, imprima uma mensagem de erro.

| Entrada | Saída |
|---|---|
| `6 4 *` | `O produto de 6 e 4 é: 24` |

### 2.5 Maiúscula para minúscula (`apostila.c`)
Leia uma letra. Se for maiúscula, imprima a minúscula correspondente. Se já for minúscula, avise o usuário. Tente fazer sem usar função pronta de conversão.

| Entrada | Saída |
|---|---|
| `G` | `g` |

### 2.6 Tipos de triângulo (`tipos_triangulo.c`)
Leia três números reais, em qualquer ordem, e chame o maior de A e os outros de B e C. Imprima, um por linha, tudo que se aplicar:

- se A ≥ B + C: `NAO FORMA TRIANGULO` (e nada mais);
- se A² = B² + C²: `TRIANGULO RETANGULO`;
- se A² > B² + C²: `TRIANGULO OBTUSANGULO`;
- se A² < B² + C²: `TRIANGULO ACUTANGULO`;
- se os três lados forem iguais: `TRIANGULO EQUILATERO`;
- se exatamente dois lados forem iguais: `TRIANGULO ISOSCELES`.

| Entrada | Saída |
|---|---|
| `7.0 5.0 7.0` | `TRIANGULO ACUTANGULO`<br>`TRIANGULO ISOSCELES` |
| `6.0 6.0 10.0` | `TRIANGULO OBTUSANGULO`<br>`TRIANGULO ISOSCELES` |
| `5.0 7.0 2.0` | `NAO FORMA TRIANGULO` |

---

## 3. Repetição

### 3.1 Quadrado dos pares (`quadrado_pares.c`)
Leia N e imprima o quadrado de cada número par de 1 até N, inclusive.

| Entrada | Saída |
|---|---|
| `6` | `2^2 = 4`<br>`4^2 = 16`<br>`6^2 = 36` |

### 3.2 Múltiplos de 3 ou 5 (`multiplo_3_e_5.c`)
Leia X e imprima a soma de todos os números naturais **menores que** X que são múltiplos de 3 ou de 5.

| Entrada | Saída |
|---|---|
| `10` | `23` |
| `1000` | `233168` |

### 3.3 Não múltiplos de 13 (`multiplus_13.c`)
Leia dois inteiros X e Y, em qualquer ordem. Imprima a soma dos números entre eles, **incluindo os dois**, que não são múltiplos de 13.

| Entrada | Saída |
|---|---|
| `100 200` | `13954` |

### 3.4 Soma de ímpares entre dois números (`sima_impar.c`)
Leia dois inteiros X e Y, em qualquer ordem. Imprima a soma dos ímpares que estão entre eles, **sem incluir os dois**.

| Entrada | Saída |
|---|---|
| `6 -5` | `5` |
| `15 12` | `13` |

### 3.5 Fatorial (`fatorial.c`)
Leia N (N ≥ 0) e imprima N! usando repetição.

| Entrada | Saída |
|---|---|
| `5` | `120` |

### 3.6 Soma dos pares de Fibonacci (`fibo_pares.c`)
Leia N e imprima a soma dos termos pares da sequência de Fibonacci **menores que** N.

| Entrada | Saída |
|---|---|
| `100` | `44` |
| `4000000` | `4613732` |

### 3.7 Maior fator primo (`maior_fator_primo.c`)
Imprima o maior fator primo de 600851475143. Teste sua solução também com 13195, cuja resposta é 29, e com números que repetem fatores, como 12, cuja resposta é 3.

**Saída:** `6857`

### 3.8 Produto dos dígitos (`produtodosnumeros.c`)
Para cada número de 100 a 999, imprima o produto dos seus três dígitos. A cada 20 linhas, pause e espere o usuário pressionar uma tecla para continuar.

Exemplo de linha: `Produto dos dígitos de 234: 24`

---

## 4. Vetores

### 4.1 Lista de notas (`notas.c`)
Leia N (até 10) e depois N notas reais. Guarde-as em um vetor e, no final, imprima todas numeradas a partir de 1, com 1 casa decimal.

| Entrada | Saída |
|---|---|
| `2`<br>`7.5 9` | `Nota 1 : 7.5`<br>`Nota 2 : 9.0` |

### 4.2 Maior e posição (`mario_posicao.c`)
Leia 5 inteiros. Imprima o maior e, na linha seguinte, a sua posição, contando a partir de **1**. Em caso de empate, vale a primeira ocorrência.

| Entrada | Saída |
|---|---|
| `2 113 45 34 6` | `113`<br>`2` |

### 4.3 Menor e posição (`menor_e_posiçao2.c`)
Leia N e depois N inteiros. Imprima o menor e a sua posição, contando a partir de **0**. Em caso de empate, vale a primeira ocorrência.

| Entrada | Saída |
|---|---|
| `10`<br>`1 2 3 4 -5 6 7 8 9 10` | `Menor valor: -5`<br>`Posicao: 4` |

### 4.4 Médias ponderadas (`media_ponderada.c`)
Leia N. Depois, leia N linhas com três notas cada, de pesos 2, 3 e 5. Imprima a média de cada linha com 1 casa decimal.

| Entrada | Saída |
|---|---|
| `3`<br>`6.5 4.3 6.2`<br>`5.1 4.2 8.1`<br>`8.0 9.0 10.0` | `5.7`<br>`6.3`<br>`9.3` |

### 4.5 Média da turma (`media_turma.c`)
Leia N e depois N notas inteiras. Só são válidas as notas de 0 a 10; ignore as outras. Imprima a média das válidas com 1 casa decimal, ou `0.0` se não houver nenhuma.

| Entrada | Saída |
|---|---|
| `5`<br>`7 11 8 -2 9` | `8.0` |

### 4.6 Alunos aprovados (`frequencia_aprovado.c`) ⚠️
Leia N e depois N notas inteiras, considerando apenas as de 0 a 10. Um aluno é aprovado com nota maior ou igual a 5. Imprima a quantidade de aprovados.

**Variação:** imprima também o percentual de aprovados entre as notas válidas.

| Entrada | Saída |
|---|---|
| `5`<br>`7 3 5 12 9` | `3` (variação: 75%) |

### 4.7 Menor nota (`menor_nota_turma.c`)
Leia N e depois N notas inteiras. Imprima a menor nota válida (de 0 a 10). Haverá ao menos uma válida, mas não necessariamente a primeira.

| Entrada | Saída |
|---|---|
| `5`<br>`-1 7 4 15 9` | `4` |

### 4.8 Segunda menor nota (`segunda_menor_nota.c`) ⚠️
Leia N e depois N notas inteiras. Imprima a segunda menor nota válida (de 0 a 10), sem contar repetições. Haverá ao menos duas notas válidas distintas.

| Entrada | Saída |
|---|---|
| `5`<br>`3 8 3 6 9` | `6` |

### 4.9 Quinta menor nota (`quinta_menor_nota.c`)
Leia N (N ≥ 5) e depois N notas inteiras. Imprima a quinta menor, sem contar repetições. Haverá ao menos cinco notas distintas. Implemente você mesmo a ordenação.

| Entrada | Saída |
|---|---|
| `8`<br>`9 1 3 3 7 5 1 10` | `9` |

### 4.10 Inverter vetor (`vetor_troca.c`)
Leia N e depois N inteiros. Imprima-os na ordem inversa.

| Entrada | Saída |
|---|---|
| `4`<br>`1 2 3 4` | `4 3 2 1` |

### 4.11 Vetor sem repetição (`vetor_distinto.c`)
Leia N e preencha um vetor com N inteiros distintos. Se o usuário digitar um valor que já está no vetor, imprima `Digite um valor diferente:` e leia de novo a mesma posição. No final, imprima o vetor.

| Entrada | Saída |
|---|---|
| `3`<br>`5 5 8 2` | `Digite um valor diferente:`<br>`5 8 2` |

### 4.12 Números repetidos (`vetor-freq.c`) ⚠️
Leia N e depois N inteiros. Imprima, um por linha, cada elemento que já apareceu antes no vetor. Um valor que aparece 3 vezes é impresso 2 vezes.

**Variação:** imprima cada valor repetido apenas uma vez.

| Entrada | Saída |
|---|---|
| `6`<br>`4 1 4 2 1 4` | `4`<br>`1`<br>`4` |

### 4.13 Fibonacci em vetor (`fibo_vetor.c`)
Leia T, o número de testes. Depois, leia T inteiros N (0 ≤ N ≤ 60) e imprima o N-ésimo termo de Fibonacci, com Fib(0) = 0 e Fib(1) = 1. Calcule cada termo uma única vez. Atenção ao tamanho do inteiro.

| Entrada | Saída |
|---|---|
| `3`<br>`0 4 60` | `Fib(0) = 0`<br>`Fib(4) = 3`<br>`Fib(60) = 1548008755920` |

### 4.14 A prancha e os cavalos (`cavalo.c`) ⚠️
Um estábulo tem 50 baias em fila, numeradas de 0 a 49. Há cavalos nas baias 2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43 e 47. Você tem uma única prancha, que cobre 20 baias consecutivas e não pode passar do fim da fila. Descubra em qual baia a prancha deve começar para proteger o maior número de cavalos, e quantos ela protege. Em caso de empate, escolha a menor posição.

**Saída:** início na baia `0`, protegendo `8` cavalos.

**Variação:** leia da entrada o número de baias, o tamanho da prancha e as posições dos cavalos.

---

## 5. Strings

### 5.1 Duas palavras (`apostila.c`)
Leia duas palavras de até 20 caracteres, uma por linha, e imprima-as separadas por ` - `.

| Entrada | Saída |
|---|---|
| `sol`<br>`lua` | `sol - lua` |

### 5.2 Tudo minúsculo (`minusculo.c`)
Leia uma palavra e imprima-a com todas as letras minúsculas.

| Entrada | Saída |
|---|---|
| `MaRaToNa` | `maratona` |

### 5.3 LEDs (`leds.c`)
Um painel mostra números com dígitos de sete segmentos, e cada segmento é um LED. Os dígitos de 0 a 9 usam, em ordem, 6, 2, 5, 5, 4, 5, 6, 3, 7 e 6 LEDs. Leia N e depois N números. Para cada um, imprima quantos LEDs são necessários. Os números podem ter até 100 dígitos.

| Entrada | Saída |
|---|---|
| `3`<br>`115380`<br>`2819311`<br>`23456` | `27 leds`<br>`29 leds`<br>`25 leds` |

### 5.4 Frequência de letras (`FrequenciadeLetras.c`, `fibo_vetor.c`)
Leia N e depois N linhas de texto com até 200 caracteres. Para cada linha, imprima a letra ou as letras mais frequentes, em minúsculas e ordem alfabética, sem separador. Não diferencie maiúsculas de minúsculas e ignore o que não for letra.

| Entrada | Saída |
|---|---|
| `2`<br>`Computers account for only 5% of the country's commercial electricity consumption.`<br>`frequency letters` | `co`<br>`e` |

### 5.5 Termina com (`string.c`)
Escreva a função `strend(s, t)`, que retorna 1 se a string `t` ocorre no final da string `s` e 0 caso contrário. Leia duas palavras e imprima o resultado. Não use função pronta. Lembre que `t` pode ser maior que `s`.

| Entrada | Saída |
|---|---|
| `programacao`<br>`acao` | `1` |
| `casa`<br>`cas` | `0` |

### 5.6 Maior substring comum (`comparacao_substrings.c`)
Leia duas frases de até 50 caracteres, uma por linha. Imprima o tamanho da maior sequência de caracteres **consecutivos** que aparece nas duas. Diferencie maiúsculas de minúsculas e considere os espaços.

| Entrada | Saída |
|---|---|
| `abcdef`<br>`cdofhij` | `2` |
| `TWO`<br>`FOUR` | `1` |

### 5.7 Caracteres que não são letras (`sequencia_sequencia.c`) ⚠️
Leia N e depois N linhas de texto. Imprima quantos caracteres, somando todas as linhas, não são letras. Não conte a quebra de linha.

| Entrada | Saída |
|---|---|
| `2`<br>`abc 123`<br>`oi!` | `5` |

*O código está muito incompleto, então este é o enunciado mais incerto da lista. Pelo nome do arquivo, o original pode ser "Sequência de Sequência", do beecrowd (2028).*

---

## 6. Conversão de bases

### 6.1 Decimal para hexadecimal e octal (`hexadecimal.c`, `apostila.c`)
Leia um inteiro não negativo e imprima-o em hexadecimal, com letras maiúsculas, sem usar conversão pronta da linguagem. Não esqueça o caso do zero.

**Variação:** imprima também em octal.

| Entrada | Saída |
|---|---|
| `255` | `FF` |
| `0` | `0` |

### 6.2 Conversão com função recursiva (`gaba(questao 2).c`)
Escreva uma função **recursiva** que receba um inteiro N ≥ 0 e uma base B (2 ≤ B ≤ 36) e imprima N na base B. Use letras maiúsculas para os dígitos acima de 9.

| Entrada | Saída |
|---|---|
| `10 2` | `1010` |
| `255 16` | `FF` |

### 6.3 Entre as bases 2, 10 e 16 (`conversao_bases.c`) ⚠️
Leia a quantidade de casos. Cada caso tem uma base (2, 10 ou 16) e um número escrito nessa base. Imprima o número nas outras duas bases, em ordem crescente de base.

| Entrada | Saída |
|---|---|
| `2`<br>`2 101`<br>`10 26` | `5 5`<br>`11010 1A` |

### 6.4 Numeração romana (`numeracao_romana.c`) ⚠️
Leia um inteiro de 1 a 999 e imprima-o em algarismos romanos.

| Entrada | Saída |
|---|---|
| `666` | `DCLXVI` |
| `49` | `XLIX` |

---

## 7. Recursão

### 7.1 Fatorial recursivo (`fatorial_recursao.c`)
Leia N (N ≥ 0) e imprima N! usando uma função recursiva.

| Entrada | Saída |
|---|---|
| `6` | `720` |

### 7.2 Crescente e decrescente (`gaba(questao 1).c`)
Escreva duas funções recursivas, sem laços: `crescente(n)` imprime os números de 1 a n, e `decrescente(n)` imprime de n a 1.

| Entrada | Saída |
|---|---|
| `5` | `1 2 3 4 5`<br>`5 4 3 2 1` |

### 7.3 Soma do vetor (`soma_recursao.c`) ⚠️
Leia a quantidade de casos. Cada caso tem um tamanho N e, em seguida, N inteiros. Imprima a soma dos elementos de cada vetor usando uma função recursiva, sem laços na soma.

| Entrada | Saída |
|---|---|
| `2`<br>`3`<br>`1 2 3`<br>`2`<br>`10 -4` | `6`<br>`6` |

### 7.4 Triângulo de Pascal (`gaba(questao 3).c`)
Escreva uma função recursiva `elemento(i, j)` que retorne o valor da linha i e coluna j do triângulo de Pascal, contando a partir de 0. Leia N e imprima as N primeiras linhas.

| Entrada | Saída |
|---|---|
| `5` | `1`<br>`1 1`<br>`1 2 1`<br>`1 3 3 1`<br>`1 4 6 4 1` |

---

## 8. Matrizes

### 8.1 Soma e multiplicação (`gaba(questao 4).c`) ⚠️
Escreva duas funções que recebam duas matrizes quadradas de inteiros de mesma dimensão: uma calcula a soma e a outra, o produto. O código original só tem as funções; para testar, leia a dimensão D e as duas matrizes, e imprima a soma e depois o produto.

| Entrada | Saída |
|---|---|
| `2`<br>`1 2`<br>`3 4`<br>`5 6`<br>`7 8` | `6 8`<br>`10 12`<br>`19 22`<br>`43 50` |

### 8.2 Quadrado mágico 3×3 (`gaba(questao 5).c`, `matriz.c`)
Leia uma matriz 3×3 de inteiros de 0 a 9. Ela é um quadrado mágico se todas as linhas, todas as colunas e as duas diagonais somam 15 e nenhum número se repete.

Escreva uma função para cada verificação, retornando 1 (verdadeiro) ou 0 (falso): `verifica_linhas`, `verifica_colunas`, `verifica_diagonais` e `verifica_numeros_unicos`. Escreva também `verifica_matriz`, que combina as quatro. Imprima os cinco resultados nessa ordem.

| Entrada | Saída |
|---|---|
| `2 7 6`<br>`9 5 1`<br>`4 3 8` | `1 1 1 1 1` |
| `5 5 5`<br>`5 5 5`<br>`5 5 5` | `1 1 1 0 0` |

---

## 9. Arquivos

### 9.1 Copiar palavras (`arquivo.c`)
Leia todas as palavras de `arquivo_teste.txt` e grave-as em `arquivo_nome.txt`, uma por linha. Se algum dos arquivos não puder ser aberto, imprima uma mensagem de erro e encerre.

### 9.2 Alunos com média acima de 7 (`media-arquivo.c`)
Cada linha de `arquivo.txt` tem o primeiro nome de um aluno e duas notas. Imprima, um por linha, os nomes dos alunos com média **maior que** 7.0.

| `arquivo.txt` | Saída |
|---|---|
| `ANA 8.0 9.0`<br>`BIA 7.0 7.0`<br>`CAIO 5.0 6.0` | `ANA` |

### 9.3 Aprovado ou reprovado (`aprovado-arquivo.c`)
A primeira linha de `arquivo.txt` tem o número de alunos. Depois, cada aluno ocupa três linhas: nome e sobrenome, primeira nota e segunda nota. Para cada aluno, imprima o nome completo, as notas, a média (1 casa decimal) e `aprovado`, se a média for maior ou igual a 5, ou `reprovado`. Há um arquivo de teste em `output/arquivo.txt`.

| `arquivo.txt` | Saída |
|---|---|
| `2`<br>`ANTONIO SANTOS`<br>`7.5`<br>`8.5`<br>`ZE SA`<br>`3.0`<br>`4.0` | `ANTONIO SANTOS 7.5 8.5 8.0 aprovado`<br>`ZE SA 3.0 4.0 3.5 reprovado` |

### 9.4 Pontos do campeonato (`ganho.c`) ⚠️
O arquivo `ganhos.txt` descreve a campanha de um time em vários anos. Cada ano ocupa duas linhas: o ano e uma sequência de letras com os resultados, sendo `V` vitória (3 pontos), `E` empate (1 ponto) e `D` derrota (0 pontos). As letras podem ser maiúsculas ou minúsculas. Imprima cada ano e o total de pontos.

Saída para o `ganhos.txt` desta pasta:

```
1980 32
1981 8
1985 36
1986 21
1990 45
```

---

## 10. Projetos com structs

### 10.1 Corrida de carros (`carro.c`)
Simule uma corrida com até 20 carros. Cada carro tem posição (x, y), direção (x, y), aceleração, aceleração máxima, velocidade e velocidade máxima.

Todo carro novo começa com posição (10, 25), direção (0.5, 0.5), aceleração 0 (máxima 10) e velocidade 0 (máxima 100).

Leia uma ação por vez:

- `s`: adiciona um carro;
- `a`: aumenta em 1 a aceleração de todos os carros, até a máxima;
- `q`: encerra o programa na hora;
- qualquer outra tecla: não muda nada diretamente.

Depois de cada ação, exceto `q`, atualize todos os carros, nesta ordem:

1. velocidade = velocidade + aceleração, limitada à máxima;
2. posição = posição + direção × velocidade, em x e em y.

Em seguida, imprima a quantidade de carros e, para cada um, x, y, aceleração (a) e velocidade (v).

| Ação | Estado do carro 1 |
|---|---|
| `s` | x = 10, y = 25, a = 0, v = 0 |
| `a` | x = 10.5, y = 25.5, a = 1, v = 1 |
| `a` | x = 12, y = 27, a = 2, v = 3 |

### 10.2 Contas de banco (`banco.c`)
Faça um sistema de contas em um arquivo binário de **acesso aleatório**, `credito.dat`. Há até 100 contas, numeradas de 1 a 100. Cada registro tem tamanho fixo e guarda número da conta, sobrenome (até 14 caracteres), primeiro nome (até 9) e saldo. A conta N fica na posição N − 1 do arquivo, e um registro com número 0 está vazio.

Mostre um menu, repetido até o usuário sair:

1. **Gerar texto:** grava todas as contas existentes em `contas.txt`, em colunas alinhadas.
2. **Visualizar:** imprime as contas existentes na tela, no mesmo formato.
3. **Atualizar:** lê o número da conta e um valor, positivo para débito ou negativo para pagamento, e soma-o ao saldo. Mostra o registro antes e depois. Avisa se a conta não existir.
4. **Adicionar:** lê o número da conta, o sobrenome, o nome e o saldo. Avisa se a conta já existir.
5. **Excluir:** lê o número e esvazia o registro. Avisa se a conta não existir.
6. **Encerrar.**

Atualizar, adicionar e excluir devem ir direto à posição do registro, sem percorrer nem reescrever o arquivo inteiro. Crie o arquivo se ele não existir.

Formato da listagem:

```
Conta Sobrenome       Nome            Saldo
7     Silva           Ana            150.50
```

---

## Notas sobre os códigos originais

**Spoiler:** leia depois de tentar resolver. São os pontos em que o código em C difere do enunciado ou falha.

| Arquivo | Observação |
|---|---|
| `apostila.c` | A versão ativa está sem `#include <stdio.h>`. |
| `aprovado-arquivo.c` | Não lê a quantidade de alunos da primeira linha e corta a última letra do nome. |
| `banco.c` | Exige que `credito.dat` já exista. Não consegue adicionar em uma posição vazia no meio do arquivo, por exemplo depois de excluir a conta. |
| `baskhara.c` | Não imprime nada quando Δ = 0. |
| `cavalo.c` | O laço não testa a última posição possível da prancha (30). A resposta não muda. |
| `cedulas.c` | Tem dois programas no mesmo arquivo. O primeiro erra as notas de 20 (`n2%50` em vez de `n%50`). |
| `comparacao_substrings.c` | Não reinicia a contagem direito nem compara posições consecutivas, então não resolve o problema. |
| `conversao_bases.c`, `numeracao_romana.c`, `littlejoao.c`, `soma_recursao.c`, `sequencia_sequencia.c` | Incompletos. |
| `fatorial_recursao.c` | A definição `fatorial(x)` não declara o tipo de `x`, o que o GCC atual rejeita. |
| `fibo_vetor.c` | A parte de Fibonacci está comentada, usa `int` (estoura perto de 47) e dimensiona o vetor por T, não por N. A parte ativa é uma tentativa incompleta do 5.4. |
| `frequencia_aprovado.c` | A conta do percentual está invertida e usa divisão inteira, mas o valor não é impresso. |
| `ganho.c` | Lê a sequência antes do ano, passa `ano` sem `&` e não imprime os pontos. |
| `hexadecimal.c` | Não imprime nada para 0. Declara `numero` como `int[]` em vez de `char[]`, o que o GCC atual rejeita. |
| `intervalo.c` | Imprime `[25,50]` em vez de `(25,50]`, e o mesmo nos dois intervalos seguintes. |
| `leds.c` | O vetor só comporta números de até 9 dígitos. |
| `maior_fator_primo.c` | Avança o divisor mesmo depois de dividir, então falha com fatores repetidos (com 12, por exemplo). |
| `mario_posicao.c` | Falha se todos os números forem negativos ou zero. |
| `matriz.c` | Só verifica a primeira linha e uma diagonal. A versão correta é a do `gaba(questao 5).c`. |
| `menor_nota_turma.c` | Falha se a primeira nota for inválida. |
| `quinta_menor_nota.c` | A ordenação lê uma posição além do fim do vetor, o que pode dar resposta errada (no exemplo do 4.9, imprimiu 7 em vez de 9). |
| `segunda_menor_nota.c` | Calcula "menor nota + 1", e não a segunda menor. |
| `sima_impar.c` | Só funciona se X > Y. |
| `string.c` | Acessa posições inválidas quando `t` é maior que `s`. |
| `tipos_triangulo.c` | Não trata o caso em que o primeiro lado é o maior de todos. |
| `vetor-freq.c` | Os laços usam `<=` e passam do fim do vetor. |
