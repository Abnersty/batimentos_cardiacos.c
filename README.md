#include <stdio.h>
#include <locale.h>

int main() {
    // Configura acentuação (em sistemas que suportam locale)
    setlocale(LC_ALL, "Portuguese_Brazil");

    float idade, batidas;

    printf("Cálculo aproximado de batimentos cardíacos.\n");
    printf("Digite a idade da pessoa (em anos): ");
    scanf("%f", &idade);

    // Fórmula:
    // idade * dias * horas * minutos * segundos
    batidas = idade * 365.25 * 24 * 60 * 60;

    printf("\nNúmero aproximado de batidas do coração: %.0f\n", batidas);

    return 0;
}

# Cálculo aproximado de batimentos cardíacos

Programa simples em C que estima o número de batidas do coração de uma pessoa,
com base na idade em anos.

## 📌 Como funciona
A fórmula utilizada é:


Assim estimamos quantas vezes o coração bateu considerando:
- 365,25 dias por ano (contando anos bissextos)
- 24 horas
- 60 minutos
- 60 segundos

## ▶ Como compilar e executar

### Linux / Mac
```bash
gcc batimentos_cardiacos.c -o batimentos
./batimentos

