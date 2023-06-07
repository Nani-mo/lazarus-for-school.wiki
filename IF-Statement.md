# Output / Input / Variablen



`Writeln();`                  <-- schreiben

`Readln();`                   <-- lesen

`var Name : Integer = 14;`    <-- Variable definieren und deklarieren


<br />


# If-Anweisung

<br />

## Operatoren:

<br />

`=`  <-- gleich

`<`  <-- kleiner als

`>`  <-- größer als

`<=` <-- kleiner gleich

`>=` <-- größer gleich


## nur if:

### Einfaches if

```pascal
    if x = 5 then
       Writeln('');
       Readln();
```
das "Readln();" ist notwendig, falls sich das Programm sofort schließt

<br />

### Alternativ ohne "Readln();"

```pascal
  if x = 5 then
    begin
       Writeln('ausgabe0');
       Writeln('ausgabe1');
    end;
```
"begin" und "end" geben den Bereich der if Bedingung an

<br />

## if / else if / else:

### Einfache Version

```pascal
     if x = 5
        Writeln('ausgabe0')
     else if x = 6
        Writeln('ausgabe1')
     else
         Writeln('ausgabe2');
```
wenn mit "else" gearbeitet wird, darf erst an den letzten Befehl ein Simikolon

<br />

### Ausfühliche Version

```pascal
   if x = 5 then
      begin
         Writeln('ausgabe0');
         writeln('ausgabe1');
      end
   else if x = 6 then
      begin
         Writeln('ausgabe2');
      end
   else
      begin
         Writeln('ausgabe3');
      end;
```
wenn mit "begin" und "end" gearbeiet wird, dann kommt nur an das letzte "end;" ein Simikolon <br />
ein "else" ist in diesem Konstrukt nicht von nöten

<br />

## if mit "and" / "or":
<br />

```pascal
     if (x = 5) and (x = 6) then
        begin
           Writeln(ausgabe0);
           Writeln(ausgabe1);
        end;
     else if (x >= 7) or (x < 3) then
        begin
           Writeln(ausgabe2);
        end;    
```
"and" / "or" / "xor" / "xand" funktionieren simultan zu den Logigattern




