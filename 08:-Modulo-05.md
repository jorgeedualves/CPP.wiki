## Projeto: [Modulo 05](https://github.com/jorgeedualves/CPP/tree/main/Modulo_05)

***
### Try-Catch: 

É uma construção em C++ que permite capturar e tratar exceções lançadas durante a execução de um bloco de código. O objetivo do Try-Catch é lidar com situações excepcionais de forma controlada, evitando que o programa encerre abruptamente.

A estrutura básica do Try-Catch consiste em:

```cpp
try {
    // Bloco de código onde podem ocorrer exceções
} catch (TipoExcecao const& exception) {
    // Bloco de código para tratar a exceção
}
```
Aqui está uma descrição de cada parte:

    try: É o bloco de código onde podem ocorrer exceções. É aqui que você coloca o código que pode gerar uma exceção. Se uma exceção for lançada dentro desse bloco, o programa irá procurar um bloco catch correspondente para tratar a exceção.

    catch: É o bloco de código onde a exceção é tratada. Ele é precedido pela palavra-chave catch seguida do tipo de exceção que está sendo capturada. O tipo de exceção especificado deve ser compatível com o tipo de exceção lançada dentro do bloco try. O bloco catch será executado apenas se uma exceção do tipo correspondente for lançada.

    TipoExcecao: É o tipo de exceção que está sendo capturada. Pode ser qualquer tipo de exceção, como uma classe derivada de std::exception ou um tipo definido pelo usuário. Ao capturar exceções, é comum usar referências constantes (const&) para evitar a cópia desnecessária de objetos de exceção.

    exception: É o nome da variável que representa a exceção capturada. Dentro do bloco catch, você pode acessar informações sobre a exceção através dessa variável, como mensagens de erro ou dados relevantes.

Se uma exceção é lançada dentro do bloco try e há um bloco catch correspondente com um tipo de exceção compatível, o fluxo de execução do programa será desviado para o bloco catch. O código dentro do bloco catch será executado para lidar com a exceção de acordo com a lógica definida.

É possível ter vários blocos catch consecutivos para capturar diferentes tipos de exceções ou tratar exceções de maneiras diferentes, dependendo do tipo. Além disso, também é possível usar um bloco catch sem especificar um tipo de exceção, o que irá capturar qualquer tipo de exceção lançada.

O uso de Try-Catch é fundamental para tratar exceções e fornecer uma lógica de recuperação adequada em casos de erros ou situações excepcionais. Ele ajuda a evitar falhas catastróficas do programa e fornece um mecanismo para lidar com condições inesperadas de forma controlada.


***

### What():

A função **what()** é um método definido na classe base std::exception em C++. Essa função é usada para obter uma descrição da exceção em forma de uma sequência de caracteres (const char*).

A assinatura do método **what()** é a seguinte:

```cpp
virtual const char* what() const throw();
```

Aqui está uma descrição de cada parte:

* **virtual:** A palavra-chave virtual indica que o método **what()** pode ser sobrescrito por classes derivadas. Isso permite que as classes derivadas forneçam suas próprias implementações do método **what()** para retornar mensagens de erro específicas.

* **const char*:** O tipo de retorno do método what() é const char*, que é um ponteiro para uma sequência de caracteres que representa a descrição da exceção.

* what(): É o nome do método.

* **const:** A palavra-chave const após a assinatura do método indica que o método não modifica o estado do objeto em que é chamado. Ou seja, o método what() não deve modificar o estado interno da exceção.

* **throw():** A cláusula **throw()** especifica que o método **what()** não lançará exceções. Isso é conhecido como especificação de exceção vazia, indicando que o método não lançará nenhuma exceção. É importante respeitar essa especificação, pois muitos tratamentos de exceção exigem que a função **what()** não lance exceções.

Dentro da implementação de uma classe de exceção, você pode substituir o método what() para retornar uma mensagem descritiva específica da exceção. Por exemplo, se você tiver uma classe **MyException** derivada de std::exception, poderia implementar o método **what()** para retornar uma mensagem personalizada descrevendo a exceção específica.

O método **what()** é amplamente utilizado ao capturar e tratar exceções em um bloco catch. Ele fornece informações sobre a exceção ocorrida, permitindo que você registre, exiba ou manipule essas informações de acordo com a lógica do seu programa.


***
### throw():

A palavra-chave **throw()** em C++ é usada para especificar a lista de exceções que uma função ou método não lançará. Essa especificação é conhecida como especificação de exceção vazia.

Quando uma função ou método é declarado com a especificação **throw()**, significa que ele não lançará exceções. Isso indica aos chamadores da função que não há necessidade de capturar ou lidar com exceções que podem ser lançadas por essa função. A especificação **throw()** pode ser usada tanto em declarações de função quanto em declarações de método de classes.

A utilização da especificação **throw()** é uma forma de documentar e comunicar claramente a ausência de lançamento de exceções por parte de uma função. Isso pode ser útil em situações em que se deseja garantir que uma função não perturbe a integridade ou o estado do programa com exceções não tratadas.

Por exemplo, considere a seguinte declaração de função:

```cpp
void myFunction() throw();
```

Essa declaração indica que a função myFunction() não lançará nenhuma exceção. Qualquer tentativa de lançar uma exceção dentro dessa função resultará em um comportamento indefinido.

No entanto, é importante notar que a especificação **throw()** está obsoleta a partir do C++11. A partir dessa versão, é preferível utilizar a especificação **noexcept** para indicar a ausência de lançamento de exceções. A especificação **noexcept** oferece maior flexibilidade e funcionalidades adicionais em relação à especificação **throw()**.