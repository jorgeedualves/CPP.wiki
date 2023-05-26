# Regras Gerais para entrega do Projeto:

***

## Compilação:

   ### Compile seu código com c++ e os sinalizadores(flags) **-Wall -Wextra -Werror**

  Os sinalizadores(flags) de compilação** -Wall, -Wextra** e **-Werror** são opções usadas no processo de compilação em C++ para habilitar avisos adicionais do compilador e tratar esses avisos como erros. Vamos descrever cada um deles:

  **-Wall:** Essa opção ativa um conjunto mais abrangente de avisos durante a compilação. Ela permite que o compilador emita avisos para várias situações potencialmente problemáticas no código. Isso inclui avisos para coisas como variáveis não utilizadas, conversões implícitas de tipos, atribuições que descartam valores, entre outros. O objetivo do -Wall é fornecer ao desenvolvedor uma visão mais completa e detalhada das possíveis questões de qualidade de código.

  **-Wextra:** Essa opção ativa ainda mais avisos além dos habilitados pelo -Wall. Ela inclui avisos adicionais que podem detectar problemas sutis ou não tão comuns no código. Isso pode envolver alertas sobre possíveis problemas de estilo, assinaturas de função incompatíveis, uso indevido de ponteiros, entre outros. O uso de -Wextra aprimora a capacidade do compilador de identificar potenciais erros ou más práticas de programação.

  **-Werror:** Essa opção faz com que todos os avisos emitidos pelo compilador sejam tratados como erros. Isso significa que qualquer aviso gerado durante a compilação fará com que o processo de compilação seja interrompido e retorne um código de erro. Essa abordagem é útil quando se deseja garantir que o código seja compilado sem avisos, incentivando a correção de todos os problemas identificados. Ao tratar avisos como erros, você pode impor um alto padrão de qualidade no código e evitar que problemas potenciais passem despercebidos.

   O uso dessas flags de compilação é uma prática recomendada para melhorar a qualidade e a segurança do código C++. Eles ajudam a identificar problemas comuns, prevenir erros e melhorar a legibilidade e a manutenção do código. É importante estar ciente de que os avisos gerados pelo compilador podem variar entre diferentes compiladores e versões. Portanto, é aconselhável consultar a documentação do compilador específico para obter informações detalhadas sobre os avisos emitidos por cada flag.

   ### Seu código ainda deve compilar se você adicionar o sinalizador -std=c++98

  O padrão C++98, também conhecido como C++98 ISO, é a primeira padronização oficial da linguagem C++. Ele foi publicado em 1998 e introduziu muitas das características básicas da linguagem, como classes, herança, sobrecarga de funções e polimorfismo. O C++98 é conhecido por ser um padrão muito estável e confiável, e muitas empresas ainda o usam para desenvolver software. No entanto, o C++98 tem algumas limitações em relação a padrões mais recentes, como C++11, C++14 e C++17, que adicionaram muitos recursos novos e poderosos à linguagem.

***

## Nomenclatura:

  ###  Escreva os nomes das classes no formato UpperCamelCase 

 **UpperCamelCase:** É um estilo de escrita onde cada palavra é escrita com a primeira letra em maiúscula, sem espaços entre as palavras. É comumente utilizado em nomes de classes em linguagens de programação como por exemplo: MinhaClasse.

Arquivos contendo código de classe serão sempre ser nomeado de acordo com o nome da classe.Exemplo: ClassName.hpp/ClassName.h, ClassName.cpp ou ClassName.tpp.


***

### Permitido/Proibido:

*  Permissão para usar quase tudo da biblioteca padrão. Usar o máximo possível as versões em C++ das funções C;
*  Não pode usar nenhuma outra biblioteca externa. Isso significa que as bibliotecas C++11 (e formas derivadas) e Boost são proibidas.
* As seguintes funções também são proibidas: *printf(),*alloc() e free().
 

***

### Alguns requisitos de Projeto:

* Do **Módulo 02 ao Módulo 08**, suas aulas devem ser elaboradas na **_Forma Ortodoxo Canônica_**, exceto quando explicitamente declarado de outra forma.
* Qualquer implementação de função colocada em um arquivo de cabeçalho (exceto para modelos de função) não é permitido.
* Cabeçalhos devem ter a capacidade de serem usado independentemente.eles devem incluir todas as dependências de que precisam. Para evitar o problema de inclusão dupla adicione **[guardas de inclusão](https://github.com/jorgeedualves/CPP/wiki/03:-Modulo-00#guardas-de-inclus%C3%A3o)**.
* **Vazamento de memória(Memory leakage)** - Quando você aloca memória (usando a palavra-chave **_new_**), deve evitar **memory leaks**.
 
***

 > **fsanitize**
   
O fsanitize é uma opção disponível em alguns compiladores C++ que permite habilitar recursos de detecção de erros em tempo de execução. Esses recursos são projetados para ajudar a identificar e diagnosticar erros comuns em programas, como estouro de buffer, acesso inválido à memória, uso incorreto de ponteiros e outras situações que podem levar a comportamentos indefinidos.

Ao compilar um programa com a opção -fsanitize, o compilador adiciona instrumentações adicionais ao código gerado. Essas instrumentações permitem que o tempo de execução monitore certas condições e comportamentos durante a execução do programa. Se uma condição de erro for detectada, uma mensagem de erro será emitida e o programa será encerrado.

Existem várias opções de fsanitize disponíveis, cada uma delas focada em detectar um tipo específico de erro. Algumas das opções mais comuns incluem:

    -fsanitize=address: Detecta erros relacionados ao uso incorreto de memória, como acesso inválido, leitura/gravação fora dos limites de uma matriz, vazamento de memória e uso de ponteiros inválidos.

    -fsanitize=undefined: Detecta comportamentos indefinidos no programa, como uso de valores não inicializados, divisão por zero, operações aritméticas com estouro e outros erros que violam o padrão da linguagem.

    -fsanitize=leak: Detecta vazamentos de memória, ou seja, quando o programa aloca memória dinamicamente e não a libera adequadamente.

    -fsanitize=thread: Detecta erros de concorrência e uso incorreto de primitivas de sincronização em programas multithread.

    -fsanitize=memory: Detecta erros de uso de memória, como referências nulas, leitura/gravação fora dos limites de alocações dinâmicas e uso de ponteiros inválidos.

Essas são apenas algumas das opções mais comuns, e a disponibilidade e comportamento exato das opções fsanitize podem variar dependendo do compilador utilizado.

É importante observar que o uso de fsanitize adiciona overhead ao programa, pois envolve a adição de instruções extras para a detecção de erros em tempo de execução. Portanto, é comum usar o fsanitize durante o desenvolvimento e teste do programa para identificar e corrigir erros, mas desativá-lo em compilações finais otimizadas para produção.

O fsanitize é uma ferramenta útil para melhorar a segurança e confiabilidade de programas C++, fornecendo detecção de erros em tempo de execução e facilitando a depuração e identificação de problemas em programas complexos.

***

 > **Valgrind**

Valgrind é uma ferramenta poderosa usada para detectar erros de memória, vazamentos de memória e problemas de desempenho em programas C e C++. É uma ferramenta de depuração e profiling muito popular que é executada em tempo de execução e fornece informações detalhadas sobre o uso da memória pelo programa.

Quando um programa é executado com o Valgrind, ele é executado em um ambiente simulado, e o Valgrind monitora todas as alocações e desalocações de memória realizadas pelo programa. Ele rastreia o uso da memória, verifica se há vazamentos de memória (quando a memória alocada não é liberada corretamente) e relata quaisquer erros ou problemas encontrados.

Algumas das principais funcionalidades e ferramentas fornecidas pelo Valgrind incluem:

    Detector de erros de memória: O Valgrind rastreia e relata erros de acesso inválido à memória, uso de memória não inicializada, leitura/gravação fora dos limites de arrays e outros erros relacionados ao uso incorreto da memória.

    Detector de vazamentos de memória: O Valgrind identifica alocações de memória que não foram liberadas corretamente, ou seja, vazamentos de memória, e relata esses vazamentos, fornecendo informações sobre onde ocorreu a alocação da memória.

    Detector de problemas de sincronização: O Valgrind pode identificar problemas relacionados à sincronização em programas multithread, como condições de corrida, acesso concorrente a regiões críticas e uso incorreto de primitivas de sincronização.

    Profiling de desempenho: Além da detecção de erros, o Valgrind também possui ferramentas de profiling que podem ser usadas para analisar o desempenho do programa, identificar gargalos e otimizar o código.

Para usar o Valgrind, geralmente é necessário compilar o programa com suporte ao Valgrind e executá-lo usando o comando valgrind. O Valgrind produz um relatório detalhado, destacando os erros encontrados, vazamentos de memória e outras informações úteis para a depuração do programa.

É importante observar que o Valgrind pode adicionar um overhead significativo ao tempo de execução do programa, já que ele simula a execução e realiza verificações detalhadas em tempo real. Portanto, é comum usar o Valgrind durante o desenvolvimento e teste de programas para identificar e corrigir problemas, mas desativá-lo em compilações finais otimizadas para produção.

O Valgrind é uma ferramenta valiosa para melhorar a qualidade e confiabilidade de programas C e C++, fornecendo detecção de erros de memória e vazamentos de memória em tempo de execução e facilitando a depuração e otimização de programas complexos.
  
