## Projeto: [Modulo 04](https://github.com/jorgeedualves/CPP/tree/main/Modulo_04)

### Polimorfismo de subtipos:

O polimorfismo de subtipos em C++ é uma característica da linguagem que permite tratar objetos de classes derivadas como se fossem objetos da classe base. Isso significa que um objeto de uma classe derivada pode ser atribuído a um ponteiro ou referência da classe base, e as chamadas de métodos são resolvidas em tempo de execução com base no tipo real do objeto.

O polimorfismo de subtipos em C++ é alcançado através do uso de funções virtuais e ponteiros/referências para objetos. Para habilitar o polimorfismo de subtipos, a classe base deve ter pelo menos um método virtual. Um método virtual é declarado usando a palavra-chave `virtual` na declaração do método na classe base.

Aqui está um exemplo que ilustra o polimorfismo de subtipos em C++:

```cpp
class Animal { // Classe base
public:
    virtual void fazerSom() {
        std::cout << "O animal faz um som." << std::endl;
    }
};

class Cachorro : public Animal { // Classe derivada
public:
    void fazerSom() override {
        std::cout << "O cachorro late: Au Au!" << std::endl;
    }
};

class Gato : public Animal { // Classe derivada
public:
    void fazerSom() override {
        std::cout << "O gato mia: Miau!" << std::endl;
    }
};

int main() {
    Animal* animal1 = new Cachorro();
    Animal* animal2 = new Gato();

    animal1->fazerSom(); // Chama o método da classe Cachorro
    animal2->fazerSom(); // Chama o método da classe Gato

    delete animal1;
    delete animal2;

    return 0;
}
```

Nesse exemplo, a classe `Animal` é a classe base e as classes `Cachorro` e `Gato` são classes derivadas. A classe base possui um método virtual chamado `fazerSom()`. As classes derivadas sobrescrevem esse método e fornecem sua própria implementação.

No `main()`, criamos dois ponteiros para `Animal`, mas eles apontam para objetos das classes derivadas `Cachorro` e `Gato`. Quando chamamos o método `fazerSom()` através desses ponteiros, a chamada é resolvida em tempo de execução para o método apropriado da classe derivada real.

Isso ilustra o polimorfismo de subtipos em ação. Mesmo que os ponteiros sejam do tipo da classe base, eles podem chamar os métodos corretos das classes derivadas com base no tipo real do objeto.

O polimorfismo de subtipos permite escrever código flexível, reutilizável e extensível, onde a mesma interface pode ser usada para manipular diferentes tipos de objetos. Isso facilita a criação de hierarquias de classes e a implementação de comportamentos específicos para cada classe derivada.

***

### Classes Abstratas:

Em C++, uma classe abstrata é uma classe que não pode ser instanciada diretamente, mas serve como uma base para outras classes derivadas. Ela contém pelo menos um método virtual puro, também conhecido como função membro pura, que não possui implementação na classe abstrata. A presença de pelo menos um método virtual puro torna a classe abstrata.

As classes abstratas são úteis para definir uma interface comum para várias classes derivadas. Elas fornecem um contrato que as classes derivadas devem seguir, especificando quais métodos devem ser implementados. As classes derivadas devem implementar todos os métodos virtuais puros da classe base para se tornarem classes concretas.

A declaração de um método virtual puro na classe abstrata é feita utilizando a seguinte sintaxe:

```cpp
virtual tipoRetorno nomeMetodo() = 0;
```

A adição do " = 0" no final do método indica que ele é um método virtual puro, sem implementação.

Exemplo de uma classe abstrata:

```cpp
class Animal {
public:
    virtual void fazerSom() = 0; // Método virtual puro
};

class Cachorro : public Animal {
public:
    void fazerSom() override {
        std::cout << "O cachorro late: Au Au!" << std::endl;
    }
};

class Gato : public Animal {
public:
    void fazerSom() override {
        std::cout << "O gato mia: Miau!" << std::endl;
    }
};

int main() {
    Animal* animal1 = new Cachorro();
    Animal* animal2 = new Gato();

    animal1->fazerSom(); // Chama o método da classe Cachorro
    animal2->fazerSom(); // Chama o método da classe Gato

    delete animal1;
    delete animal2;

    return 0;
}
```

Nesse exemplo, a classe `Animal` é uma classe abstrata, pois possui um método virtual puro `fazerSom()`. As classes `Cachorro` e `Gato` são classes derivadas que herdam da classe `Animal` e implementam o método `fazerSom()`.

Observe que não é possível criar uma instância direta da classe `Animal`, pois ela é abstrata. No entanto, podemos criar ponteiros para `Animal` e atribuir a eles objetos das classes derivadas. Ao chamar o método `fazerSom()` através desses ponteiros, a chamada é resolvida em tempo de execução para o método apropriado da classe derivada real.

As classes abstratas fornecem uma maneira de definir uma interface comum para classes derivadas e promovem o polimorfismo de subtipos em C++. Elas são uma ferramenta poderosa para projetar hierarquias de classes e estabelecer um contrato entre a classe base e suas subclasses.

***

### Função Virtual Comum:

Uma função virtual comum é declarada na classe base usando a palavra-chave virtual, mas ela possui uma implementação concreta. Isso significa que a função virtual tem uma implementação padrão na classe base e pode ser chamada diretamente nessa classe, bem como nas classes derivadas. No entanto, as classes derivadas têm a opção de substituir a implementação da função virtual se necessário.

```cpp
class Shape {
public:
    virtual double area() const {
        return 0.0; // Implementação padrão
    }
};

class Circle : public Shape {
public:
    double area() const {
        // Implementação específica para círculos
    }
};
```

Nesse exemplo, a classe Shape contém uma função virtual area(), que tem uma implementação padrão que retorna 0.0. A classe derivada Circle substitui a implementação da função area() para calcular a área de um círculo específico.


***


### Função Virtual Pura:

Uma função virtual pura é declarada na classe base usando a palavra-chave virtual e a especificação = 0 no final da declaração. Uma função virtual pura não possui uma implementação na classe base, sendo puramente virtual. Isso significa que a classe base é considerada abstrata e não pode ser instanciada diretamente. As classes derivadas são obrigadas a fornecer uma implementação para a função virtual pura.

```cpp
class Shape {
public:
    virtual double area() const = 0; // Função virtual pura
};

class Circle : public Shape {
public:
    double area() const {
        // Implementação específica para círculos
    }
};
```

Nesse exemplo, a classe Shape contém uma função virtual pura area(), indicada pela especificação = 0. Isso torna a classe Shape abstrata e não pode ser instanciada. A classe derivada Circle é obrigada a fornecer uma implementação para a função area() para ser considerada uma classe concreta.

Resumindo, a diferença entre uma função virtual comum e uma função virtual pura é que a função virtual comum possui uma implementação concreta na classe base e pode ser chamada diretamente, enquanto a função virtual pura não possui uma implementação na classe base e exige que as classes derivadas forneçam uma implementação. A presença de uma função virtual pura torna a classe base abstrata e não pode ser instanciada.

***
### Deep e Shallow Copy

Em C++, a cópia de objetos pode ser classificada em dois tipos: cópia profunda (deep copy) e cópia superficial (shallow copy). Essas classificações se referem a como os dados são copiados entre objetos.

#### Deep Copy (Cópia Profunda):

A cópia profunda envolve a criação de um novo objeto e a cópia de todos os dados do objeto original para o novo objeto. Isso inclui copiar não apenas os valores dos membros de dados, mas também alocar novos recursos e copiar o conteúdo desses recursos.

Para realizar uma cópia profunda, normalmente é necessário definir um construtor de cópia personalizado ou sobrecarregar o operador de atribuição (=) para a classe. Dentro dessa implementação personalizada, você precisa garantir que os dados do objeto original sejam copiados de forma independente para o novo objeto, evitando o compartilhamento de recursos.

A cópia profunda é útil quando você deseja ter duas instâncias independentes de um objeto, onde as alterações em uma instância não afetarão a outra.

#### Shallow Copy (Cópia Superficial):

A cópia superficial envolve a criação de um novo objeto e a simples cópia dos valores dos membros de dados do objeto original para o novo objeto. Em vez de copiar os dados de forma independente, os ponteiros para recursos são apenas copiados, resultando em dois objetos que compartilham os mesmos recursos.

A cópia superficial é realizada automaticamente pelo compilador por meio do construtor de cópia padrão ou do operador de atribuição (=). Isso pode ser problemático quando os objetos compartilham recursos dinamicamente alocados, pois as alterações em um objeto afetarão o outro.

Normalmente, é necessário ter cuidado com a cópia superficial para garantir que a liberação de recursos seja feita corretamente para evitar vazamentos de memória ou uso após liberação (use-after-free) de recursos.

Em resumo, a cópia profunda cria uma cópia independente do objeto original, enquanto a cópia superficial cria um novo objeto que compartilha recursos com o objeto original. A escolha entre os dois métodos depende do contexto e das necessidades específicas do programa.

***

### Interfaces

Em C++, não há uma construção específica chamada "interface" como em algumas outras linguagens de programação, como Java. No entanto, é possível criar uma interface em C++ usando classes abstratas, que são classes com pelo menos um método virtual puro.

Uma interface define um conjunto de métodos que uma classe deve implementar. Esses métodos são declarados como virtuais puros na classe abstrata, indicando que eles devem ser implementados pelas classes derivadas. Dessa forma, as classes derivadas devem fornecer uma implementação para todos os métodos virtuais puros da classe abstrata.

Aqui está um exemplo de como criar uma interface em C++ usando classes abstratas:

```cpp
class Interface {
public:
    virtual void metodo1() = 0; // Método virtual puro
    virtual void metodo2() = 0; // Método virtual puro
};

class ClasseConcreta : public Interface {
public:
    void metodo1() override {
        // Implementação do método 1
    }

    void metodo2() override {
        // Implementação do método 2
    }
};

int main() {
    Interface* objeto = new ClasseConcreta();

    objeto->metodo1(); // Chama o método implementado na classe concreta
    objeto->metodo2(); // Chama o método implementado na classe concreta

    delete objeto;

    return 0;
}
```

Nesse exemplo, a classe `Interface` é uma classe abstrata que serve como uma interface. Ela define dois métodos virtuais puros, `metodo1()` e `metodo2()`, que as classes derivadas devem implementar. A classe `ClasseConcreta` herda da classe `Interface` e fornece uma implementação para esses dois métodos.

Ao criar um objeto, usamos um ponteiro para a classe `Interface` e atribuímos a ele um objeto da classe `ClasseConcreta`. Isso permite que chamemos os métodos da interface através desse ponteiro, que serão resolvidos em tempo de execução para os métodos implementados na classe `ClasseConcreta`.

Embora C++ não possua uma construção dedicada para interfaces, é possível criar uma abstração semelhante usando classes abstratas e métodos virtuais puros. Isso permite definir contratos que as classes derivadas devem seguir, fornecendo uma estrutura para implementar a ideia de interfaces em C++.