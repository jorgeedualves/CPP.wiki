

- **Instrução switch**
    
    A declaração `switch` em C++ é uma estrutura de controle que permite selecionar uma das várias opções com base no valor de uma expressão. É uma maneira mais concisa e eficiente de lidar com várias escolhas em comparação com uma sequência de instruções `if-else`.
    
    A sintaxe básica de uma declaração `switch` é a seguinte:
    
    ```cpp
    switch (expressao) {
        case valor1:
            // bloco de código executado quando a expressão é igual a valor1
            break;
        case valor2:
            // bloco de código executado quando a expressão é igual a valor2
            break;
        // ...
        case valorN:
            // bloco de código executado quando a expressão é igual a valorN
            break;
        default:
            // bloco de código executado quando a expressão não corresponde a nenhum dos valores anteriores
            break;
    }
    ```
    
    Aqui estão alguns exemplos para ilustrar o conceito:
    
    ```cpp
    int main() {
        int opcao = 2;
    
        switch (opcao) {
            case 1:
                cout << "Opção 1 selecionada" << endl;
                break;
            case 2:
                cout << "Opção 2 selecionada" << endl;
                break;
            case 3:
                cout << "Opção 3 selecionada" << endl;
                break;
            default:
                cout << "Opção inválida" << endl;
                break;
        }
    
        return 0;
    }
    ```
    
    No exemplo acima, temos uma variável `opcao` que possui o valor `2`. A expressão `switch (opcao)` verifica o valor da variável `opcao` e, em seguida, executa o bloco de código associado ao caso correspondente.
    
    Neste caso, o valor `2` corresponde ao `case 2`, portanto, o código dentro desse bloco será executado, exibindo a mensagem "Opção 2 selecionada". Em seguida, a instrução `break` é usada para sair do `switch` e evitar a execução dos blocos de código dos casos subsequentes.
    
    Se o valor da expressão `opcao` não corresponder a nenhum dos casos definidos, o bloco de código dentro do `default` será executado. Nesse exemplo, como `opcao` é igual a `2`, o bloco de código do `default` não será executado.
    
    É importante observar que o `break` é usado após cada bloco de código de caso para evitar a execução contínua nos casos subsequentes. Se o `break` for omitido, a execução do `switch` continuará nos casos seguintes, mesmo se a expressão não corresponder a eles.
    
    A instrução `default` é opcional e é executada quando a expressão não corresponde a nenhum dos casos definidos. Se não houver `default`, nenhum código será executado se a expressão não corresponder a nenhum dos casos.
    
    A declaração `switch` é frequentemente usada em situações em que várias opções precisam ser avaliadas com base em um valor específico. É uma maneira eficiente de simplificar o código e torná-lo mais legível quando várias decisões precisam ser tomadas.