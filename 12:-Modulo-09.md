## Projeto: [Modulo 09](https://github.com/jorgeedualves/CPP/tree/main/Modulo_09)

***
### STL

A STL (Standard Template Library) em C++ é uma biblioteca padrão que fornece uma coleção de classes e algoritmos genéricos para manipulação de dados. Ela é uma parte essencial da biblioteca padrão do C++ e oferece uma variedade de componentes, como contêineres, iteradores, algoritmos e funções.

A STL é projetada para ser eficiente, flexível e fácil de usar. Ela é baseada em templates, o que significa que os componentes da STL podem ser parametrizados com diferentes tipos de dados, permitindo a reutilização de código e a criação de estruturas de dados e algoritmos genéricos.

Aqui está um exemplo que ilustra o uso de alguns componentes da STL:

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main() {
    // Criar um vetor de inteiros
    std::vector<int> numbers = {5, 2, 8, 1, 9};

    // Ordenar o vetor em ordem crescente
    std::sort(numbers.begin(), numbers.end());

    // Imprimir os números ordenados
    for (int num : numbers) {
        std::cout << num << " ";
    }
    std::cout << std::endl;

    // Encontrar o valor máximo no vetor
    int maxNumber = *std::max_element(numbers.begin(), numbers.end());
    std::cout << "Valor máximo: " << maxNumber << std::endl;

    // Verificar se o vetor está vazio
    bool isEmpty = numbers.empty();
    std::cout << "O vetor está vazio? " << (isEmpty ? "Sim" : "Não") << std::endl;

    return 0;
}
```
Neste exemplo, usamos a STL para realizar algumas operações em um vetor de inteiros. Primeiro, usamos a classe std::vector para criar um vetor chamado numbers e inicializamos com alguns valores.

Em seguida, usamos a função std::sort da biblioteca <algorithm> para ordenar os elementos do vetor em ordem crescente. Passamos os iteradores numbers.begin() e numbers.end() como argumentos para std::sort.

Depois, usamos a função std::max_element da biblioteca <algorithm> para encontrar o valor máximo no vetor. Ela retorna um iterador para o elemento máximo, e usamos o operador de desreferência * para obter o valor máximo em si.

Por fim, usamos a função std::vector::empty para verificar se o vetor está vazio.

Ao executar o programa, ele imprimirá os números ordenados, o valor máximo e se o vetor está vazio:

```cpp
1 2 5 8 9
Valor máximo: 9
O vetor está vazio? Não
```
Este é apenas um exemplo básico que demonstra o uso de alguns componentes da STL. A biblioteca STL oferece muitos outros contêineres, algoritmos e funções que podem ser explorados para resolver uma ampla variedade de problemas de programação.


