#  while Schleife


```pascal

x := 0;
  while x <= 10 do
  begin
    writeln(x);
    x += 1;        //addiert 1 zur variable x
  end;

```

Die while Schleife gibt die Variable x aus, solange sie kleiner als 10 ist

### Ausgabe
```
0
1
2
3
4
5
6
7
8
9
```

# for Schleife


### normale for Schleife

```pascal

for i := 0 to 7 do  // dem i muss vorher kein Wert zugewiesen werden
  begin
    writeln(i);
  end;

```


### Ausgabe

```
0
1
2
3
4
5
6
7
```

<br/>
<br/>

### umgekehrte for Schleife

```pascal

for i := 0 downto 7 do  // das 'downto' kehrt die Zahlenfolge um
  begin
    writeln(i);
  end;

```
die for Schleife kann nicht in den negativen Zahlenbereich zählen

### Ausgabe

```
7
6
5
4
3
2
1
0
```

# repeat until Schleife

```pascal

  repeat
    writeln(x);
    x += 1;
  until x = 6;

```

Die Schleigfe wird solange wiederholt, bis x den Wert 6 angenommen hat.

### Ausgabe

```
0
1
2
3
4
5
```
Die 6 ist nicht dabei, da die Schleife vorher beendet wird, bevor eine 6 geschrieben werden kann.