# Código-Fonte - main.c

```c
include <stdio.h>

void exibir_menu() {
    printf("===============================\n");
    printf("   Calculadora Simples\n");
    printf("===============================\n");
    printf("Selecione uma operação:\n");
    printf("1. Adição\n");
    printf("2. Subtração\n");
    printf("3. Multiplicação\n");
    printf("4. Divisão\n");
    printf("5. Sair\n");
}

int main() {
    int opcao;
    double num1, num2, resultado;
    char continuar;

    do {
        exibir_menu();
        
        // Leitura da opção
        printf("Opção: ");
        if (scanf("%d", &opcao) != 1) {
            printf("Opção inválida! Por favor, insira um número de 1 a 5.\n");
            while (getchar() != '\n'); // Limpa o buffer
            continue;
        }
        
        // Validação da opção
        if (opcao < 1 || opcao > 5) {
            printf("Opção inválida! Por favor, insira um número de 1 a 5.\n");
            continue;
        }

        // Se a opção for 5, sai do loop
        if (opcao == 5) {
            printf("Obrigado por usar a calculadora! Até a próxima.\n");
            break;
        }

        // Leitura dos números
        printf("Digite o primeiro número: ");
        scanf("%lf", &num1);
        printf("Digite o segundo número: ");
        scanf("%lf", &num2);

        // Execução da operação escolhida
        switch (opcao) {
            case 1: // Adição
                resultado = num1 + num2;
                printf("Resultado: %.2f + %.2f = %.2f\n", num1, num2, resultado);
                break;
            case 2: // Subtração
                resultado = num1 - num2;
                printf("Resultado: %.2f - %.2f = %.2f\n", num1, num2, resultado);
                break;
            case 3: // Multiplicação
                resultado = num1 * num2;
                printf("Resultado: %.2f * %.2f = %.2f\n", num1, num2, resultado);
                break;
            case 4: // Divisão
                if(num2 != 0) {
                    resultado = num1 / num2;
                    printf("Resultado: %.2f / %.2f = %.2f\n", num1, num2, resultado);
                } else {
                    printf("Erro: Divisão por zero não é permitida.\n");
                }
                break;
        }

        // Perguntar se deseja continuar
        printf("Deseja realizar outra operação? (s/n): ");
        getchar(); // Limpa o buffer para ler o caractere
        scanf("%c", &continuar);
        
    } while (continuar == 's' || continuar == 'S');

    printf("Obrigado por usar a calculadora! Até a próxima.\n");
    return 0;
}
```

# Instruções para Compilação e Execução

1. **Compilar** o código:
   ```bash
   gcc -o calculadora main.c
   ```

2. **Executar** o programa:
   ```bash
   ./calculadora
   ```

# Explicação do Código

- **Menu**: O menu é exibido ao usuário e permite a escolha de operações.
- **Leitura de Entrada**: Lê a opção e os números, validando se a entrada é correta. Se a entrada for inválida, pede uma nova entrada.
- **Operações**: Realiza a operação escolhida e exibe os resultados.
- **Continuação**: Pergunta ao usuário se deseja realizar outra operação e responde de acordo.

Com este código, você tem uma calculadora simples que atende a todos os requisitos solicitados!
