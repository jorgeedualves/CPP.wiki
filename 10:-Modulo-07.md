## Projeto: [Modulo 07](https://github.com/jorgeedualves/CPP/tree/main/Modulo_07)

***
### Templates:

Em C++, os templates são uma poderosa característica da linguagem que permitem a criação de código genérico, capaz de lidar com diferentes tipos de dados sem precisar ser reescrito para cada tipo específico.

Os templates permitem que você defina funções, classes e até mesmo variáveis com tipos genéricos, conhecidos como parâmetros de template. Esses parâmetros de template são substituídos por tipos específicos quando o código é compilado, gerando versões especializadas do código para cada tipo utilizado.

A principal vantagem dos templates é a reutilização de código. Com um único template, você pode escrever um algoritmo genérico que pode ser usado com qualquer tipo de dado compatível. Isso evita a necessidade de escrever várias versões do mesmo código para cada tipo de dado diferente.

A sintaxe básica de um template em C++ é a seguinte:

```cpp
template <typename T>
void nomeDaFuncao(T parametro)
{
    // código da função
}
```
Nesse exemplo, **T** é o parâmetro de template, que pode ser substituído por qualquer tipo válido em tempo de compilação. A função **nomeDaFuncao** pode ser chamada com qualquer tipo de argumento, e o compilador irá gerar uma versão especializada da função para cada tipo utilizado.

Além de funções, você também pode usar templates para criar classes genéricas. Por exemplo:

```cpp
template <typename T>
class NomeDaClasse
{
    // membros e métodos da classe
};
```

Com isso, você pode criar instâncias da classe **NomeDaClasse** para diferentes tipos de dados.

Ao usar templates, é comum que você precise especificar explicitamente alguns comportamentos para tipos específicos. Isso pode ser feito por meio de especialização de templates, onde você fornece uma implementação específica para um tipo de dado ou um conjunto de tipos.

Os templates em C++ oferecem uma flexibilidade significativa e são amplamente utilizados em bibliotecas e frameworks para criar código genérico e reutilizável. No entanto, eles também podem levar a uma maior complexidade de código e tempos de compilação mais longos, especialmente quando são usados em casos complexos. É importante equilibrar a necessidade de reutilização de código com a clareza e a eficiência do código resultante.

