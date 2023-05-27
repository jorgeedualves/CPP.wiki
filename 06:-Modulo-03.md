## Projeto: [Modulo 3](https://github.com/jorgeedualves/CPP/tree/main/Modulo_03)

### Herança:

herança em C++98 é um recurso fundamental que permite criar uma relação hierárquica entre classes, onde uma classe derivada herda os membros e características de uma classe base. A herança é usada para estabelecer relações do tipo "é um" entre classes, permitindo reutilização de código e organização hierárquica de funcionalidades.

Em C++98, a herança é implementada usando classes base e classes derivadas, e as relações de herança podem ser de três tipos: pública, protegida e privada.

A herança pública (`public inheritance`) é o tipo mais comum, onde todos os membros públicos da classe base se tornam membros públicos da classe derivada. Os membros protegidos da classe base se tornam membros protegidos da classe derivada, mas não são acessíveis diretamente fora da hierarquia de classes. Os membros privados da classe base não são herdados.

A herança protegida (`protected inheritance`) é similar à herança pública, mas os membros públicos da classe base se tornam membros protegidos da classe derivada. Isso significa que eles só podem ser acessados pela classe derivada e por suas subclasses.

A herança privada (`private inheritance`) é um tipo especial de herança em que todos os membros públicos e protegidos da classe base se tornam membros privados da classe derivada. Isso significa que eles só podem ser acessados pela classe derivada e não são visíveis para o mundo externo.

Para declarar uma classe derivada em C++98, você usa a palavra-chave `class`, seguida pelo nome da classe derivada, seguido pela palavra-chave `: public`, `protected` ou `private`, seguida pelo nome da classe base.

Aqui está um exemplo simples de herança em C++98:

```cpp
class Animal { // Classe base
public:
    void comer() {
        std::cout << "Animal comendo." << std::endl;
    }
};

class Cachorro : public Animal { // Classe derivada
public:
    void latir() {
        std::cout << "Cachorro latindo." << std::endl;
    }
};

int main() {
    Cachorro dog;
    dog.comer(); // Método herdado da classe base
    dog.latir(); // Método da classe derivada
    return 0;
}
```

Neste exemplo, a classe `Animal` é a classe base e a classe `Cachorro` é a classe derivada. A classe derivada herda o método `comer()` da classe base e adiciona seu próprio método `latir()`. Através da herança, um objeto do tipo `Cachorro` pode acessar tanto o método herdado da classe base quanto seu próprio método.

A herança em C++98 é uma forma eficaz de organizar e reutilizar código, permitindo criar hierarquias de classes e estabelecer relações de herança entre elas.