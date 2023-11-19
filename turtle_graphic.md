# Basic Funktionen der Blockgrafik

`start_grafik(Name der Zeichnung, X-Koordinate, Y-Koordinate, Start-Richtung);` <br/>
Funktion, die letztlich im Hauptprogramm steckt. Start Richtung kann "oben", "unten", "rechts", "links" oder für den ganz verrückten Spaß "null" sein. Bei "null" wird eine Zufallsrichtung ausgewählt. Die Koordinaten reichen bei X von 1-80 und bei Y von 1-50. 
<br/><br/><br/>
 



`drehe_links;` Funktion für die Drehung des Pfeiles nach links. <br/><br/>
`schritt_vor;` Funktion für die Vorwärtsbewegung um ein Kästchen in die momentan ausgelegte Richtung. <br/><br/>
`zeichne(farbe);` Funktion um das Kästchen auf dem man sich befinden einzufärben. Mögliche Farben sind hierbei: "**rot**", "**gelb**", "**gruen**", "**blau**", "**weiss**", "**schwarz**", "**tuerkis**", "**magenta**", "**orange**" und dann noch Pseudofarben wie "**hintergrund**" und "**Rand**". <br/><br/>
`Zufall(Untergrenze, Obergrenze);`Diese Funktion kann dir in einem angegebenen Bereich eine Zufallszahl herausgeben.

# Standard Variablen

`farbe_vorn`       <-------  vor dem Pfeil

`farbe_rechts`     <-------  rechts vom Pfeil

`farebe_links`     <-------  links vom Pfeil

`platzfarbe`       <-------  unter dem Pfeil

In den Variablen ist die Farbe gespeichert, welche links, rechts, vor und unter dem Pfeil ist.<br/>
Wenn der Pfeil vor dem Rand steht, ist in `farbe_vorn` der Wert: `Rand` gesepeichert.<br/>
mögliche Ausgaben: ( `rand`, `[alle Farben ohne '']` )<br/>
Farben haben den Tatentyp `Tfarbe`

`Blickrichtung`   <------- 






