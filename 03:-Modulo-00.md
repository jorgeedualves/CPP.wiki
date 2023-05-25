## Modulo 00

**Projeto: [Modulo 00](https://github.com/jorgeedualves/CPP/tree/main/Modulo_00)**


***
### Guardas de Inclusão: 
Em C++, quando um arquivo de cabeçalho é incluído em vários arquivos de origem, pode ocorrer o problema da inclusão dupla, onde o mesmo arquivo de cabeçalho é incluído mais de uma vez em um mesmo arquivo de origem. Isso pode levar a erros de compilação devido à redefinição de definições, múltiplas definições de tipos e outras questões.

Para evitar esse problema, são usados guardas de inclusão, que são diretivas de pré-processador (#ifndef, #define e #endif) que garantem que um arquivo de cabeçalho só seja incluído uma vez em um arquivo de origem. O uso dos guardas de inclusão garante que as definições de um arquivo de cabeçalho sejam processadas apenas uma vez, evitando problemas de duplicação.

A recomendação dada no texto é que se evite o problema de inclusão dupla adicionando esses guardas de inclusão nos arquivos de cabeçalho.
```c++
#ifndef NOME_DO_ARQUIVO_H
#define NOME_DO_ARQUIVO_H

// Conteúdo do arquivo de cabeçalho

#endif
```

***
### Arquivo de Cabeçalho
um arquivo que contém declarações de classes, funções, variáveis, constantes e outros elementos que serão utilizados em outros arquivos do programa. O arquivo de cabeçalho normalmente tem a extensão ".h" ou ".hpp" (mais comumente usado atualmente).

Aqui está um exemplo simples de como um arquivo de cabeçalho em C++ pode ser estruturado:
```c++
#ifndef NOME_DO_ARQUIVO_H
#define NOME_DO_ARQUIVO_H

// Declaração de constantes
const int TAMANHO_MAXIMO = 100;

// Declaração de classes
class MinhaClasse {
public:
    void Metodo1();
    void Metodo2(int parametro);
};

// Declaração de funções
void Funcao1();
int Funcao2(double valor);

#endif
```

***

### Classe:
  Classes são a criação de tipo personalizados de dados, ou seja, são tipo de dados criados pelo o programador que terá a representação concreta de um conceito. Assim como os tipo primitivo float que representam números reais, int representam números inteiros, o tipo de dados criado a partir de classes representarão objetos da vida real.
Aqui está um exemplo de classe em C++:

```c++
class Pessoa {
private:
    string nome;
    int idade;
public:
    Pessoa(string n, int i) {
        nome = n;
        idade = i;
    }
    void setNome(string n) {
        nome = n;
    }
    string getNome() {
        return nome;
    }
    void setIdade(int i) {
        idade = i;
    }
    int getIdade() {
        return idade;
    }
};
```

Neste exemplo, a classe `Pessoa` tem dois membros privados, `nome` e `idade`, que armazenam informações sobre uma pessoa. A classe tem um construtor que inicializa os membros `nome` e `idade` com os valores passados como argumentos. A classe também tem quatro métodos públicos: `setNome` e `getNome` para manipular o nome da pessoa, e `setIdade` e `getIdade` para manipular a idade da pessoa. Esses métodos permitem que o programador acesse e manipule os membros privados da classe de forma controlada.

Para criar um objeto da classe `Pessoa`, o programador pode usar o seguinte código:
```c++
Pessoa p("João", 25);
```
Isso cria um objeto `p` do tipo `Pessoa` com o nome "João" e idade 25.


***

### Atributos e Métodos:
 Uma classe pode ter **atributos** (também chamados de membros de dados) e **métodos** (também chamados de membros de função).
 
Os atributos são variáveis que pertencem a um objeto específico criado a partir da classe. Eles podem ser acessados usando o operador de ponto (.) ou o operador de seta (->). Por exemplo, se tivermos uma classe Pessoa com um atributo nome, podemos criar um objeto pessoa e definir o valor do atributo nome usando o seguinte código:
```c++
class Pessoa {
public:
    string nome;
};

int main() {
    Pessoa pessoa;
    pessoa.nome = "João";
    return 0;
}
```
Nesse exemplo, criamos um objeto `pessoa` da classe `Pessoa` e definimos o valor do atributo `nome` como "João" usando o operador de ponto (.) para acessá-lo.

Os métodos são funções que pertencem a um objeto específico criado a partir da classe. Eles podem ser acessados usando o operador de ponto (.) ou o operador de seta (->). Os métodos geralmente são usados para executar ações em um objeto ou retornar um valor com base nos atributos do objeto. Por exemplo, se tivermos a mesma classe `Pessoa` com um método `dizerOla()`, podemos chamar esse método para o objeto `pessoa` que criamos anteriormente usando o seguinte código:

```c++
class Pessoa {
public:
    string nome;

    void dizerOla() {
        cout << "Olá, meu nome é " << nome << endl;
    }
};

int main() {
    Pessoa pessoa;
    pessoa.nome = "João";
    pessoa.dizerOla();
    return 0;
}
```
Nesse exemplo, definimos um método dizerOla() que imprime uma mensagem de saudação com o nome da pessoa. Em seguida, criamos um objeto pessoa da classe Pessoa, definimos o valor do atributo nome como "João" e chamamos o método dizerOla() para imprimir a mensagem de saudação.

***

### Construtores e Destrutores:
Os construtores e destrutores são funções especiais em C++ que são usadas para inicializar e destruir objetos de uma classe. O construtor é chamado quando um objeto é criado, enquanto o destrutor é chamado quando um objeto é destruído.

Os construtores têm o mesmo nome da classe e não possuem tipo de retorno. Eles podem ser sobrecarregados para permitir diferentes formas de inicialização do objeto. Por exemplo, um construtor pode receber parâmetros que inicializam os membros de dados da classe. Se um construtor não for definido explicitamente, o compilador criará um construtor padrão sem argumentos.

O destrutor também tem o mesmo nome da classe, mas é precedido por um til (~). O destrutor não recebe argumentos e é usado para liberar recursos alocados pelo objeto durante sua vida útil. Por exemplo, o destrutor pode desalocar a memória alocada dinamicamente ou fechar arquivos abertos pelo objeto.
```c++
class Carro {
  private:
    string marca;
    string modelo;
    int ano;

  public:
    Carro() { // construtor padrão
      marca = "";
      modelo = "";
      ano = 0;
    }

    ~Carro() { // destrutor
      // código para liberar recursos alocados pelo objeto
      return;
    }
};
```

***

### Operador de Escopo:
Em C++, o operador de escopo `::` é usado para acessar elementos dentro de um escopo específico, como classes, namespaces e membros estáticos. Normalmente, o operador de escopo é usado em conjunto com o conceito de namespaces para evitar conflitos de nome e fornecer uma organização hierárquica para as entidades do programa.

No entanto, se você desejar usar o operador de escopo `::` no lugar de um namespace, pode fazer isso definindo as entidades diretamente no escopo global. Aqui está um exemplo para ilustrar isso:

Exemplo com classes:
```c++
#include <iostream>

class MinhaClasse {
public:
    static void FuncaoEstatica() {
        std::cout << "Função estática da classe MinhaClasse" << std::endl;
    }
};

int main() {
    MinhaClasse::FuncaoEstatica();  // Acesso à função estática usando o operador de escopo ::
    return 0;
}
```
Nesse exemplo, temos a classe `MinhaClasse`, que possui uma função estática chamada `FuncaoEstatica()`. Podemos acessar essa função estática diretamente usando o operador de escopo `::` com o nome da classe.

**Exemplo com biblioteca padrão:**
```c++
#include <iostream>

int main() {
    int numero = std::abs(-5);  // Uso da função abs() da biblioteca padrão usando o operador de escopo ::
    std::cout << "Valor absoluto de -5: " << numero << std::endl;
    return 0;
}
```

***

### Get e Set:
Em C++, é comum usar métodos get e set em classes para acessar e modificar atributos privados. Esses métodos são geralmente definidos como funções públicas dentro da classe, e permitem que o programador acesse e manipule os atributos da classe de forma controlada.

Um exemplo de classe com métodos get e set em C++ seria:
```c++
#include <iostream>
#include <string>

class Pessoa {
private:
    std::string nome;
    int idade;
public:
    Pessoa(std::string n, int i) {
        nome = n;
        idade = i;
    }
    std::string getNome() {
        return nome;
    }
    void setNome(std::string n) {
        nome = n;
    }
    int getIdade() {
        return idade;
    }
    void setIdade(int i) {
        idade = i;
    }
};

int main() {
    Pessoa p("João", 25);
    std::cout << "Nome: " << p.getNome() << std::endl;
    std::cout << "Idade: " << p.getIdade() << std::endl;
    p.setNome("José");
    p.setIdade(30);
    std::cout << "Novo nome: " << p.getNome() << std::endl;
    std::cout << "Nova idade: " << p.getIdade() << std::endl;
    return 0;
}
```
Nesse exemplo, temos a classe `Pessoa`, que tem dois atributos privados, `nome` e `idade`. A classe tem um construtor que inicializa os atributos com os valores passados como argumentos.

A classe também tem quatro métodos públicos: `getNome` e `getIdade` para acessar os atributos `nome` e `idade`, e `setNome` e `setIdade` para modificar os atributos. Esses métodos permitem que o programador acesse e manipule os atributos privados da classe de forma controlada.

No `main`, criamos um objeto `p` do tipo `Pessoa`, com o nome "João" e idade 25. Em seguida, usamos os métodos `getNome` e `getIdade` para acessar os valores dos atributos, e os métodos `setNome` e `setIdade` para modificar os valores dos atributos.

Ao executar o programa, a saída será:
```c++
Nome: João
Idade: 25
Novo nome: José
Nova idade: 30
```
Isso mostra que os métodos get e set funcionaram corretamente, permitindo que o programador acesse e modifique os atributos privados da classe de forma controlada.

***

### Operador this:
O operador `this` em C++ é uma referência ao objeto atual. Ele pode ser usado dentro de uma classe para se referir aos seus próprios membros de dados e métodos. O `this` é um ponteiro implícito que aponta para o objeto atual.

Por exemplo, considere a seguinte classe `Pessoa`:
```c++
class Pessoa {
private:
    std::string nome;
    int idade;
public:
    Pessoa(std::string n, int i) {
        this->nome = n;
        this->idade = i;
    }
    std::string getNome() {
        return this->nome;
    }
    void setNome(std::string n) {
        this->nome = n;
    }
    int getIdade() {
        return this->idade;
    }
    void setIdade(int i) {
        this->idade = i;
    }
};
```
Neste exemplo, o operador `this` é usado para se referir aos membros de dados `nome` e `idade`. O construtor da classe `Pessoa` usa o `this` para inicializar os membros de dados com os valores passados como argumentos. Os métodos `getNome`, `setNome`, `getIdade` e `setIdade` usam o `this` para acessar e modificar os membros de dados.

O uso do operador `this` é opcional em muitos casos, mas pode ser útil para evitar ambiguidades e tornar o código mais legível. Em geral, o `this` é usado para distinguir entre variáveis locais e membros de dados com o mesmo nome, ou para passar o objeto atual como um argumento para outro método.

Por exemplo, o método `imprimir` da classe `Pessoa` pode ser definido como:
```c++
void imprimir() {
    std::cout << "Nome: " << this->nome << ", Idade: " << this->idade << std::endl;
}
```
Neste exemplo, o this é usado para passar o objeto atual como um argumento para o std::cout, permitindo que o método imprimir acesse os membros de dados nome e idade do objeto atual.
