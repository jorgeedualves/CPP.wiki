## Projeto: [Modulo 08](https://github.com/jorgeedualves/CPP/tree/main/Modulo_08)

***
### Contêineres Modelados

Em C++, os contêineres modelados (modeled containers) são uma abordagem para criar estruturas de dados genéricas que se comportam de maneira semelhante aos contêineres da biblioteca padrão, como `std::vector`, `std::list`, `std::map`, entre outros. Esses contêineres modelados são projetados para serem usados com algoritmos genéricos, permitindo que você escreva código que seja independente do tipo de contêiner subjacente.

Os contêineres modelados são implementados usando templates e são definidos por meio de um conjunto de requisitos que devem ser atendidos pelo contêiner subjacente para ser considerado um contêiner modelado válido. Esses requisitos incluem operações e tipos específicos que o contêiner deve suportar.

Ao modelar um contêiner em C++, você define uma interface comum que especifica as operações que o contêiner deve oferecer, como inserção de elementos, remoção, acesso a elementos, iteração, entre outros. Essa interface comum é definida usando templates e metaprogramação para garantir a compatibilidade com diferentes tipos de contêineres subjacentes.

Os contêineres modelados são usados em conjunto com algoritmos genéricos, como aqueles fornecidos na biblioteca padrão, para realizar operações comuns em contêineres, independentemente do tipo subjacente. Isso permite escrever código genérico e reutilizável, reduzindo a duplicação de código.

Além dos contêineres modelados fornecidos pela biblioteca padrão, é possível criar seus próprios contêineres modelados personalizados para atender às necessidades específicas do seu código.

Os contêineres modelados são uma poderosa ferramenta para criar abstrações genéricas em C++, permitindo a criação de algoritmos e estruturas de dados independentes do tipo subjacente. Eles desempenham um papel fundamental no paradigma de programação genérica em C++ e são amplamente utilizados em bibliotecas e frameworks.

Um exemplo de contêiner modelado em C++ é o conceito de um "Contêiner Sequencial". Esse conceito define os requisitos para um contêiner que suporta inserção, remoção e acesso sequencial aos elementos armazenados.

Aqui está um exemplo simplificado de como você poderia definir um contêiner sequencial modelado:

```cpp
template <typename Container>
concept SequentialContainer = requires(Container c) {
    typename Container::value_type;
    { c.begin() } -> typename Container::iterator;
    { c.end() } -> typename Container::iterator;
    { c.insert(typename Container::iterator, typename Container::value_type) };
    { c.erase(typename Container::iterator) };
    { c.size() } -> std::size_t;
    // Outros requisitos do contêiner sequencial...
};
```

Nesse exemplo, estamos usando a sintaxe de conceito introduzida no C++20 para definir o conceito de `SequentialContainer`. O conceito exige que o contêiner fornecido tenha uma definição de `value_type` (o tipo dos elementos armazenados), um método `begin()` e `end()` que retornam iteradores para o início e o fim do contêiner, métodos `insert()` e `erase()` para inserção e remoção de elementos, e um método `size()` que retorna o número de elementos no contêiner.

Com esse conceito definido, podemos usar a verificação de conceito em uma função genérica para garantir que somente contêineres sequenciais sejam usados:

```cpp
template <SequentialContainer Container>
void processContainer(const Container& container) {
    // ... código que processa o contêiner sequencial ...
}
```

A função `processContainer()` só será instanciada para tipos que atendam aos requisitos do conceito `SequentialContainer`. Isso permite escrever código genérico que pode trabalhar com qualquer contêiner sequencial válido, como `std::vector`, `std::list`, `std::deque`, entre outros.

Os contêineres modelados permitem escrever código genérico que pode ser usado com diferentes tipos de contêineres, desde que eles atendam aos requisitos especificados pelo conceito. Isso promove a reutilização de código e a abstração de algoritmos e estruturas de dados em C++.


***

### Itereradores:


Em C++, os iteradores são objetos que permitem percorrer e acessar elementos de uma sequência de dados, como um contêiner ou uma estrutura de dados. Eles fornecem uma interface comum para trabalhar com diferentes tipos de sequências de forma genérica.

Os iteradores têm semelhanças com os ponteiros em C, pois podem ser usados para percorrer e acessar elementos de uma sequência de forma eficiente. No entanto, os iteradores oferecem uma abstração mais poderosa e flexível, permitindo que você trabalhe com diferentes tipos de sequências de maneira uniforme.

Em C++, existem diferentes tipos de iteradores, cada um com diferentes recursos e níveis de funcionalidade:

1. Iteradores de Input (entrada): São utilizados apenas para leitura de elementos da sequência. Eles permitem a iteração sequencial sobre os elementos em uma única direção, avançando para o próximo elemento. Exemplos incluem `std::istream_iterator` e `std::vector<int>::iterator`.
2. Iteradores de Output (saída): São utilizados para escrever elementos em uma sequência. Eles permitem a iteração sequencial sobre os elementos, avançando para o próximo elemento e modificando seu valor. Exemplos incluem `std::ostream_iterator` e `std::back_inserter`.
3. Iteradores de Forward (avanço): São semelhantes aos iteradores de input, mas também permitem a modificação dos elementos da sequência. Eles suportam operações de leitura e escrita, mas não permitem voltar para elementos anteriores. Exemplos incluem `std::forward_list<int>::iterator` e `std::list<int>::iterator`.
4. Iteradores de Bidirectional (bidirecional): São semelhantes aos iteradores de forward, mas também permitem mover-se para trás na sequência. Eles suportam operações de leitura e escrita, assim como operações de avanço e retrocesso. Exemplos incluem `std::list<int>::iterator` e `std::deque<int>::iterator`.
5. Iteradores de Random Access (acesso aleatório): São os mais poderosos e completos tipos de iteradores. Eles suportam todas as operações dos iteradores bidirecionais, além de permitirem acesso direto e aleatório a qualquer elemento da sequência. Exemplos incluem `std::vector<int>::iterator` e `std::array<int, N>::iterator`.

Os iteradores fornecem uma interface consistente para iteração sobre uma sequência de dados, independentemente do tipo de contêiner subjacente. Isso permite que algoritmos genéricos sejam aplicados a diferentes contêineres sem a necessidade de conhecer os detalhes internos de cada um.

Ao utilizar iteradores, você pode percorrer elementos de uma sequência usando loops, como `for` ou `while`, ou usar algoritmos genéricos fornecidos pela biblioteca padrão, como `std::for_each`, `std::transform`, `std::find`, entre outros.

Os iteradores são uma parte essencial da programação em C++ e são amplamente utilizados para manipular e processar dados em contêineres e estruturas de dados. Eles oferecem uma abstração poderosa e flexível que facilita o desenvolvimento de código genérico e reutilizável.

Aqui está um exemplo simples de como usar iteradores em C++ para percorrer e imprimir os elementos de um `std::vector`:

```cpp
#include <iostream>
#include <vector>

int main() {
    std::vector<int> numbers = {1, 2, 3, 4, 5};

    // Iterando sobre o vetor usando um iterador
    std::vector<int>::iterator it;
    for (it = numbers.begin(); it != numbers.end(); ++it) {
        std::cout << *it << " ";
    }
    std::cout << std::endl;

    return 0;
}
```

Neste exemplo, declaramos um `std::vector<int>` chamado `numbers` e inicializamos com alguns números. Em seguida, declaramos um iterador `it` do tipo `std::vector<int>::iterator` e o inicializamos com `numbers.begin()`, que aponta para o primeiro elemento do vetor.

Em seguida, utilizamos um loop `for` para percorrer os elementos do vetor. A condição de parada é `it != numbers.end()`, que verifica se o iterador atingiu o final do vetor. A cada iteração, imprimimos o valor apontado pelo iterador usando `*it`, que é o operador de desreferência.

Ao executar o programa, ele imprimirá os números do vetor:

```cpp
1 2 3 4 5
```

Este é um exemplo básico de como usar um iterador para percorrer um contêiner em C++. Você pode aplicar diferentes operações e algoritmos aos elementos usando iteradores, como modificá-los, pesquisá-los, filtrá-los, entre outros. Os iteradores fornecem uma maneira conveniente e genérica de trabalhar com sequências de dados em C++.


***
### Algorithn:

A biblioteca `<algorithm>` em C++ fornece uma ampla variedade de algoritmos genéricos para trabalhar com sequências de elementos. Esses algoritmos são implementados como funções e podem ser usados para executar várias operações em contêineres, como ordenação, pesquisa, transformação, contagem, remoção e muito mais. A biblioteca `<algorithm>` é parte da biblioteca padrão do C++ e é uma das partes mais poderosas e úteis da linguagem.

Alguns dos algoritmos populares fornecidos pela biblioteca `<algorithm>` incluem:

1. `std::sort`: Ordena os elementos em uma sequência em ordem crescente ou com base em um critério personalizado.
2. `std::find`: Procura por um elemento específico em uma sequência e retorna um iterador para a primeira ocorrência encontrada.
3. `std::transform`: Aplica uma operação ou função em cada elemento de uma sequência e armazena os resultados em outro contêiner.
4. `std::count`: Conta o número de ocorrências de um determinado elemento em uma sequência.
5. `std::accumulate`: Calcula a soma ou um valor acumulado de todos os elementos em uma sequência.
6. `std::reverse`: Inverte a ordem dos elementos em uma sequência.
7. `std::remove`: Remove um elemento específico da sequência, reorganizando os elementos restantes.
8. `std::unique`: Remove elementos duplicados consecutivos em uma sequência.
9. `std::binary_search`: Verifica se um determinado elemento está presente em uma sequência ordenada.
10. `std::copy`: Copia os elementos de uma sequência para outra sequência.

Esses são apenas alguns exemplos dos muitos algoritmos disponíveis na biblioteca `<algorithm>`. Cada algoritmo tem uma funcionalidade específica e é projetado para trabalhar com diferentes tipos de sequências, como vetores, listas, mapas, entre outros. Os algoritmos são implementados de forma genérica, o que significa que podem ser usados com diferentes tipos de elementos e contêineres, desde que os requisitos de interface sejam atendidos.

Ao utilizar a biblioteca `<algorithm>`, você pode escrever código mais conciso, eficiente e legível, evitando a necessidade de implementar algoritmos comuns manualmente. Além disso, a biblioteca `<algorithm>` promove a reutilização de código e segue os princípios de programação genérica, permitindo que você escreva código genérico que funcione com uma ampla variedade de tipos de dados.

Para usar os algoritmos da biblioteca `<algorithm>`, é necessário incluir o cabeçalho correspondente no seu programa:

```cpp
#include <algorithm>
```

Em seguida, você pode chamar os algoritmos diretamente, passando os argumentos apropriados, como sequências, funções de comparação ou predicados, iteradores, entre outros.

A biblioteca `<algorithm>` é uma ferramenta poderosa para trabalhar com dados em C++. Ela simplifica e agiliza o desenvolvimento, permitindo que você se concentre na lógica do seu programa em vez de implementar algoritmos comuns

Aqui está um exemplo de uso da biblioteca `<algorithm>` para ordenar um vetor de números em ordem crescente:

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main() {
    std::vector<int> numbers = {5, 2, 8, 1, 9};

    // Ordenar os números em ordem crescente
    std::sort(numbers.begin(), numbers.end());

    // Imprimir os números ordenados
    for (int num : numbers) {
        std::cout << num << " ";
    }
    std::cout << std::endl;

    return 0;
}
```

Neste exemplo, declaramos um vetor de números chamado `numbers` e inicializamos com alguns valores desordenados. Em seguida, usamos o algoritmo `std::sort` da biblioteca `<algorithm>` para ordenar os elementos do vetor. Passamos os iteradores `numbers.begin()` e `numbers.end()` como argumentos para `std::sort`, que indicam o intervalo dos elementos a serem ordenados.

Após ordenar o vetor, usamos um loop `for` para percorrer os elementos ordenados e imprimir cada um deles.

Ao executar o programa, ele imprimirá os números em ordem crescente:

```cpp
1 2 5 8 9
```

Este é apenas um exemplo básico do uso da biblioteca `<algorithm>` para ordenação. A biblioteca `<algorithm>` fornece muitos outros algoritmos úteis, como `std::find`, `std::transform`, `std::count`, entre outros, que podem ser aplicados a diferentes tipos de dados e contêineres.