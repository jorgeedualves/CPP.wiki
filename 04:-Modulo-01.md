## **Projeto: [Modulo 01](https://github.com/jorgeedualves/CPP/tree/main/Modulo_01)**

### Alocação de memória

A alocação de memória em C++ envolve a reserva de espaço na memória para armazenar dados durante a execução de um programa. Existem duas formas principais de alocação de memória em C++: a alocação estática e a alocação dinâmica.

1. Alocação Estática:
A alocação estática ocorre quando você declara variáveis dentro de escopos, como funções ou blocos, e essas variáveis são alocadas automaticamente na memória quando o escopo é ativado. Isso inclui variáveis locais, bem como variáveis estáticas (ou seja, variáveis que mantêm seu valor entre chamadas de função). A alocação estática é gerenciada pelo próprio compilador.
    
    ```cpp
    void exemplo() {
        int numero = 10;  // Alocação estática da variável 'numero'
        // ...
    }
    ```
    
2. Alocação Dinâmica:
A alocação dinâmica ocorre quando você precisa alocar memória explicitamente durante a execução do programa, geralmente quando você não sabe o tamanho necessário antecipadamente ou quando deseja controlar manualmente a vida útil dos objetos na memória. Em C++, a alocação dinâmica é feita usando os operadores `new` e `delete`.
    
    ```cpp
    void exemplo() {
        int* numero = new int;  // Alocação dinâmica de um inteiro
        *numero = 10;
        // ...
        delete numero;  // Libera a memória alocada
    }
    ```
    

Além da alocação simples de um único objeto, é possível alocar arrays dinâmicos e objetos complexos usando a alocação dinâmica. Para arrays, utiliza-se o operador `new[]` para alocar e `delete[]` para liberar a memória.

```cpp
void exemplo() {
    int tamanho = 5;
    int* numeros = new int[tamanho];  // Alocação dinâmica de um array de inteiros
    // ...
    delete[] numeros;  // Libera a memória alocada
}
```

É importante lembrar que, ao usar a alocação dinâmica, você é responsável por liberar a memória alocada usando o operador `delete` (ou `delete[]` para arrays) quando não precisar mais dela. Caso contrário, ocorrerá um vazamento de memória, o que pode levar a problemas de desempenho e estabilidade do programa.

No entanto, o C++ moderno incentiva o uso de recursos de gerenciamento automático de memória, como smart pointers (`std::shared_ptr`, `std::unique_ptr`), contêineres da biblioteca padrão (`std::vector`, `std::array`) e outros recursos para evitar problemas comuns relacionados à alocação e liberação manual de memória.

***
### Ponteiros para Membros

Ponteiros para membros em C++ são uma funcionalidade poderosa que permite manipular membros de classes e estruturas usando ponteiros. Um ponteiro para membro é um tipo especial de ponteiro que aponta para um membro específico de uma classe ou estrutura, em vez de apontar para um objeto completo.

Para declarar um ponteiro para membro, você precisa especificar o tipo de classe/estrutura a que pertence o membro e o tipo de membro que está sendo apontado. A sintaxe básica é a seguinte:

```cpp
tipo_de_membro Classe::*nome_do_ponteiro_para_membro;
```

Aqui estão alguns exemplos para ilustrar o conceito:

```cpp
class MinhaClasse {
public:
    int meuInteiro;
    void minhaFuncao() {
        cout << "Hello, World!" << endl;
    }
};

int main() {
    int MinhaClasse::*ponteiroInteiro;  // Ponteiro para membro inteiro da classe MinhaClasse
    void (MinhaClasse::*ponteiroFuncao)();  // Ponteiro para membro função sem retorno e sem argumentos da classe MinhaClasse

    ponteiroInteiro = &MinhaClasse::meuInteiro;  // Inicializando o ponteiro para o membro meuInteiro
    ponteiroFuncao = &MinhaClasse::minhaFuncao;  // Inicializando o ponteiro para o membro minhaFuncao

    MinhaClasse objeto;
    objeto.*ponteiroInteiro = 42;  // Acessando o membro meuInteiro do objeto usando o ponteiro
    (objeto.*ponteiroFuncao)();  // Chamando a função minhaFuncao do objeto usando o ponteiro

    return 0;
}
```

No exemplo acima, declaramos um ponteiro para o membro `meuInteiro` da classe `MinhaClasse` e um ponteiro para o membro função `minhaFuncao` da mesma classe. Em seguida, inicializamos esses ponteiros atribuindo os endereços dos membros correspondentes.

Posteriormente, criamos um objeto `objeto` da classe `MinhaClasse` e usamos o operador de ponteiro para membro `.*` para acessar e modificar o valor do membro `meuInteiro` do objeto usando o ponteiro `ponteiroInteiro`. Também chamamos a função `minhaFuncao` do objeto usando o ponteiro `ponteiroFuncao`.

Os ponteiros para membros são frequentemente usados em conjunto com algoritmos genéricos e programação orientada a objetos para fornecer flexibilidade e reutilização de código. Eles permitem que você acesse e manipule membros de objetos de maneira dinâmica, sem ter que conhecer antecipadamente o objeto ou o membro específico.

É importante observar que os ponteiros para membros só podem ser usados com objetos de uma classe específica (ou uma hierarquia de classes relacionadas). Eles são dependentes do tipo da classe e não podem ser usados para acessar membros de forma genérica em objetos de classes diferentes.


***
### Referências

Em C++, uma referência é uma alternativa para manipular objetos por meio de um "apelido" ou "sinônimo" para uma variável existente. Uma referência permite que você se refira a um objeto existente usando outro nome, sem criar uma cópia do objeto. Isso significa que uma referência se comporta como um "alias" para o objeto original.

A declaração de uma referência é semelhante à declaração de uma variável, mas com o uso do operador `&` após o tipo de dado para indicar que se trata de uma referência. A sintaxe básica é a seguinte:

```cpp
tipo& nome_referencia = objeto;
```

Aqui estão alguns exemplos para ilustrar o conceito:

```cpp
int main() {
    int numero = 42;
    int& refNumero = numero;  // Declaração de uma referência para a variável 'numero'

    cout << numero << endl;  // Saída: 42
    cout << refNumero << endl;  // Saída: 42

    refNumero = 100;  // Modificando o valor através da referência

    cout << numero << endl;  // Saída: 100
    cout << refNumero << endl;  // Saída: 100

    return 0;
}
```

No exemplo acima, declaramos a variável `numero` e, em seguida, declaramos uma referência `refNumero` para essa variável. A referência `refNumero` é um "alias" para `numero`, o que significa que qualquer alteração feita em `refNumero` também será refletida em `numero` e vice-versa.

Podemos acessar e modificar o valor da variável original tanto usando a variável diretamente quanto usando a referência. Ambas as formas têm o mesmo efeito.

As referências em C++ são frequentemente usadas como parâmetros de função para permitir que a função modifique o valor de uma variável fora do escopo da função, evitando a necessidade de retornar um valor ou usar ponteiros.

É importante observar que uma referência deve ser inicializada ao ser declarada, e uma vez que seja inicializada, não pode ser alterada para se referir a outro objeto. Além disso, uma referência não pode ser uma referência nula, ou seja, deve sempre referir-se a um objeto válido.

As referências em C++ oferecem uma maneira conveniente e segura de trabalhar com objetos existentes, evitando cópias desnecessárias e fornecendo uma sintaxe mais intuitiva e legível para manipular objetos.

***
### Referência a um objeto como parâmetro

Em C++, um construtor que tenha uma referência a um objeto como parâmetro permite que você inicialize o novo objeto com um objeto existente passado por referência. Isso permite que o construtor tenha acesso direto ao objeto referenciado e possa usá-lo para inicializar os membros do novo objeto de maneira adequada.

Quando um construtor recebe uma referência como parâmetro, a sintaxe para a declaração desse parâmetro é a seguinte:

```cpp
class MyClass {
public:
    MyClass(OutraClasse& objetoRef) {
        // Inicialização dos membros usando o objeto referenciado
    }
};
```
Aqui estão alguns pontos importantes sobre a passagem de uma referência como parâmetro para um construtor:

A referência deve ser declarada como uma referência não constante (&) para permitir que o construtor modifique o objeto referenciado, se necessário. No entanto, se você não deseja que o construtor modifique o objeto referenciado, pode usar uma referência constante (const &).

A referência permite que o construtor tenha acesso direto ao objeto referenciado, permitindo que você inicialize os membros do novo objeto com base nos valores do objeto referenciado.

Quando você cria um novo objeto usando esse construtor e passa um objeto existente por referência, o construtor é responsável por definir os valores iniciais dos membros do novo objeto.

Aqui está um exemplo básico para ilustrar o uso de um construtor que recebe uma referência como parâmetro:

```cpp
#include <iostream>

class Point {
private:
    int x;
    int y;

public:
    Point(int xPos, int yPos) : x(xPos), y(yPos) {}

    void print() const {
        std::cout << "x: " << x << ", y: " << y << std::endl;
    }
};

class Rectangle {
private:
    Point& topLeft;
    int width;
    int height;

public:
    Rectangle(Point& tl, int w, int h) : topLeft(tl), width(w), height(h) {}

    void print() const {
        std::cout << "Top left corner: ";
        topLeft.print();
        std::cout << "Width: " << width << ", Height: " << height << std::endl;
    }
};

int main() {
    Point topLeft(2, 4);
    Rectangle rect(topLeft, 10, 5);

    rect.print();

    return 0;
}
```
Neste exemplo, temos as classes Point e Rectangle. A classe Point representa um ponto no plano com coordenadas x e y. A classe Rectangle representa um retângulo com um canto superior esquerdo (representado por um objeto Point), largura e altura.

No construtor da classe Rectangle, recebemos uma referência para um objeto Point (Point& tl) que será usado como o canto superior esquerdo do retângulo. Usamos essa referência para inicializar o membro topLeft do objeto Rectangle. Os valores da largura e altura são passados como parâmetros regulares.

Ao criar um objeto Rectangle no main(), passamos o objeto topLeft existente por referência para o construtor. Isso nos permite inicializar corretamente o membro topLeft do retângulo com as coordenadas do objeto topLeft original.

Dessa forma, ao chamar o método print() do objeto Rectangle, podemos ver que os valores do ponto superior esquerdo estão corretamente definidos e correspondem ao objeto Point original passado como referência.

Portanto, ao usar um parâmetro de referência em um construtor, você pode fornecer um objeto existente para inicializar corretamente os membros do novo objeto criado. Isso permite uma inicialização precisa e flexível dos membros, com acesso direto ao objeto referenciado dentro do construtor.

***
### Atribuir Valores Iniciais aos Membros de uma classe:

A inicialização para atribuir valores iniciais aos membros da classe em C++ é uma etapa importante no processo de criação de objetos. Permite definir valores iniciais para os membros da classe durante a criação do objeto, garantindo que estejam prontos para uso imediatamente.

Existem duas formas comuns de inicializar os membros da classe em C++: a lista de inicialização e a atribuição no corpo do construtor.

Lista de inicialização:

A lista de inicialização é usada para definir os valores iniciais dos membros da classe antes que o corpo do construtor seja executado. Ela segue a sintaxe : nomeMembro(valorInicial), ... e é colocada após a declaração do construtor. Cada membro da classe é inicializado separadamente, e os membros são separados por vírgulas.

Exemplo:
```cpp
class MyClass {
private:
    int _valor1;
    double _valor2;
    std::string _valor3;

public:
    MyClass() : _valor1(10), _valor2(3.14), _valor3("Hello") {
        // Corpo do construtor
    }
};
```

Nesse exemplo, os membros _valor1 são inicializados com o valor 10, _valor2 com 3.14 e _valor3 com "Hello".

Atribuição no corpo do construtor:

A outra forma de inicializar os membros da classe é atribuir valores a eles no corpo do construtor usando o operador de atribuição (=). Isso é feito dentro do corpo do construtor, depois da lista de inicialização. A atribuição ocorre individualmente para cada membro.

Exemplo:

```cpp
class MyClass {
private:
    int _valor1;
    double _valor2;
    std::string _valor3;

public:
    MyClass() {
        _valor1 = 10;
        _valor2 = 3.14;
        _valor3 = "Hello";
        // Corpo do construtor
    }
};
```
Nesse exemplo, os membros _valor1, _valor2 e _valor3 são atribuídos com os valores 10, 3.14 e "Hello", respectivamente.

Ambas as formas são válidas para inicializar os membros da classe. No entanto, a lista de inicialização é geralmente preferida por ser mais eficiente e permitir inicializações diretas dos membros, evitando a atribuição desnecessária de valores padrão. Além disso, alguns membros da classe podem exigir inicialização direta usando a lista de inicialização, como membros constantes ou referências.

***

### Instrução switch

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


***
### __attribute__((fallthrough))

O **__attribute__** é uma extensão específica de alguns compiladores C++ (como GCC e Clang) que permite adicionar atributos especiais a funções, variáveis, tipos e outras construções da linguagem. Esses atributos fornecem informações adicionais ou instruções específicas ao compilador sobre como tratar ou otimizar determinadas partes do código.

Os atributos podem ser usados para controlar várias características do compilador, como otimizações, alinhamento de memória, tratamento de erros, visibilidade de símbolos, entre outros. Os atributos são especificados usando a sintaxe **__attribute__((atributo))**, onde "atributo" é o nome do atributo desejado.

A lista de atributos disponíveis pode variar de acordo com o compilador e a versão do C++. Alguns atributos comuns incluem:

    * **noreturn:** Indica que uma função não retorna ao ponto de chamada. Isso pode ajudar o compilador a realizar otimizações e emitir avisos apropriados.
    * **const:** Indica que uma função não possui efeitos colaterais e não modifica o estado do objeto. Isso permite que o compilador realize otimizações adicionais.
    * **packed:** Especifica que uma estrutura deve ser compactada, removendo qualquer preenchimento de bytes entre membros.
    * **aligned:** Especifica o alinhamento de memória de uma variável ou estrutura.
    * **deprecated:** Marca uma função ou variável como obsoleta e sinaliza que seu uso deve ser evitado.
    *  **unused:** Suprime os avisos do compilador quando uma variável ou função não é usada.
    *  **fallthrough:** Indica uma queda intencional através de casos em um bloco switch, como discutido anteriormente.

É importante observar que o __attribute__ é uma extensão específica do compilador e pode não ser compatível em todas as plataformas ou com todos os compiladores C++. 

O objetivo do atributo **fallthrough** é indicar ao compilador que a queda intencional através de um caso em um bloco switch é intencional e não um erro ou um esquecimento. Isso ocorre porque, por padrão, o compilador C++ emite um aviso quando detecta uma queda não intencional através de um caso em um bloco switch, pois geralmente é um erro de lógica.

Ao usar o atributo fallthrough, você está explicitamente informando ao compilador que a queda intencional através de um caso é desejada e faz parte da lógica do programa. Essa construção é útil em situações específicas em que você deseja que o código continue executando nos casos subsequentes de um bloco switch, mesmo que não haja uma cláusula break entre eles.

Um exemplo de uso do atributo fallthrough seria o seguinte:

```cpp
switch (valor) {
    case 1:
        doSomething();
        __attribute__((fallthrough));
    case 2:
        doAnotherThing();
        break;
    default:
        handleDefault();
        break;
}
```

Nesse exemplo, o atributo fallthrough é usado para indicar ao compilador que, após a execução do caso 1, o código deve continuar executando o caso 2 sem interrupção. Isso permite um fluxo de controle não interrompido e é uma maneira de expressar intencionalmente uma queda através de casos em um bloco switch sem que o compilador emita um aviso.