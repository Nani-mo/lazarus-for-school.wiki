# Beispiel für eine Funktion

```pascal
program wiki_test;

procedure mache_dies;   //das ist eine Funktion
begin

   Writeln('Ausgabe 1');
   Writeln('Ausgabe 2');

end;

procedure mache_jenes;  //das ist eine Funktion
begin

   Writeln('Ausgabe 3');
   Writeln('Ausgabe 4');

end;

begin          //hier beginnt das Hauptprogramm

   mache_jenes;
   mache_dies;
  
end.
```
In Funktionen kann man mehrere Anweisung wie z.B. "Writeln" zusammenfassen und zum Schluss mehrfach ausführen. <br/>
Die Funktionen die man in dem Hauptprogramm verwendet, müssen über dem Hauptprogramm bereits zu finden sein.


### Ausgabe

```
Ausgabe3
Ausgabe4
Ausgabe1
Ausgabe2
```

# Übergabewerte

```Pascal

program wiki_test;

var x, y : Integer;

//das ist eine Funktion
procedure mache_jenes(x, y : Integer);   //<-- Übergabewerte muss man in der Funktion dklarieren
begin

   Writeln(x);
   Writeln(y);

end;

begin          //hier beginnt das Hauptprogramm

   x := 420;
   y := 69;
   mache_jenes(x, y);
   Readln();

end.


```

### Ausgabe


```
420
69
```

# Rückgabewert

```pascal

program wiki_test;

var x, y, z : Integer;

//das ist eine Funktion
function mache_jenes(x, y : Integer) : Integer;   //<-- Integer beschreibt den datentypen des Rueckgabewertes
begin

   Writeln(x);
   Writeln(y);

   z := 187;
   exit(z);  // <-- in die Klammer kommt der Rueckgabewert
end;

begin          //hier beginnt das Hauptprogramm

   x := 420;
   y := 69;
   z := mache_jenes(x, y);
   Writeln(z);
   Readln();

end.



```
### Ausgabe

```
420
69
187
```
