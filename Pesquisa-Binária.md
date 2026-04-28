Pesquisa Binária ou *binary search* é usado para procurar um item em uma lista *ordenada* de forma muito eficiente, conciste em dividir a lista ao meio, comparando o meio da lista até que sobre apenas um local possível para a busca, pertencendo ao paradigma ***"Dividir e conquistar"***

É usado o termo *binário* por causa do espaço de busca no vetor é sempre divido ao meio ( por 2 )

## Passo a passo
São apenas 2 passos, bem simples:
1. Ordenamos a lista
2. Aplicamos o algoritmo de busca binária

## Exemplo
Imagine que queremos buscar o número 7 em uma lista de 10 elementos
```python
lista = [1,2,3,3,4,5,6,7,8,9]
```
### Teoria
<img width="1353" height="677" alt="Screenshot 2026-04-28 at 14 01 06" src="https://github.com/user-attachments/assets/a15a1f3c-2987-4c51-b520-79ec0cf3b846" />

Observe que as variáveis ***inicial, meio e final*** são ponteiros que irão dizer em que parte da lista nos estamos.

<img width="1359" height="636" alt="Screenshot 2026-04-28 at 14 02 10" src="https://github.com/user-attachments/assets/711a5eb9-102b-4b19-9612-80b8505cc552" />

1. Determinar o meio, no exemplo determinamos o meio como o indíce 4
2. Compara o valor do meio se é igual o valor que estamos procurando
   - > 7 é igual a 4 ? Falso
3. Verificar se o valor procurado é maior ou menor que o valor central
   - > 7 é maior do que 4 ? Verdadeiro
   - Então se o nossa lista está ordenada é o valor procurado é maior que o valor central, podemos concluir que o valor procurado está do lado direto da lista e não do lado esquerdo. Ou seja, todas as posições do valor central e incluindo o valor central, podem ser descartadas.
4. Mudamos o valor inicial para a próxima posição depois da central
5. Assim podemos calcular o novo valor do meio

<img width="1364" height="658" alt="Screenshot 2026-04-28 at 14 02 52" src="https://github.com/user-attachments/assets/0fa9778f-24cc-460a-844c-4e1cf31f5235" />
1. Comparar a posição central com o valor procurado
   - > 7 é igual a 7 ? Verdadeiro
> Encontramos o valor em apenas 2 passos!

### Matemática
Com base matemática, podemos calcular a quantidade máxima de passos que será realizado pelo algoritmo para encontrar o valor de X. Para calcular, utilizaremos o ***log de base 2***.

<img width="452" height="123" alt="Screenshot 2026-04-28 at 14 24 59" src="https://github.com/user-attachments/assets/09d5f2c7-e323-4fc1-8c2d-cc9bd94fe6c0" />

Aproximadamente, fazemos 3 comparações para encontrar um valor dentro de uma lista de 10 posições.

Observe na imagem abaixo, que em uma lista de 1000 posições, será realizado aproximadamente 9 comparações, podemos encontrar o valor dentro da lista.

<img width="465" height="124" alt="Screenshot 2026-04-28 at 14 28 57" src="https://github.com/user-attachments/assets/d31ccacc-d23d-43e3-960d-819be99bbcfa" />

---

## Código
```python
def binarySearch(arr, x):
   low = 0
   high = len(arr) - 1
  
   while low <= high:
       mid = low + (high - low) // 2

       if arr[mid] == x:
            return mid
       elif arr[mid] < x:
       # x é maior que o meio, ignoramos o lado esquerdo
            low = mid + 1
       else:
       # x é menor que o meio, ignoramos o lado direito
            high = mid - 1

   return -1
```

Para encontrar o meio fazemos:

1. high - low
   - Calcular o tamanho do intervalo
2. (high - low) // 2
   - Pegamos a metade do intervalo. "// 2" é o operador de divisão inteiro ( floor division ), servindo para arredondar a divisão para baixo
3. low + ...
   - Desloca essa metade a partir do inicio

```python
low = 2
high = 10

mid = 2 + (10 - 2) // 2
mid = 2 + 8 // 2
mid = 2 + 4
mid = 6
```

O meio entre 2 e 10 é 6.
