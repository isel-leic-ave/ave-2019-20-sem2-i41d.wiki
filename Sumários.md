**Aulas**:
* _26-02-2020_ - [Aula 01 - Apresentação](#aula-01)
* _02-03-2020_ - [Aula 02 - Unmanaged versus Managed](#aula-02)
* _02-03-2020_ - [Aula 03 - Class Loader, Jitter, Verifier e IL](#aula-03)
* _04-03-2020_ - [Aula 04 - Programming with Metadata (Cap 4.2 Essential .Net)](#aula-04)
* _09-03-2020_ - [Aula 05 - Programming with Metadata (Cap 4.2 Essential .Net)](#aula-05)
* _09-03-2020_ - [Aula 06 - Reflection Arrays](#aula-06)
* _11-03-2020_ - [Aula 07 - Special Methods (Cap 4.3 Essential .Net)](#aula-07)
* _18-03-2020_ - [Aula 08 - _Logger_ com _Custom Attributes_ (Cap 4.4 Essential .Net)](#aula-08)
* _23-03-2020_ - [Aula 09 - Exercícios](#aula-09)
* _23-03-2020_ - [Aula 10 - Compatibilidade entre tipos (Cap 4.3 Essential .Net)](#aula-10)
* _25-03-2020_ - [Aula 11 - Exercícios; Tipos em Runtime (Cap 4.1 Essential .Net)](#aula-11)
* _30-03-2020_ - Aula 12 - Trabalho 1 
* _01-04-2020_ - Aula 13 e 14 - Trabalho 1 
* _15-04-2020_ - [Aula 15 - Meta-programming and `System.Reflection.Emit`](#aula-15)
* _20-04-2020_ - Aula 16 e 17 - Trabalho 2 
* _22-04-2020_ - [Aula 18 - Tipos em _runtime_ (Cap 5 Instances .Net)](#aula-18)
* _27-04-2020_ - Aula 19 e 20 - Trabalho 2 
* _29-04-2020_ - [Aula 21 - Tipos valor e benchmarking (Cap 5.1 a 5.5 Essential .Net)](#aula-21)
* _06-05-2020_ - [Aula 24 - Sequências](#aula-24)
* _11-05-2020_ - [Aula 25 - Sequências e Expressões Lambda](#aula-25)
* _11-05-2020_ - [Aula 26 - Sequências _Eager versus Lazy_](#aula-26)
* _13-05-2020_ - [Aula 27 - Sequências _generators_ `yield` e Genéricos](#aula-27)
* _18-05-2020_ - Aula 19 e 20 - Trabalho 2 
* _20-05-2020_ - [Aula 30 - Delegates](#aula-30)
* _25-05-2020_ - Aula 31 e 32 - Trabalho 3
* _27-05-2020_ - [Aula 33 - Chamada a Métodos (Cap 6.1 e 6.2 do Essential .Net)](#aula-33)
* _01-06-2020_ - Aula 34 e 35 - Trabalho 3
* _03-06-2020_ - [Aula 36 - Exercícios: reflexão, interfaces e delegates](#aula-36)
* _08-06-2020_ - Aula 37 e 38 - Avaliação intermédia Trabalho 3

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


## <a name="aula-05">Aula 05 - Programming with Metadata (Cap 4.2 Essential .Net)</a>

* Resolução do TPC e implementação de funções utilitárias de introspecção:
  * `PrintMethods`
  * `PrintParameters`
  * `PrintInheritance`
  * `PrintInterfaces`
* `MethodInfo`: `GetParameters()` e `ParameterInfo`
* `Type`: Propriedade `BaseType`
* `Type`: Método `GetInterfaces()`
***
* Representante de tipo em Java – `Class`;
* Método Java `getClass()` -- `GetType()` em .Net
* Propriedade Java `.class` -- operador .net `typeof(...)`
* `GetType()` para o mesmo tipo, retorna sempre a referência para o mesmo **representante** -- a mesma instância de `Type`.
* A VM mantém apenas um representante (instância de `Type`) para cada tipo carregado.
* `GetType()` vs `typeof` -- tempo de compilação vs tempo de execução.
***
* Implementação de um `Logger` para _print_ do estado de um objecto (valor dos campos de instância)
* `FieldInfo::GetValue(object target)`
* Chamada a métodos via reflexão através do `Invoke(object, object[])`


## <a name="aula-06">Aula 06 - Reflection Arrays (Cap 4.2 Essential .Net)</a>

* Suporte do `Logger` para _Arrays_
* API de Reflexão para Arrays: `Type::IsArray` e `Type::GetElementType()`
* Complatibilidade de Array com `IEnumerable`
***
* !!!! Alerta aos "custos" da API Reflexão
* !!!! Minimizar a repetição de leitura de informação via Reflexão !!!!
* Implementação do `Logger` com _estratégias_ de manutenção e obtenção do valor de um membro de um objecto -- `IGetter`.


## <a name="aula-07">Aula 07 - Special Methods (Cap 4.3 Essential .Net)</a>

* Correcção do TPC.
* Definição de **propriedades** -- resultado da compilação e metadata.
* API de Reflexão sobre propriedades
* _Auto-implemented Properties_
***
* **Custom attributes**
* Papel dos _custom attributes_ como forma de expressão de intenções
* Definição de novos atributos:
    * Parâmetros de atributos com e sem nome
    * Persistência dos *custom attributes* na metadata
* `AttributeUsageAttribute` => restrição sobre o `target` e `AllowMultiple`
* Comparação entre *custom attibutes* e anotações Java
* Inspecção de _custom attributes_ em tempo de execução
* `IsDefined()` e `GetCustomAttributes()`

## <a name="aula-08">Aula 08 - _Logger_ com _Custom Attributes_ (Cap 4.4 Essential .Net)</a>

* Resolução do TPC.
* Lembrar: `MemberInfo` é tipo base de: `FieldInfo`, `MethodInfo`, `PropertyInfo`, etc...
* _Custom attribute_ `ToLog` para anotar as propriedades que podem ser _logadas_
* _Custom attribute_ `LogFormatter` para definir o comportamento 
de formatação do valor da propriedade _logada_.
* _Logger_ versões:
  1. anterior `=>` API: `Logger` com `Log(object)`
  2. actual   `=>` API: `Logger` com `Log(object)` + `ToLog`
  3. futura   `=>` API: `Logger` com `Log(object)` + `ToLog` + `LogFormatter`
* Desenho de `GetterFormatter` (padrão de desenho Decorator):
```
IGetter
  ^
  |-----------------------------------|
  |                                   |
GetterFormatter ----> Member ???? => IGetter
               |
               |----> LogFormatterAttribute (pode ser LogFormatterFirstName, ou LogFormatterTruncate, etc )
```
* O que faz o `Call()` do `GetterFormatter` ?
    1. Faz `GetValue` ??? `Invoke` ??? Resposta: Não `=>` `Call()` ao `IGetter`.
    2. Chama o `Format(valor da Propriedade | Campo | Method | .... )` do `LogFormatterAttribute`.

## <a name="aula-09">Aula 09 - Exercícios</a>

Nas perguntas que seguem podem ser apresentados exemplos com utilização da classe `Student`.

```csharp
class Student {
  [Comparison(2)] int nr;             // int é IComparable
  string name;                        // string é IComparable
  [Comparison(1)] string nationality; // string é IComparable
...
}
```

Dada a definição da interface `IComparer` (`interface IComparer { int Compare(object x, object y); }`),
implemente a classe `Comparator` que implementa `IComparer` e cujo método
`Compare` compara dois objectos retornando um valor que indica quando um é menor,
igual ou maior que o outro. (Recorra a API de System.Reflection).

Use como critério de comparação os valores dos campos anotados com o custom attribute
`ComparisonAttribute` e que sejam do tipo `IComparable`
(`interface IComparable{int CompareTo(object obj)}`).
Implemente também o custom attribute `ComparisonAttribute`.

```csharp
Student s1 = new Student(12000, "Ana", "pt");
Student s2 = new Student(14000, "Ana", "pt");
Student s3 = new Student(11000, "Ana", "en");
IComparer cmp = new Comparator(typeof(Student)); // Usa como critérios: 1o nationality e 2o nr
int res1 = cmp.Compare(s1, s2); // res < 0 porque têm a mesma nationality e 12000 é menor que 14000
int res2 = cmp.Compare(s2, s3); // res > 0 porque “pt” é maior que “en”
```
## <a name="aula-10">Aula 10 - compatibilidade entre tipos (Cap 4.3 Essential .Net)</a>

* Reflexão: verificação de compatibilidade entre tipos (Cap 4.3 Essential .Net):
   * `IsSubclassOf` e `IsAssignableFrom`
* [TPC09](https://github.com/isel-leic-ave/ave-2019-20-sem2-i41d/wiki/Tpc#tpc-09----reflex%C3%A3o)

## <a name="aula-11">Aula 11 - Exercícios; Tipos em Runtime (Cap 4.1 Essential .Net)</a>

* Análise das implementações dos alunos do TPC9:
  1. Não faz sentido: `(IComparer)Activator.CreateInstance(typeof(FieldComparer))`
     * Melhor: `new FieldCompararer(); // O programador é o autor do tipo que está a instanciar.`
  2. Do lado do cliente (App.cs) dos tipos `AdressByStreet`, `AccountByBalance`, ou qualquer outro não faz sentido usar reflexão.
  3. `if (x.GetType() != typeof(IComparable) || y.GetType() != typeof(IComparable))` -- **SEMPRE true !!!!!**
* Verificar compatibilidade:
  * Opção 1. `if(!typeof(IComparable)).IsAssignableFrom(x.GetType() || ...)`
  * Opção 2. `if(!(x is IComparable) || ...) // <=> x instanceof Comparable`
* Alternativa:
```csharp
IComparable cx = x as IComparable; // referencia x ou null em caso de incompatibilidade
IComparable cy = y as IComparable; 
if(cx == null || cy == null) ....
return cx.compareTo(cy);
```

***
* Detalhe do operador IL `castclass`:
  * em caso de sucesso deixa a referência no topo do stack
  * em caso de insucesso dá excepção.
* operadores Csharp `as` -- retorna `null` em caso de insucesso.
* operadores IL `isinst`
* operadores Csharp `is`

## <a name="aula-15">Aula 15 - Aula 15 - Meta-programming and `System.Reflection.Emit`</a>

* Modelo de objectos de `System.Reflection.Emit`
   *  `AssemblyBuilder`, `ModuleBuilder`, `TypeBuilder`, `MethodBuidler` e
      `ILGenerator`
* Implementação de um exemplo de geração dinâmica de uma class conforme
  [AssemblyBuilder](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.emit.assemblybuilder?view=netframework-4.8)
* Implementação de `LoggerDynamic` que elimina o uso de reflexão na leitura de
  valores de campos.
* [Slides da aula 15](isel-ave-2020-week-6-meta-programming.pdf)

Abordagem: 

1. Princípio do uso de Emit: “_Usar Reflexão para gerar IL_” e "**NÃO** _gerar
   IL que faz Reflexão_”.
2. Implementar uma classe em C\# hard-coded à imagem do código que se quer gerar
   dinamicamente. Compilar e usar esse IL como base. E.g. `GetterFldStudentNr`,
   `GetterFldStudentName`, ou outro.
3. Usar ferramenta `PEVerify.exe` para validar a conformidade dos componentes
   gerados.

## <a name="aula-18">Aula 18 - Tipos em _runtime_ (Cap 5 Instances .Net)</a>

* Categorias de Tipos: tipos valor e tipos referência;
* Valores vs Objectos;
* _Layout_ dos objectos;
* Cabeçalho: `sync#` e `htype` (_Type Handle_)
* Estrutura com informação de tipo -- `COREINFO_CLASS_STRUCT`
* Tipos valor estendem de `System.ValueType`
* Tipos valor não podem ser derivados.
***
* **Tipos referência** são instanciados com o operador Csharp `new` => IL `newobj`
* **Tipos Valor** **NÃO são instanciados**, mas apenas **inicializados**:
   * Chamada ao construtor sem parâmetros de um tipo valor gera um `initobj` (inicializa os campos a 0/null)
* Conversão entre Tipos Referencia e Valor -- **boxing** e **unboxing**.
* Tipos **primitivos** podem ser Valor ou Referência e.g. `int`, `string`, etc.
* !!! Em .Net: `int` `<=>` `System.Int32` -- não existe conversão
* !!! Em Java: `int` `!=` `java.lang.Integer` -- conversão implica **boxing** ou **unboxing**.
* [Slides da aula 18](isel-ave-2020-week-7-instances.pdf)

## <a name="aula-21">Aula 21 - tipos valor e benchmarking (Cap 5.1 a 5.5 Essential .Net)</a>

* **Tipos referência** são instanciados com o operador Csharp `new` => IL `newobj`
* Detalhe da instrução `newobj` - responsabilidade na **instanciação**: 
    1. alocação em memória do espaço necessário para alojar o objecto.
    2. inicialização do _header_ e inicialização do restante espaço a zero
    3. chamada ao construtor
* **Tipos Valor** **NÃO são instanciados**, mas apenas **inicializados**:
   * Chamada ao construtor sem parâmetros de um tipo valor gera um `initobj` (inicializa os campos a 0/null)
* Instrução IL `ldloca`
* Exemplificação de `ldloca` e `initobj`
* Sendo Point uma _struct_ então a chamada a `new Point(8, 9)` NÃO gera `initobj`, mas apenas a chamada ao construtor.
* Uma _struct_ não pode definir um construtor sem parametros, apenas **com** parâmetros.
***
* Implementação de um teste de desempenho.
* Alguns considerações nos testes de desempenho: 
   * evitar IO
   * descartar execuções díspares por outros efeitos do AVE com o _Jitter_, ou GC
   * executar várias iterações que permitam ao AVE fazer optimizações.
* Detalhe do `NBEnch`

## <a name="aula-24">Aula 24 - Sequências</a>
* Introdução ao conceito de **Sequência**, e.g. `[]`, `IList`, `IEnumerable`, ..
* Implementação de funções utilitárias sobre sequências: _convert_ e _filter_ 
***
* **Exercício**: Dada um `IEnumerable` listar o primeiro nome de todos os alunos com número superior a 46040 e primeira letra `J`.
* **Versão 1**: implementar as funções `ConvertToStudents`, `ConvertToName`, `FilterNameStartsWith` e `FilterWithNumberGreaterThan`.
* **Versão 2**: eliminar a dependência do modelo de domínio criando um único conversor e uma única filtragem:
    * `IEnumerable Convert(IEnumerable src, Function conv)`
    * `IEnumerable Filter(IEnumerable src, Predicate p)`
* Definição das interfaces `Function` e `Predicate`: 
   * `interface Predicate { bool Invoke(object item); }`
   * `interface Function { object Invoke(object item); }`

## <a name="aula-25">Aula 25 - Sequências e Expressões Lambda</a>

* **Versão 3**: Usar **delegate** em vez de _interface_ para definição de `Function` e `Predicate`.
***
* Introdução às **Expressões Lambda** como representação de **métodos anónimos**:
   * resulta na criação de um novo método com um nome atribuído pelo compilador (**método anónimo**)
* A utilização de **expressões lambda** evidencia a **parametrização de comportamento** onde é visível a passagem explícita de **código por parâmetro**:
   * `Filter(..., item => ((Student) item).nr > 42000 ))`
* Expressão Lambda = **expressão** que representa uma **implementação concisa** de um **método anónimo**.
* **Sintaxe** das Expressões Lambda

## <a name="aula-26">Aula 26 - Sequências _Eager versus Lazy_</a>

* Distinção entre processamento _Eager_ e _Lazy_
* Detalhe de `IEnumerable` e `IEnumerator`
* **Versão 4**: Implementação _Lazy_ para `Converter`, `Filter`, `Distinct`, `Limit`  e `Skip`
* TPC: Implementar o `Concat`

## <a name="aula-27">Aula 27 - Sequências _generators_ `yield` e Genéricos</a>

* Iteradores _lazy_ -- instrução `yield`
* Conceito de [_Generator_](https://en.wikipedia.org/wiki/Generator_(computer_programming))
***
* Genéricos:
   * Classes genéricas – classes com parâmetros de tipo
   * Métodos genéricos – métodos com **parâmetros de tipo**.
* Inferência dos **argumentos de tipo** a partir dos parâmetros actuais.
* Definição dos métodos genéricos: `Convert<T, R>()` e `Filter<T>()`
* _Delegates_ de `System`: `Func<T,R>` e `Predicate<T>`
* Métodos utilitários de `System.Linq`

## <a name="aula-30">Aula 30 - Delegates</a>

* Análise do código resultante da compilação da **definição** e **utilização** de um _delegate_
* Uma instância de um _delegate_ contém internamente um ponteiro para uma função.
* _Delegate_ como uma forma _type safe_ de usar um ponteiro para uma função.
* O método encapsulado num _delegate_ pode ser chamado indirectamente através desse _delegate_. E.g. seja `Function f` então podemos fazer `f.Invoke(n)`. 
* Em C\# escrever `f.Invoke(n)` é equivalente a `f(n)`
* Campos `_methodPtr` e `_target` herdados da classe `Delegate`
* Instrução IL `ldftn`
* Construtor de um tipo _delegate_ recebe os dois parâmetros que inicializarão os campos anteriores:
  * `new Function(App.Foo);` `<=>` `App.Foo`
* Diferença de instanciar um tipo _delegate_ para um método estático ou de instância.
***
* `Logger` com `For<T, R>(string name, Func<T, R> getter)`
* [Slides da aula 30](isel-ave-2020-week-11-delegates.pdf)

## <a name="aula-33">Aula 33 - Chamada a Métodos (Cap 6.1 e 6.2 do Essential .Net)</a>

* Evidenciar o `this` como o 1º argumento passado a um método de instância
* Detalhe do código _assembly_ gerado para **despacho estático** (endereço do método) e **despacho dinâmico** (baseado em **offset do método**)
* Métodos de instância requerem uma referência para a instância chamada -- **target**;
* Abordagem do compilador do C# na geração de `call` ou `callvirt` -- este último sempre usado para métodos de instância para verificar se o _target_ é diferente de `null`.
* Demonstração da verificação feita por `callvirt`.

## <a name="aula-36">Aula 36 - Exercícios: reflexão, interfaces e delegates</a>

### Exercício 1

Pretende-se desenvolver uma biblioteca para definição e validação de regras
sobre **propriedades** de objectos. Uma regra é representada pela interface
`IValidation { bool Validate(object obj); }` (exemplos de implementações desta
interface: `Above18`, `NotNull`).

Uma instância de `Validator<T>` representa validadores para uma
**entidade de domínio** de tipo `T` (e.g. `Student`, `Artist`, `Track`, etc),
sobre a qual é possível acrescentar regras de validação para determinadas
**propriedades** (identificada pelo seu nome),  tal como apresentado no exemplo
seguinte:

<table>
<tr>
<td>

```csharp
Student s = new Student(); s.Age = 20; s.Name = "Anacleto";
Validator<Student> validator = new Validator<Student>()
                .AddValidation("Age", new Above18())
                .AddValidation("Name", new NotNull());
validator.Validate(s);
```

</td>
<td>

```csharp
class Student {
  public int Age {get; set; }
  public String Name{get; set; }
}
```

</tr>
</td>
<table>

Requisitos: 
* Não use qualquer tipo de colecção como `List`, `Dictionary` ou outra.
* Podem ser adicionados diferentes validações sobre a mesma propriedade.
* Uma instância de `Validator<T>` deve ser imutável. Ou seja,
`validator1` e `validator2` representam validadores diferentes no exemplo seguinte: 

```csharp
Validator<Student> validator1 = new Validator<Student>().AddValidation("Age", new Above18())
Validator<Student> validator2 = validator1.AddValidation("Name", new NotNull());
Student s = new Student(); s.Age = 20; s.Name = null;
validator1.Validate(s); // => succesful 
validator2.Validate(s); // => ValidationException
```

1. [1] (_warmup_) Implemente a classe `Above18`, que retorna `true` se o valor recebido por
parâmetro for superior a 18, ou `false` caso contrário.
1. [2] Implemente a classe `Validator<T>` tendo em conta que o método `Validate`
lança a exceção `ValidationException`, se falhar alguma das regras. 
1. [2] Sem alterar o código escrito anteriormente, acrescente o necessário para
que seja suportada a adição de regras na forma de delegates do tipo `Func<W, bool>`,
conforme demonstra o exemplo seguinte. Se a propriedade indicada não for
do tipo W, então é lançada a exceção `TypeMismatchException`.
```csharp
Validator<Student> validator = new Validator<Student>().AddValidation<String>("Name", UtilMethods.Max50Chars);
/* ... */ 
class UtilMethods { 
    public static bool Max50Chars(String s) {     /* ... */ }
}
```
