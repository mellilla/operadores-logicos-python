# OPERADORES LÓGICOS EM PYTHON

| OPERADOR LÓGICO | DESCRIÇÃO     | EXEMPLO                |
| :-------- | :------- | :------------------------- |
| `NOT` | `Negação Lógica` | not True |
| `AND` | `E lógico` | True and False |
| `OR` | `OU lógico` | False or True |


(a) not True ⇨ Representa um resultado falso

(b) True and False ⇨ O E/and é um operador lógico que VERIFICA se uma condição e a outra atendem AO MESMO TEMPO a expressão desejada

(c) False or True ⇨ Verifica se uma expressão é falsa OU outra expressão é verdadeira



## TABELA DA VERDADE

Compara se em uma expressão você tiver duas partes, e essas duas partes estiverem usando operador lógico:

`1) CONJUNÇÃO`
* Rígido
* 'AND'
* Apenas considera V se TODOS forem V

| A | B     | A `AND` B                |
| :-------- | :------- | :------------------------- |
| `V` | `V` | V |
| `V` | `F` | F |
| `F` | `V` | F |
| `F` | `F` | F |

#

`2) DISJUNÇÃO`
* Flexível
* 'OR'
* Só precisa que uma parte seja V para que a expressão seja considerada V.

| A | B     | A `OR` B                |
| :-------- | :------- | :------------------------- |
| `V` | `V` | V |
| `V` | `F` | V |
| `F` | `V` | V |
| `F` | `F` | F |

#

`3) NEGAÇÃO`
* Inversão
* 'NOT'
* Acontece a inversão do Verdadeiro e Falso, que são resultados lógicos.

| A | `NOT` A  |
| :-------- | :------- |
| `V` | F |
| `F` | V |


#

`4) NEGAÇÃO DA DISJUNÇÃO`
* 'not OR
* Inversão de resultado na tabela que usa o 'OR'


| A | B     | A `NOR` B                |
| :-------- | :------- | :------------------------- |
| `V` | `V` | F |
| `V` | `F` | F |
| `F` | `V` | F |
| `F` | `F` | V |




## EXERCÍCIO PRÁTICO 1

 O que será exibido ao digitarmos as seguintes linhas de comando?


### a)
```python
True and False
```

#### Resposta
O operador lógico 'AND' é rígido. Se uma das partes é falsa, o resultado vai ser False.

### b)
```python
True or False
```

#### Resposta
Sendo o operador lógico 'OR' flexível, vai resultar em True, porque uma das partes é verdadeira.


### c)
```python
not(True) and False
```

#### Resposta
Como not(True) = False, então false e false resulta em False.


### d)
```python
not(True and False)
```

#### Resposta
Primeiro resolve o que está entre parênteses. Se true and false resulta em False, not(False) se transformará em True.


### e)
```python
(10 < 0) and (10 > 2)
```

#### Resposta
10 é menor que 0? Não, logo, False.

10 é maior que 2? Sim, então é True.

Se tenho False de um lado, e True do outro, e o operador lógico é o rígido 'AND', o resultado final será False.

### f)
```python
(10 < 0) or (10 > 2)
```

#### Resposta
10 é menor que 0? Não. Então False.

10 é maior que 2? Sim, portanto é True.

Se tenho False 'OR' True, o resultado final será verdadeiro, pois o operador lógico 'OR' só precisa que uma das condições seja satisfeita para ser True.


### g)
```python
not(10 < 0) or (10 > 2)
```

#### Resposta
10 é menor que 0? Não. Então False. MAS como tem um "not" ao sair do parênteses, esse primeiro resultado se transformará em True.

10 é maior que 2? Sim, portanto é True.

Se tenho True com True, o resultado de True or True será verdadeiro, que resultará em True.


### h)
```python
not(10 < 0 or 10 > 2)
```

#### Resposta
**Dentro do parênteses tenho**:

10 é menor que 0? Não, então é False.

10 é maior que 2? Sim, logo, True.

False or True resulta em True.

Saindo do parênteses, porém, temos o "not" na frente, invertend o resultado em 'not True', ou seja, vira False!


## EXERCÍCIO PRÁTICO 2

Resolva as expressões lógicas abaixo:


### a)
```python
S = (not(1 == 2)) and (3 < 4)
```

#### Resposta
```python
S = (not(1 == 2)) and (3 < 4)
S = (not(False)) and (True)
S = (True) and (True)
S = True
```


### b)
```python
S = (1 < 2) or (3 > 4)
```

#### Resposta
```python
S = (1 < 2) or (3 > 4)
S = True or False
S = True
```


### c)
```python
S = ((2 == 2) and (3 > 4)) or (3 > 4)
```

#### Resposta
```python
S = ((2 == 2) and (3 > 4)) or (3 > 4)
S = (True and False) or False
S = False or False
S = False
```
