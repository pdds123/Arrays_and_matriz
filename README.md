# Arrays(vetores) e Matrizes

PARTE 1 – CONCEITOS FUNDAMENTAIS

1. O que é um ARRAY?
O que é um Vetor?

Um vetor é uma estrutura usada para armazenar vários valores do mesmo tipo em uma única variável.

Exemplo de vetor:

A=[2,4,6,8]
---
4. Regras de ouro do Array
•	Tamanho fixo – quando você cria, decide quantas posições terá. Depois não pode aumentar nem diminuir.
•	Índice sempre começa em 0 (primeira posição é 0, segunda é 1, etc.)
•	Todos os elementos são do mesmo tipo (ex: só números, só textos, etc.)
•	Acesso direto: você vai direto na posição que quer – é muito rápido
---
# Regras do array
Um array armazena vários elementos em uma única estrutura.
Todos os elementos devem ser do mesmo tipo.
Cada elemento possui uma posição chamada índice.
O índice normalmente começa em 0.
O tamanho do array é definido pela quantidade de posições.
---
# Primeiro Exercicio
#include <stdio.h>

int main() {
    // Array com números
    int numeros[5] = {10, 20, 30, 40, 50};
    
    // Mostrando cada número com sua posição (índice)
    printf("Posicao 0: %d\n", numeros[0]);
    printf("Posicao 1: %d\n", numeros[1]);
    printf("Posicao 2: %d\n", numeros[2]);
    printf("Posicao 3: %d\n", numeros[3]);
    printf("Posicao 4: %d\n", numeros[4]);
    
    return 0;
}
SAÍDA:
text
Posicao 0: 10
Posicao 1: 20
Posicao 2: 30
Posicao 3: 40
Posicao 4: 50
---

🧱 #PARTE 2 – O que é uma MATRIZ?

Uma matriz é uma estrutura de dados formada por linhas e colunas, usada para armazenar vários elementos do mesmo tipo de forma organizada.
---
Uma matriz é composta por linhas e colunas.
Todos os elementos devem ser do mesmo tipo.
Cada elemento possui uma posição identificada por linha e coluna.
Os índices normalmente começam em 0.
O tamanho da matriz é definido pela quantidade de linhas e colunas.
---
#include <stdio.h>

int main() {
    // Matriz 2x2 (2 linhas, 2 colunas)
    int matriz[2][2] = {
        {1, 2},  // linha 0
        {3, 4}   // linha 1
    };
    
    // Mostrando cada número com sua posição (linha, coluna)
    printf("Posicao [0][0]: %d\n", matriz[0][0]);
    printf("Posicao [0][1]: %d\n", matriz[0][1]);
    printf("Posicao [1][0]: %d\n", matriz[1][0]);
    printf("Posicao [1][1]: %d\n", matriz[1][1]);
    
    return 0;
}
SAÍDA:
text
Posicao [0][0]: 1
Posicao [0][1]: 2
Posicao [1][0]: 3
Posicao [1][1]: 4
---


