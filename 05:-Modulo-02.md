## **Projeto: [Modulo 02](https://github.com/jorgeedualves/CPP/tree/main/Modulo_02)**

### Polimorfismo ad-hoc

O polimorfismo ad-hoc, também conhecido como sobrecarga de função, é uma forma de polimorfismo em C++. Ele permite que você defina várias funções com o mesmo nome, mas com parâmetros diferentes, permitindo que você execute a função apropriada com base nos tipos dos argumentos passados para ela.

A sobrecarga de função é uma técnica poderosa em C++ que permite que você crie várias versões de uma função com o mesmo nome, mas com comportamentos diferentes, dependendo dos tipos dos argumentos. Isso é útil quando você deseja realizar a mesma operação em diferentes tipos de dados.

Aqui está um exemplo para ilustrar o polimorfismo ad-hoc em C++:

```cpp
#include <iostream>

// Função sobrecarregada para somar dois inteiros
int soma(int a, int b) {
    return a + b;
}

// Função sobrecarregada para concatenar duas strings
std::string soma(std::string a, std::string b) {
    return a + b;
}

int main() {
    int resultado1 = soma(3, 4);
    std::string resultado2 = soma("Hello, ", "world!");

    std::cout << "Resultado 1: " << resultado1 << std::endl;
    std::cout << "Resultado 2: " << resultado2 << std::endl;

    return 0;
}
```

Neste exemplo, temos duas versões da função `soma`: uma que soma dois números inteiros e outra que concatena duas strings. Dependendo dos tipos dos argumentos passados, o compilador selecionará automaticamente a versão correta da função `soma` para executar.

No `main()`, chamamos a função `soma` duas vezes: uma vez com dois inteiros e outra vez com duas strings. O compilador selecionará automaticamente a versão apropriada da função `soma` com base nos tipos dos argumentos, permitindo que realizemos operações diferentes com base nos tipos de dados.

O polimorfismo ad-hoc é uma maneira flexível e conveniente de lidar com diferentes tipos de dados em C++, permitindo que você escreva código mais genérico e reutilizável.

***
### Copy constructor

O copy constructor, ou construtor de cópia, é um tipo especial de construtor em C++ que é usado para criar um novo objeto a partir de um objeto existente do mesmo tipo. Ele realiza uma cópia profunda dos membros do objeto original para o novo objeto, garantindo que os dados sejam replicados corretamente.

A sintaxe básica para definir um copy constructor em C++ é a seguinte:

```cpp
class MyClass {
public:
    MyClass(); // Construtor padrão
    MyClass(const MyClass& other); // Construtor de cópia
    // Outros membros e métodos da classe
};
```
Aqui estão alguns pontos importantes sobre o copy constructor:

    O copy constructor recebe uma referência constante para um objeto do mesmo tipo como parâmetro. Isso permite que o objeto original seja passado para o construtor de cópia sem modificar seus valores.

    O construtor de cópia cria uma cópia profunda dos membros do objeto original. Ou seja, ele deve garantir que os dados dos membros do objeto original sejam replicados de forma adequada para o novo objeto. Isso é especialmente importante quando há recursos dinamicamente alocados, como ponteiros, que precisam ser tratados corretamente.

    O copy constructor é chamado automaticamente em várias situações, como quando um objeto é passado por valor para uma função, quando um objeto é retornado por valor de uma função ou quando um objeto é inicializado com outro objeto do mesmo tipo.

A implementação do copy constructor pode variar dependendo das necessidades específicas da classe. No entanto, geralmente envolve a criação de um novo objeto e a cópia de cada membro individualmente. Se houver membros que são ponteiros ou recursos alocados dinamicamente, pode ser necessário usar alocação dinâmica de memória e copiar os valores apropriados.

Aqui está um exemplo básico de implementação de um copy constructor:

```cpp
#include <iostream>

class MyClass {
private:
    int* data;

public:
    MyClass() {
        data = new int(0);
    }

    // Copy constructor
    MyClass(const MyClass& other) {
        data = new int(*other.data);
    }

    ~MyClass() {
        delete data;
    }

    int getData() const {
        return *data;
    }
};

int main() {
    MyClass obj1;
    MyClass obj2 = obj1; // Chamada do copy constructor
    std::cout << obj2.getData() << std::endl; // Saída: 0

    return 0;
}
```
Neste exemplo, a classe MyClass possui um membro data que é um ponteiro para um inteiro. No construtor de cópia, um novo objeto é criado e o valor apontado pelo ponteiro data é copiado para o novo objeto. Isso garante que cada objeto tenha sua própria cópia dos dados.

O copy constructor desempenha um papel importante ao lidar com objetos em C++ e é especialmente útil quando há necessidade de cópias profundas de dados. Ele permite que você crie cópias seguras e independentes de objetos existentes, garantindo a integridade dos dados e o comportamento adequado do programa.

***
### Sobrecarga de Operador

A sobrecarga de operador em C++ permite que você forneça um significado especial aos operadores existentes da linguagem quando usados com tipos de dados personalizados. Isso significa que você pode definir o comportamento de operadores, como `+`, `-`, `*`, `/`, `==`, `<<`, entre outros, para trabalhar com seus próprios tipos de dados.

A sobrecarga de operador em C++ é realizada por meio da definição de funções especiais chamadas funções de sobrecarga de operador. Essas funções têm nomes específicos e seguem uma sintaxe predefinida, permitindo que você especifique o comportamento desejado para um operador específico.

Aqui estão alguns exemplos de sobrecarga de operador em C++:

**1. Operador de adição (+):**

```cpp
class Vetor {
public:
    int x;
    int y;
    
    Vetor operator+(const Vetor& other) const {
        Vetor resultado;
        resultado.x = this->x + other.x;
        resultado.y = this->y + other.y;
        return resultado;
    }
};

int main() {
    Vetor v1 {2, 3};
    Vetor v2 {4, 5};
    Vetor soma = v1 + v2;
    return 0;
}
```

Neste exemplo, sobrecarregamos o operador de adição (`+`) para a classe `Vetor`. Ao fazê-lo, podemos usar o operador de adição para somar dois objetos `Vetor`, onde a soma dos componentes `x` e `y` é realizada.

**2. Operador de inserção (<<):**

```cpp
class Pessoa {
private:
    std::string nome;
    int idade;
    
public:
    Pessoa(const std::string& n, int i) : nome(n), idade(i) {}
    
    friend std::ostream& operator<<(std::ostream& os, const Pessoa& pessoa) {
        os << "Nome: " << pessoa.nome << ", Idade: " << pessoa.idade;
        return os;
    }
};

int main() {
    Pessoa pessoa("João", 30);
    std::cout << pessoa << std::endl;
    return 0;
}
```

Neste exemplo, sobrecarregamos o operador de inserção (`<<`) para a classe `Pessoa`. Ao fazer isso, podemos usar o operador de inserção para imprimir informações sobre um objeto `Pessoa` diretamente em um fluxo de saída, como `std::cout`.

Esses são apenas alguns exemplos de sobrecarga de operador em C++. A linguagem oferece suporte à sobrecarga de uma variedade de operadores, incluindo aritméticos, relacionais, de atribuição, de deslocamento, de incremento/decremento, entre outros.

É importante observar que nem todos os operadores podem ser sobrecarregados em C++. Além disso, a sobrecarga de operador deve ser usada com cuidado e consistência, seguindo as melhores práticas e garantindo que o comportamento sobrecarregado seja intuitivo e consistente com o esperado pelo programador.

***
### Explicit

Em C++, o qualificador `explicit` é usado para controlar a conversão implícita de um tipo de dado. Quando um construtor ou um operador de conversão é marcado como `explicit`, isso significa que a conversão desse tipo não será realizada automaticamente de forma implícita pelo compilador.

Ao marcar um construtor ou um operador de conversão como `explicit`, você está instruindo o compilador a exigir uma conversão explícita, onde o programador deve fazer a conversão manualmente utilizando a sintaxe apropriada.

A principal finalidade do `explicit` é evitar conversões indesejadas e ambiguidades, especialmente quando a conversão pode ser considerada arriscada ou não intuitiva.

Aqui está um exemplo que demonstra o uso do `explicit` em um construtor:

```cpp
class MyClass {
public:
    explicit MyClass(int value) {
        // Construtor da classe
    }
};

void MyFunction(MyClass obj) {
    // Função que recebe um objeto MyClass como parâmetro
}

int main() {
    MyClass obj1(10); // Criação direta do objeto com o valor 10
    MyClass obj2 = 20; // Erro de compilação, conversão implícita não permitida

    MyFunction(obj1); // Passagem direta do objeto como parâmetro
    MyFunction(30); // Erro de compilação, conversão implícita não permitida

    return 0;
}
```

Neste exemplo, a classe `MyClass` possui um construtor marcado como `explicit`, o que significa que a conversão implícita a partir de um `int` para `MyClass` não é permitida. Portanto, quando tentamos criar um objeto `MyClass` usando uma atribuição direta (`MyClass obj2 = 20;`) ou passar um valor `int` diretamente para uma função (`MyFunction(30);`), ocorrerá um erro de compilação.

A utilização do `explicit` garante que a conversão seja feita explicitamente pelo programador, evitando conversões inesperadas e fornecendo um código mais claro e menos propenso a erros. É uma forma de garantir a intencionalidade das conversões de tipo no código.

***
### Forma de Classe Canônica Ortodoxa
A Forma de Classe Canônica Ortodoxa em C++98 refere-se à definição e implementação das operações de cópia e atribuição em uma classe de acordo com as práticas recomendadas na versão C++98 do padrão da linguagem. Nessa versão, existem três elementos principais a serem considerados:

1. Construtor de Cópia: O construtor de cópia cria um novo objeto a partir de um objeto existente, copiando seus valores. É responsável por garantir que os recursos alocados sejam copiados corretamente. O construtor de cópia tem a seguinte assinatura:

```cpp
Classe(const Classe& other);
```

1. Operador de Atribuição: O operador de atribuição permite atribuir os valores de um objeto existente a outro objeto da mesma classe. É importante garantir que os recursos alocados sejam liberados corretamente antes da atribuição. O operador de atribuição tem a seguinte assinatura:

```cpp
Classe& operator=(const Classe& other);
```

1. Destrutor: O destrutor é responsável por liberar os recursos alocados pela classe antes que um objeto seja destruído. Ele tem a seguinte assinatura:

```cpp
~Classe();
```

Implementar esses três elementos permite que a classe seja utilizada de forma segura em termos de cópia e atribuição. Eles garantem que os recursos sejam gerenciados corretamente e que as cópias sejam feitas de maneira segura, evitando vazamentos de memória e comportamentos inesperados.

É importante notar que, na versão C++98, a semântica de movimentação não está disponível. Portanto, não há necessidade de implementar construtores de movimentação ou operadores de movimentação.

Ao seguir a Forma de Classe Canônica Ortodoxa em C++98, você garante que as operações de cópia e atribuição em sua classe são tratadas corretamente, evitando erros comuns e promovendo um código robusto e confiável.


***
