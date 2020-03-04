**Aulas**:
* _26-02-2020_ - [Aula 01 - Apresentação](#aula-01)
* _02-03-2020_ - [Aula 02 - Unmanaged versus Managed](#aula-02)
* _02-03-2020_ - [Aula 03 - Class Loader, Jitter, Verifier e IL](#aula-03)
* _04-03-2020_ - [Aula 04 - Programming with Metadata (Cap 4.2 Essential .Net)](#aula-04)


**Livro de Referência**: [Essential .NET, Volume 1: The Common Language
Runtime](https://www.oreilly.com/library/view/essential-net-volume/0201734117/),

---

## <a name="aula-01">Aula 01 - Apresentação</a>

* Regras de Avaliação 
* Bibliografia recomendada
* Ferramentas: `csc`, `ildasm`, `ilasm`, `peverify`
* Página no Github
***
* Introdução ao âmbito da disciplina de Ambientes Virtuais de Execução--**AVE**
* AVE ~ VM (_virtual machine_)
* **Foco** no AVE e **não** na linguagem C#
* Evolução histórica das plataformas .Net e Java
* Exemplos de linguagens para a JVM (Java, kotlin, Scala) e linguagens para .NET
  (C#, F#, VB)
* Essencial do C# semelhante à linguagem Java. E.g. `class A { static void foo()
  { }}`
* Utilização do compilador de C# de linha de comando (`csc`)
* 2 tipos de componentes em .NET: `.exe` (por omissão) e `.dll` (`csc /t:library`)
* Configuração do ambiente consola `VsDevCmd.bat`

## <a name="aula-02">Aula 02 - Unmanaged versus Managed</a>

* Noção de **Componente** como uma _Peça de Software Reutilizável_:
    * Contém - IR - representação intermédia (e.g. bytecodes, IL, etc)
    * Pronto a ser usado `=>` Não necessita ser compilado
    * API `=>` contracto
    * 1 funcionalidade indivisível `=>` 1 módulo (ficheiro)
* Exemplos de repositórios centrais de componentes: Maven (Java), Nuget (.net), NPM (Javascript)
* Vantagens do **Desenvolvimento de Sw por Componentes**:
    * Redução da complexidade;
    * Promover a reutilização.
* Distinção entre os papéis do programador que **fornece** um componente e o programador que **reutiliza** esse componente para a produção de uma aplicação, ou outro componente.
* Unidade de distribuição de componentes em Java: .class e Jar.
* Ambiente **Unmanaged** `<versus>` **Managed**
* Distinção entre **Ligação Estática** vs **Ligação Dinâmica** e **Tempo de Compilação** vs **Tempo de Execução**
***
* Cenário _unmanaged_ e componentes com código em linguagem máquina;
* Dificuldades da reutilização de componentes em ambiente _**unmanaged**_:
    * componentes em duas partes: _header_ + _obj_
    * necessitam de um ficheiro de _header_ que descreve os tipos definidos no componente
    * necessidade de _build_ para diferentes arquitecturas
    * mudanças **estruturais** (modificação do ficheiro de _header_) obrigam à **recompilação** e **ligação** das aplicações cliente.
    * mudanças de **comportamento** dos métodos obrigam apenas à **ligação** das aplicações cliente.
* Demonstração de um componente que define um tipo `Ponto` e uma aplicação `App` que reutiliza o componente anterior.
* Ferramentas de compilação e ligação em C:
  * `cl /c` -- compila, sem ligar e gera um obj;
  * `link comp1.obj comp2.lib etc`
***
* Cenário _managed_ e componentes com código em **linguagem intermédia**, e.g. _bytecodes_ (Java) ou IL (.net).:
   * Componentes auto-suficentes: IL + metadata (faz o papel do .h)
* **Jitter** (just-in-time compiler) -- responsável pela tradução do código intermédio (IL ou bytecodes) para linguagem máquina.

## <a name="aula-03">Aula 03 - Class Loader, Jitter, Verifier e IL</a>

* Detalhe da ferramenta de compilação em C# csc.
* Tipos de componentes em .Net: dll e executável.
* Papel da Metadata na **compilação** e em **tempo de execução**---no Verifier do AVE--- garante "_safety_";
* **_Verifier_** -- responsável por garantir a propriedade de _safety_, e.g. não existem acessos inválidos a memória.
* **Class Loader** -- carregamento "atrasado" de tipos (_on demand_)
* **Jitter** (just-in-time compiler) -- responsável pela tradução do código intermédio (IL ou bytecodes) para linguagem máquina.
* Assembler `ilasm`
* Ferramenta `peverify`
* Exemplo de adulteração do código IL e regeneração de um componente através do `ilasm` (_IL assembler_)
***
* Detalhe da Linguagem IL;
* Modelo de execução em Stack managed;
* Tabela de argumentos e variáveis locais.
* Operadores `st...` e `ld...`;
* `call`
* Opções de compilação `csc`: `optimize+` e `debug-`
* Optimizações compilador C# e Jitter;


## <a name="aula-04">Aula 04 - Programming with Metadata (Cap 4.2 Essential .Net)</a>

* Resolução do TPC;
* Exercícios de IL;
***
* Sistemas de Tipos .Net -- CTS (Common Type System)
* **Reflexão** -- `System.Reflection`
* **Reflexão** como uma API _object oriented_ sobre a _metadata_
* **Reflexão** como uma descrição das regras que caracterizam um sistema de tipos
* API de Reflexão do .net (`System.Reflection` Namespace): `Type`, `FieldInfo`, `MethodInfo`, `ConstructorInfo`,  `PropertyInfo`, `EventInfo` e classe abstracta `MemberInfo` que é tipo base dos anteriores
* Correspondência com os tipos do `java.lang.reflect`: `Class`, `Member`, `Method` e `Field`.
***
* Tipo `Type` como representante de um tipo -- Tipo `Class` representante de um tipo em Java.
* Tipo `Assembly` como representante da informação de um componente em .Net;
* `Assembly::LoadFrom(String path)` -- Carregamento programático de assemblies de um `path`
* `Assembly.GetAssembly(Type t))` -- obtenção do representante de `Assembly` onde foi definido o tipo `t`.
* `Assembly::GetTypes()` -- tipos constituintes de um Assembly;

