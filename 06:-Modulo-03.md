## Projeto: [Modulo 3](https://github.com/jorgeedualves/CPP/tree/main/Modulo_03)

### Herança:

herança em C++98 é um recurso fundamental que permite criar uma relação hierárquica entre classes, onde uma classe derivada herda os membros e características de uma classe base. A herança é usada para estabelecer relações do tipo "é um" entre classes, permitindo reutilização de código e organização hierárquica de funcionalidades.

Em C++98, a herança é implementada usando classes base e classes derivadas, e as relações de herança podem ser de três tipos: pública, protegida e privada.

A herança pública (`public inheritance`) é o tipo mais comum, onde todos os membros públicos da classe base se tornam membros públicos da classe derivada. Os membros protegidos da classe base se tornam membros protegidos da classe derivada, mas não são acessíveis diretamente fora da hierarquia de classes. Os membros privados da classe base não são herdados.

A herança protegida (`protected inheritance`) é similar à herança pública, mas os membros públicos da classe base se tornam membros protegidos da classe derivada. Isso significa que eles só podem ser acessados pela classe derivada e por suas subclasses.


***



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


***
### Atributos Private e Protected:

Em C++, os atributos de classe podem ser declarados como private, protected ou public, o que determina seu nível de acesso e visibilidade dentro da hierarquia de classes. Aqui está a diferença entre os atributos private e protected:

**Atributos private:**

Os atributos declarados como private são acessíveis somente dentro da própria classe. Isso significa que eles não podem ser acessados diretamente por objetos da classe ou por classes derivadas. Esses atributos são usados para encapsular dados e fornecer controle estrito sobre o acesso a eles. Somente os métodos membros da classe têm acesso direto aos atributos private. Essa é a forma mais restritiva de acesso.

Exemplo:

```CPP
class MinhaClasse {
private:
    int atributoPrivate;

public:
    void meuMetodo() {
        atributoPrivate = 10; // Acesso direto ao atributo private dentro da própria classe
    }
};
```
**Atributos protected:**

Os atributos declarados como protected têm um nível de acesso mais permissivo. Eles são acessíveis dentro da própria classe, bem como por classes derivadas (subclasses). Isso significa que as classes derivadas têm acesso direto aos atributos protected da classe base. No entanto, objetos da classe não derivada não podem acessar diretamente esses atributos. Os atributos protected são úteis quando você deseja permitir que as subclasses acessem e modifiquem certos dados, mas deseja evitar acesso direto por objetos da classe base.

Exemplo:

```CPP
class MinhaClasse {
protected:
    int atributoProtected;
};

class MinhaClasseDerivada : public MinhaClasse {
public:
    void meuMetodo() {
        atributoProtected = 20; // Acesso direto ao atributo protected da classe base
    }
};
```

No exemplo acima, a classe MinhaClasseDerivada herda de MinhaClasse e, portanto, tem acesso direto ao atributo atributoProtected da classe base. Isso permite que a classe derivada modifique esse atributo. Objetos da classe MinhaClasse não podem acessar diretamente o atributo protected.

Em resumo, a diferença entre private e protected está na visibilidade e no acesso aos atributos da classe. Atributos private são acessíveis apenas pela própria classe, enquanto atributos protected também são acessíveis por classes derivadas. Essa distinção é importante para garantir o encapsulamento de dados e controlar o acesso aos membros da classe.

### Construtor Parametrizado:

Em C++, um construtor parametrizado é um tipo de construtor que aceita parâmetros durante a criação de um objeto de uma classe. Ele permite que você inicialize os membros da classe com valores específicos fornecidos no momento da instanciação do objeto. Um construtor parametrizado é definido com parâmetros entre parênteses após o nome do construtor.

Aqui está um exemplo de um construtor parametrizado em C++:

```cpp
class MyClass {
private:
    int _value;
public:
    MyClass(int value) {
        _value = value;
    }
};
```

No exemplo acima, temos uma classe chamada `MyClass` com um membro inteiro `_value`. O construtor parametrizado `MyClass(int value)` recebe um parâmetro `value` do tipo `int`. Dentro do corpo do construtor, o valor passado como argumento é atribuído ao membro `_value`.

Agora, ao criar um objeto da classe `MyClass`, podemos passar um valor como argumento para o construtor parametrizado:

```cpp
MyClass obj(42);
```

Nesse caso, estamos criando um objeto `obj` da classe `MyClass` e passando o valor `42` como argumento para o construtor parametrizado. O construtor será chamado e o valor `42` será atribuído ao membro `_value` do objeto `obj`.

O uso de construtores parametrizados é útil quando você precisa inicializar objetos com valores específicos no momento da criação. Isso permite maior flexibilidade e controle sobre o estado inicial dos objetos da classe.