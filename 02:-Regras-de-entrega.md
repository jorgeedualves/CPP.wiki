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

* **Vazamento de memória(Memory leakage)** - Quando você aloca memória (usando a palavra-chave **_new_**), deve evitar **memory leaks**.
* Do **Módulo 02 ao Módulo 08**, suas aulas devem ser elaboradas na **_Forma Ortodoxo Canônica_**, exceto quando explicitamente declarado de outra forma.
* Qualquer implementação de função colocada em um arquivo de cabeçalho (exceto para modelos de função) não é permitido.
* Cabeçalhos devem ter a capacidade de serem usado independentemente.eles devem incluir todas as dependências de que precisam. Para evitar o problema de inclusão dupla adicione **[guardas de inclusão](https://github.com/jorgeedualves/CPP/wiki/03:-Modulo-00#guardas-de-inclus%C3%A3o)**.