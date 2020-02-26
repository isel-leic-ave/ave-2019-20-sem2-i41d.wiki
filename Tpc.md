## <a name="tpc-01">TPC 01</a> ##

1. Instalar Visual Studio 2019 em **INGLÊS**
  * [ISEL MSDNAA](https://eid.isel.pt/pInst/eISEL/LoginMSDNAA.php)
  * [Microsoft_Azure_Education](https://azureforeducation.microsoft.com/devtools)
2. Configurar o ambiente .Net Framework de linha de comando.
3. Testar a compilação de programas C# na linha de comando (i.e. `csc`)

## <a name="tpc-02">TPC 02 -- IL</a> ##

* Use o comando: `ilasm App.il` para gerar um módulo `App.exe` a partir do código fonte IL
  definido no ficheiro `App.il` da pasta
  [aula03-Exercicio-IL](https://github.com/isel-leic-ave/ave-2019-20-sem1-i41n/tree/master/aula03-Exercicio-IL).
* Verifique a execução de `App.exe` que deve produzir o seguinte _output_:

```
12, 6, 3, 10, 5, 16, 8, 4, 2, 1,
19, 58, 29, 88, 44, 22, 11, 34, 17, 52, 26, 13, 40, 20, 10, 5, 16, 8, 4, 2, 1,
```

* Implemente no ficheiro `Program.cs` a class `App` definida em C# equivalente à
  definição IL de `App.il`.
* Referência a algumas instruções IL usadas em `App.il`:
  * `bne.un.s` -- [bne_un_s](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.emit.opcodes.bne_un_s)
  * `brtrue.s` -- [brtrue.s](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.emit.opcodes.brtrue_s)

## <a name="tpc-03">TPC 03 -- Metadata e Reflexão</a> ##

1. Escreve um programa em C# equivalente ao código IL de [aula04-Exercicios-IL/ex2.il](https://github.com/isel-leic-ave/ave-2019-20-sem1-i41n/blob/master/aula04-Exercicios-IL/ex2.il)

1. Realize em Java a implementação equivalente ao programa [aula04-Reflect/App.cs](https://github.com/isel-leic-ave/ave-2019-20-sem1-i41n/tree/master/aula04-Reflect)

2. Altere a função `PrintBaseTypes` de modo a que apresente as interfaces implementadas
por cada tipo da hierarquia. Por exemplo,  a execução de 
```
PrintBaseTypes("Ola");
PrintBaseTypes(19);
PrintBaseTypes(new System.IO.DirectoryInfo("."));
```

tem o seguinte _output_:

```
String  (IComparable ICloneable IConvertible IEnumerable IComparable`1 IEnumerable`1 IEquatable`1 )
Int32  (IComparable IFormattable IConvertible IComparable`1 IEquatable`1 ) ValueType  ()
DirectoryInfo  (ISerializable ) FileSystemInfo  (ISerializable ) MarshalByRefObject  ()
```

## <a name="tpc-04">TPC 04 -- Metadata e Reflexão</a> ##

1. Adicione ao `Logger` da aula 7 suporte para que apresente também o estado das
propriedades de um objecto.

2. Pretende-se que o `Logger` seja configurável de modo a que possa ser indicado quais os
tipos de membros (campos, métodos ou propriedades) que devem ser apresentados. 
Para tal, o método `Log()` de `Logger` deve passar a ser de **instância**. 
O `Logger` passsa a poder ser usado com diferentes combinações de configuração. 
O exemplo seguinte apresenta dois casos possíveis de configuração do `Logger`:

```csharp
Logger loggerFm = new Logger();
loggerFm.ReadFields();
loggerFm.ReadMethods();
loggerFm.Log(s1);
loggerFm.Log(s2);
loggerFm.Log(pt);
Logger loggerP = new Logger();
loggerP.ReadProperties();
loggerP.Log(s1);
loggerP.Log(a);
loggerP.Log(pt);
```

## <a name="tpc-05">TPC 05 -- Metadata e Reflexão</a> ##

Experimetar diferentes configurações do `Logger` sobre objectos com _Auto-implemented Properties_.

## <a name="tpc-06">TPC 06 -- Sequências Lazy</a> ##

Implementar a operação `Distinct` lazy.