## <a name="tpc-01">TPC 01</a> ##

1. Instalar Visual Studio 2019 em **INGLÊS**
  * [ISEL MSDNAA](https://eid.isel.pt/pInst/eISEL/LoginMSDNAA.php)
  * [Microsoft_Azure_Education](https://azureforeducation.microsoft.com/devtools)
2. Configurar o ambiente .Net Framework de linha de comando.
3. Testar a compilação de programas C# na linha de comando (i.e. `csc`)


## <a name="tpc-02">TPC 02 -- IL</a> ##

* Use o comando: `ilasm App.il` para gerar um módulo `App.exe` a partir do código fonte IL
  definido no ficheiro `App.il` da pasta
  [aula03-TPC-IL](https://github.com/isel-leic-ave/ave-2019-20-sem2-i41d/blob/master/aula03-TPC-IL).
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
