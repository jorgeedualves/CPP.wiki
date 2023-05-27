## Projeto: [Modulo 09](https://github.com/jorgeedualves/CPP/tree/main/Modulo_09)

### try-catch

Em C++, o bloco `try-catch` é usado para capturar e lidar com exceções lançadas durante a execução de um bloco de código. Ele permite que você escreva um código que possa lidar com erros e tomar ações apropriadas quando uma exceção ocorre.

A estrutura básica do `try-catch` é a seguinte:

```cpp
try {
    // Bloco de código que pode lançar uma exceção
} catch (TipoExcecao1& ex1) {
    // Bloco de código para lidar com a exceção TipoExcecao1
} catch (TipoExcecao2& ex2) {
    // Bloco de código para lidar com a exceção TipoExcecao2
} catch (...) {
    // Bloco de código para lidar com quaisquer outras exceções não capturadas anteriormente
}
```

Aqui está uma descrição dos componentes do `try-catch`:

- O bloco `try` contém o código que pode lançar uma exceção. É dentro deste bloco que você deve colocar o código suscetível a erros ou que possa gerar exceções.
- Os blocos `catch` especificam os tipos de exceção que você deseja capturar e tratá-los. Cada bloco `catch` possui um tipo de exceção seguido por uma variável (por referência) que receberá a exceção lançada. Dentro do bloco `catch`, você pode escrever código para lidar com a exceção de acordo com suas necessidades.
- O último bloco `catch (...)` é opcional e captura qualquer exceção que não tenha sido capturada pelos blocos `catch` anteriores. Isso pode ser útil quando você deseja lidar com todas as exceções de maneira genérica.

Aqui está um exemplo simples que demonstra o uso do `try-catch` em C++:

```cpp
#include <iostream>

int main() {
    try {
        int divisor = 0;
        int resultado = 10 / divisor; // Divisão por zero, lançará uma exceção

        std::cout << "Resultado: " << resultado << std::endl;
    } catch (std::exception& ex) {
        std::cout << "Ocorreu uma exceção: " << ex.what() << std::endl;
    }

    return 0;
}
```

Neste exemplo, estamos tentando dividir o número 10 por zero, o que resultará em uma exceção `std::exception`. Dentro do bloco `try`, essa exceção é lançada e, em seguida, capturada pelo bloco `catch`, onde exibimos uma mensagem de erro.

O uso do `try-catch` permite que você trate exceções de maneira adequada e adote medidas corretivas ou alternativas quando ocorrerem. É importante ressaltar que o bloco `catch` só é executado se uma exceção for lançada dentro do bloco `try`. Caso contrário, o fluxo do programa continuará normalmente.