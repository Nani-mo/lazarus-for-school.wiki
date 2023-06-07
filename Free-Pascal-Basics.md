# Output / Input / Variablen



`Writeln();`                  <-- schreiben

`Readln();`                   <-- lesen

`var Name : Integer = 14;`    <-- Variable definieren und deklarieren


<br />


# If-Anweisung

### nur if:
ein einfaches if (das Readln ist notwendig, damit das Programm richtig funktioniert)
```pascal
    if x = 5 then
       Writeln('');
       Readln();
```

oder alternativ ohne "Readln();" :

```pascal
  if x = 5 then
    begin
       Writeln('ausgabe0');
       Writeln('ausgabe1');
    end;
```
### if / else if / else:

Wenn mit "else" gearbeitet wird, darf erst an den letzten Befehl ein Simikolon

```pascal
     if x = 5
        Writeln('ausgabe0')
     else if x = 6
        Writeln('ausgabe1')
     else
         Writeln('ausgabe2');
```

### if mit "and" / "or"

```pascal
     if (x = 5) and (x = 6) then
        begin
           Writeln(ausgabe0);
           Writeln(ausgabe1);
        end;
        
```




