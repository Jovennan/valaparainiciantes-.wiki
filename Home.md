Bem vindo à valaparainiciantes- wiki!

#Tutorial Vala

##Introdução

Advertência: Vala é um projeto em andamento, e suas características poderão sofrer alterações. Vou tentar manter este tutorial como até quando eu puder, mas eu não sou perfeito. Além disso, eu não posso prometer que as técnicas que eu sugiro são necessariamente as melhores na prática, mas mais uma vez eu vou tentar manter-me com esse tipo de coisa.

###O que é Vala?

Vala é uma nova linguagem de programação que permite técnicas de programação modernas para ser usada para escrever aplicações que executam sobre as bibliotecas GNOME de tempo de execução, particularmente GLib e GObject. Esta plataforma tem muito tempo, desde um ambiente de programação muito completo, com características tais como um sistema de tipo dinâmico e gerenciamento de memória assistida. Antes de Vala, as únicas maneiras de programar para a plataforma estava com a API C nativa da máquina, que expõe um monte de detalhes, muitas vezes indesejados, com uma linguagem de alto nível que tem uma máquina virtual de atendimento, tais como Python ou no idioma Mono C#, ou alternativamente, com C++ através de uma biblioteca wrapper.

Vala é diferente de todas as outras técnicas, como ele gera código C que pode ser compilado para ser executado sem apoio extra além das bibliotecas da plataforma GNOME. Isto tem várias conseqüências, mas o mais importante:

Programas escritos em Vala deve ter um desempenho muito semelhantes aos gravados diretamente escritos em C, embora seja mais fácil e mais rápido para escrever e manter.
Uma aplicação Vala não pode fazer nada que um C equivalente não pode. Entretanto Vala introduz uma série de recursos de linguagem que não estão disponíveis em C, estes são todos mapeados para construções C, embora eles são muitas vezes aqueles que são difíceis ou muito demorado para escrever diretamente.
Como tal, enquanto Vala é uma linguagem moderna, com todas as características que você esperaria, ele ganha seu poder a partir de uma plataforma já existente, e deve, de certa forma em conformidade com as regras estabelecidas por ele.

###Para quem é este tutorial?

Este tutorial não vai entrar em profundidade sobre as práticas básicas de programação. Ele irá explicar brevemente os princípios de programação orientada a objetos, sempre focando em como Vala aplicado os conceitos. Como tal, será útil se você já tiver experiência de uma variedade de linguagens de programação, embora o conhecimento aprofundado de qualquer uma em particular não é necessário.

Vala compartilha um monte de sintaxe com C#, mas eu vou tentar evitar descrever características em termos de sua semelhança ou diferenças tanto com C# ou Java, com o objetivo de fazer o tutorial mais acessível.

O que será útil é uma compreensão razoável do C. Enquanto isso não é necessário para a compreensão Vala, por si só, é importante perceber que os programas Vala são executados como C, e muitas vezes vai interagir com bibliotecas C. Conhecimento de C certamente fará uma compreensão mais profunda da Vala muito mais fácil de ser atingida.

###Convenções

O código estará em texto com espaçamento simples, os comandos serão todos prefaciado com um $. Fora isso, tudo o que deveria ser óbvio. Eu tendo a codificar de forma muito explícita, incluindo algumas informações que realmente está implícita. Vou tentar explicar onde algumas coisas podem ser omitidas, mas isso não significa que eu encorajo você a fazer para isso.


Em algum momento eu vou adicionar em referências à documentação Vala, mas isso não é realmente possível ainda.

##Um Primeiro Programa

Infelizmente previsível, mas ainda:

https://github.com/Jovennan/valaparainiciantes-/wiki/hello.vala#

Claro, que é um programa Vala Olá Mundo. Eu espero que você possa reconhecer algumas partes bem o suficiente, mas apenas para ser didático vou passar por isso passo a passo.

    class Demo.HelloWorld : GLib.Object {

Esta linha identifica o início de uma definição de classe. O conceito de classes em Vala é muito semelhante ao de outras linguagens de programação. Uma classe é basicamente um tipo de objeto, dos quais instâncias podem ser criadas, todas com as mesmas propriedades. A implementação dos tipos delas classificados é cuidado pela biblioteca gobject, mas detalhes desta não são importantes para o uso geral.

O que é importante notar é que esta classe esteja especificamente descrito como sendo uma subclasse de _GLib.Object_. Isso ocorre porque Vala permite outros tipos de classe, mas na maioria dos casos, este é o tipo que você deseja. Na verdade, algumas características da linguagem de Vala só são permitidas se sua classe é descendente de GLib's _Object_.

Outras partes desta linha mostra namespacing e nomes totalmente qualificados, embora estes serão explicados mais adiante.

    public static int main(string[] args) {

Este é o início de uma definição do método. Um método é uma função relacionada com um tipo de objeto(classe) que pode ser executada sobre um objeto deste tipo(instância). O método _estatic_ significa que o método pode ser chamado sem possuir uma instância específica do tipo. O fato de que este método é chamado de _main_ e tem a assinatura que faz significa que Vala irá reconhecê-lo como ponto de entrada para o programa.

O método _main_ não tem de ser definidas dentro de uma classe. No entanto, se for definida dentro de uma classe deve ser estático. Não importa se é _public_ ou _private_. O tipo de retorno pode ser _int_ ou _void_. Com um tipo de retorno _void_ o programa terminará implicitamente com código de saída 0. O _string[ ]_(vetor de string) como parâmetro definindo _args_(os argumentos do método) é opcional.

    stdout.printf("Hello, World\n");

_stdout_ é um objeto no espaço de nomes _GLib_ que Vala garante que você tenha acesso a sempre que necessário. Esta linha instrui Vala para executar o método chamado _printf_ do objeto _stdout_, com a _string Hello_ como um argumento. Em Vala, esta é sempre a sintaxe que você usa para chamar um método em um objeto, ou para acessar dados de um objeto. \n é a sequência de escape para uma nova linha.

    return 0;

_return_ devolve um valor para o solicitante e termina a execução do método _main_, que também termina a execução do programa. O valor devolvido do método _main_ é então tomado como o código de saída do programa.

As últimas linhas simplesmente acabar com as definições do método e classe.

###Compilando e Executando

    $ valac hello.vala
    $ ./hello

_valac_ é o compilador Vala, que irá compilar o código Vala em um binário. O binário resultante terá o mesmo nome do arquivo de origem e pode ser executado diretamente na máquina. Você provavelmente pode adivinhar a saída.

##Noções básicas

##Arquivos fontes e compilação

Código Vala é escrito em arquivos com extensões _.vala_. O Vala não exige tanto uma estrutura como uma linguagem semelhante ao Java - não existem conceitos de pacotes ou arquivos de classe da mesma forma. Em vez disso a estrutura é definida pelo texto dentro de cada arquivo, descrevendo a localização lógica do código com construções tais como namespaces. Quando você quer compilar o código Vala, você dá ao compilador uma lista dos arquivos necessários, e Vala vai funcionar como eles se encaixam.

O resultado de tudo isso é que você pode colocar quantas classes ou funções em um arquivo que você quiser, mesmo combinando peças de diferentes namespaces juntos. Isso não é necessariamente uma boa ideia. Há certas convenções que você provavelmente vai querer seguir. Um bom exemplo de como estruturar um projeto em Vala é o próprio projeto de Vala.

Todos os arquivos de origem para o mesmo pacote são fornecidos como parâmetros de linha de comando para o compilador Vala _valac_, junto com sinalizadores de compilador. Isso funciona da mesma forma como o código-fonte Java é compilado. Por exemplo:

    $ valac compiler.vala --pkg libvala

Vai produzir um binário com o nome _compiler_ que liga com o pacote _libvala_. Na verdade, esta é a forma como o compilador Valac é produzido!

Se quiser que o binário tenha um nome diferente ou se você deve passar vários arquivos de origem para o compilador você pode especificar o nome do binário explicitamente com a opção -o:

    $ valac source1.vala source2.vala -o myprogram
    $ ./myprogram

Se você executar _valac_ com a _flag -C_, não irá compilar o seu programa em um arquivo binário. Em vez disso, irá imprimir o código C intermediário para cada um dos seus arquivos fonte Vala em um arquivo fonte C correspondente, neste caso _source1.c_ e _source2.c_. Se você olhar para o conteúdo desses arquivos você pode ver que a programação de uma classe em Vala é equivalente à mesma tarefa em C, mas muito mais sucinto. Você também vai notar que esta classe é registrado dinamicamente no sistema em execução. Este é um bom exemplo do poder da plataforma GNOME, mas como eu disse antes, você não precisa saber muito sobre isso para usar Vala.
Se você quiser ter um arquivo de cabeçalho C para o seu projeto, você pode usar a opção -H:

    $ valac hello.vala -C -H hello.h

