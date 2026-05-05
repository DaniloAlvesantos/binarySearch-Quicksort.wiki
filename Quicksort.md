Quicksort é um algoritmo de ordenação (*sort algorithm*) que pertence ao mesmo paradigma de “dividir e conquistar” da pesquisa binária.

## Passo a passo
1. Escolher um pivô  
2. Implementação recursiva: a cada interação, dividimos a lista em duas partes e encontramos a posição correta do pivô, de modo que toda a esquerda seja menor que o pivô e toda a direita seja maior que ele  
3. Usamos dois ponteiros: ***i*** e ***j***

## Regras
O ***j*** percorre a lista até encontrar um valor menor que o pivô. Quando isso acontecer, incrementamos o ***i*** em 1 e trocamos de lugar o ***j*** com o ***i***.

## Exemplo
Imagine que queremos ordenar esta lista com 10 elementos, lembrando que o pivô é o último elemento da lista:

```Python
lista = [9,4,3,8,2,7,0,6,1,5]
```
<img width="1071" height="273" alt="Screenshot_2026-05-05_14-45-04" src="https://github.com/user-attachments/assets/8cfaf900-8429-4bb9-87db-10e44c261ea1" />

Observa-se que i começa apontando para nada (i = -1). Em seguida, fazemos a verificação: 9 < 5? Falso, então não incrementamos o i nem trocamos as posições.

<img width="1071" height="273" alt="Screenshot_2026-05-05_14-45-34" src="https://github.com/user-attachments/assets/1b84dd93-bae2-459e-beb1-bfcb87e645c6" />

Agora j está na segunda posição da lista (j = 1). 4 < 5? Verdadeiro. Então devemos incrementar i em 1 e trocar a posição de i com j.

<img width="837" height="199" alt="Screenshot_2026-05-05_14-47-10" src="https://github.com/user-attachments/assets/097d889c-fb91-4db4-a5ae-d9e46036e37a" />

Agora, com as posições trocadas, i passa a ser 0.

<img width="837" height="199" alt="Screenshot_2026-05-05_14-47-18" src="https://github.com/user-attachments/assets/4be79bf2-f295-4995-8791-4af488238b9a" />

3 < 5? Verdadeiro.

<img width="837" height="199" alt="Screenshot_2026-05-05_14-47-25" src="https://github.com/user-attachments/assets/42118474-a91d-46f2-a2b9-1c8f3f3f30dc" />

Trocamos as posições novamente, sendo i = 1.

<img width="837" height="199" alt="Screenshot_2026-05-05_14-47-35" src="https://github.com/user-attachments/assets/f4dc6459-1a2e-4fd2-b9af-918f3ff1eaa0" />

8 < 5? Falso, continua.
2 < 5? Verdadeiro

<img width="837" height="199" alt="Screenshot_2026-05-05_14-47-44" src="https://github.com/user-attachments/assets/73c3b4aa-864c-48ba-ada0-55e1907c76f5" />

Damos continuidade até o final da lista, onde está o pivô.

<img width="837" height="199" alt="Screenshot_2026-05-05_14-47-56" src="https://github.com/user-attachments/assets/f251c359-d5dc-4070-8460-eb4dbeb36627" />

Aqui finalizamos a primeira interação do Quicksort: separamos todos os valores à direita maiores que o pivô e todos à esquerda menores que ele.

<img width="728" height="223" alt="Screenshot_2026-05-05_15-00-31" src="https://github.com/user-attachments/assets/0c571b1f-5138-4926-bc9d-123ecbc878f5" />

## Código
```python
def quicksort(arr, left, right):
    # Se left nao for menor que right chegamos ao fim da lista
    if left < right:
        pivot = partition(arr, left, right)

        quicksort(arr, left, pivot-1)
        quicksort(arr, pivot+1, right)

def partition(arr, left, right):
    pivot = arr[right]
    i = left - 1

    for j in range(left, right):
        if arr[j] <= pivot:
            i += 1
            arr[i], arr[j] = arr[j], arr[i]
    
    # Coloca o pivot na posição certa
    arr[i+1], arr[right] = arr[right], arr[i+1]
    
    # Retonar a posição do pivot
    return i + 1

lista = [3,2,1,0,4,7,9,8,6,5]

quicksort(lista, 0, len(lista) - 1)
```

Ao final, precisamos incrementar o i uma última vez e trocar o pivô com a posição final de j para colocá-lo no lugar correto. Essa posição corresponde ao ponto em que todos os elementos à esquerda são menores e todos à direita são maiores que o pivô.

```
arr[i+1], arr[right] = arr[right], arr[i+1]
```
