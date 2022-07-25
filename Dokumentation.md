# **`AvalancheLevel_Height` Doku**
Fasst die Daten für die Lawinenlagestufe (Variable vom Typ `AvalancheLevel`) und zugehörige Höhenobergrenze (Typ `int`) in einem Typ zusammen, um Variablen vom Typ `AvalancheLevel_Height` in generischen Datentypen (v.A. `List<T>`) verwenden zu können. Enthält außerdem einen Konstruktor für die einfache Benutzung.


# **`AvalancheStatusReport` Doku**
## Konstruktoren
* `public AvalancheStatusReport()` Füllt den Lawinenlagebericht durch die manuelle Eingabe der Daten durch den Nutzenden. Fragt als erstes nach der Existenz von Unterteilung(en) in höhenabhängige Gefahrenstufen. Danach wird für diese Stufen die Gefahrenstufe und die Höhenobergrenze, bis zu der diese gilt, eingelesen. Die Daten werden gespeichert und für die nächsten Höhenstufen überprüft. Abschließend erfolgt das Einlesen der Schneeprobleme, für jede Himmelsrichtung.
* `public AvalancheStatusReport(object test)` Füllung mit beispielhaftem Lawinenlagebericht (Lawinenlagebericht, der im Wiki unter Entwurf/Umsetzung zu finden ist)

## Felder
* `private List<AvalancheLevel_Height> AvalancheLevel_ac2Height` Liste aus höhenabhängigen Lawinenlagestufen (siehe `AvalancheLevel_Height`) - enthält damit den Kerninhalt eines Lawinenlageberichts. Die Obergrenze des letzten Eintrags (oberste Stufe) ist immer 9000(m) da es keine höheren Berge gibt.
* `private Dictionary<Direction, List<SnowProblem>> SnowProblem_Direction` Feld, das für jede Himmelsrichtung eine Liste, der dort auftretenden Schneeprobleme enthält. (siehe `SnowProblem`)

## Methoden
* `public void printReport()` gibt den kompletten Lawinenlagebericht an die Konsole aus.
* `public void printReport(string filepath)` schreibt den Lawinenlagebericht in die Protokoll Datei unter dem Dateipfad (`filepath`).
* `public AvalancheLevel getAvalancheLevel_Height(int height)` gibt die Lagestufe wieder, die in der übergebenen Höhe vorherscht. Prüft dafür in welcher höhenabhängigen Lawinenwarnstufe aus `AvalancheLevel_ac2Height` man sich aktuell befindet. Beschränkung auf 9000m (siehe oben)
* `public List<SnowProblem> getSnowProblem_Direction(Direction direction)` gibt Liste der in der übergeben Richtung vorherschenden Schneeprobleme wieder (kann auch leer sein). Durch Auswahl und Rückgabe des passenden Eintrags aus `SnowProblem_Direction` 


# **`Enums` Doku**
In den Enums stehen die Konstanten, die für den jeweiligen Werttyp relevant sind. Ihre Konstantenwerte werden von Null an hochgezählt.

* `Direction`
Die Himmelsrichtungen gehören alle zu den Directions, weshalb sie sich im Selben Enum befinden. Den vier Himmelsrichtungen wurden zur Differenzierung und damit genaueren Bestimmung der Lawinenlage Unterrichtungen zugeordnet. Diese liegen jeweils mittig zwischen den beiden äußeren Richtungen.

`enum Direction
{
    N,NO,O,SO,S,SW,W,NW
}`

* `SnowProblem`
Die seperaten Schneeprobleme wurden einem Enum SnowProblem zugeordnet. Im folgenden sind die Probleme durch die Schneeformen mit Hilfe der [Wikipedia](https://de.wikipedia.org/wiki/Lawine#Entstehung) erklärt.

`enum SnowProblem
{
    Neuschnee, Triebschnee, Nassschnee, Altschnee, Gleitschnee
}`

### Neuschnee
Das Problem mit Neuschnee ist die Menge. Je nach Situation erhöht sich die Lawinengefahr ab 50 oder schon ab 10 cm Neuschnee.

### Triebschnee
Triebschnee wird durch den Wind transportiert. So werden die Eiskristalle abgeschliffen und können sich nicht so gut wie bei Neuschnee verzahnen, das verringert den Zusammenhalt deutlich. Triebschnee lagert sich Aufgrund seiner Entstehung an windabgewendeten und unten an windzugewandten Hängen ab. Rinnen und Mulden sind auch gefährdet. Triebschnee bildet Schneewehen, die hart und weich sein können. Dadurch entsteht ein großes Gefahrenpotential für sogenannte Schneebrettlawinen, die auch durch Neuschnee nicht verhindert werden können
![Schneebrettlawine](https://upload.wikimedia.org/wikipedia/commons/a/ab/Schneebrett.jpg)

### Nassschnee
Kommt es zu einem plötzlichen und starken Temperaturanstieg feuchtet der Schnee bis auf den Boden durch und die Schneekristalle verändern ihre Struktur. Dadurch steigt die Gefahr für sogenannte Nassschneelawinen. Diese bilden sich auch an Südhängen oder solchen mit nahezu rechtwinkliger Sonneneinstrahlung.

### Altschnee
Ist die Schneeschicht schon alt, besteht sie aus verschiedenen Schneetypen, die untereinander verschiedene Festigkeiten aufweisen. Unter dem über die Zeit wachsenden Druck reicht dann ein kleines Zusatzgewicht (z.B. ein Skitourer) oder das erste Durchfeuchten der Schicht um den Altschnee als Lawine abgehen zu lassen.

### Gleitschnee
Die durch Gleitschichten ausgelösten Schneebrettlawinen (s.o.) stellen die klassische Gefahr für Skifahrende dar. Eine Gleitschicht entsteht durch den [Nigg-Effekt](https://de.wikipedia.org/wiki/Nigg-Effekt). Demnach bildet sich auf der Schneeoberfläche Reif und die darurch entstehende Gefahrenlage ist schwer einzusehen. Diese Form tritt häufig zu Beginn und am Ende des Winters auf. Ein anderer Grund für Gleitschneelawinen ist glatter Untergrund wie z.B. Grashänge.

* `AvalancheLevel`
In diesem Enum stehen die fünf [europäischen Gefahrenstufen](https://de.wikipedia.org/wiki/Europ%C3%A4ische_Gefahrenskala_f%C3%BCr_Lawinen). Die Skala existiert seit 1933 und richtet sich hauptsächlich an Wintersportler ausherhalb der Pisten.

`enum AvalancheLevel
{
    gering, mäßig, erheblich, groß, sehr_groß
}`

* `Risklevel`
Hier sind die verschiedenen Risiken für Skitourende aufgelistet.

`enum RiskLevel
{
    niedrig,mittel,hoch
}`


# **`Logging` Doku**
Hier werden die Daten für den späteren Abruf in einer Datei gespeichert.
## Konstruktor
* `public Logging(string filepath)` - Konstruktor der Klasse, notwendig bevor Methoden ausgeführt werden können, da filepath gefüllt sein muss.
## Felder
* `private static string? Filepath` ist der Dateipfad unter der die Log-datei geschrieben wird.
## Methoden
* `public static void LogPosition(object? caller, PositionChangedEventArgs args)` schreibt die Position mit Länge, Breite und aktueller Zeit in die Datei unter `filepath`, wird durch zugehöriges Event OnPositionChanged ausgelöst, wenn verknüpft. Gibt eine Warnung wenn das nicht möglich ist.  
* `public static void LogWarning(object? caller,RiskEventArgs args)` schreibt die gesendeten Lawinenwarnungen in die Dateiunter `filepath`. Gibt eine Warnung wenn das nicht möglich ist.


# **`Map` Klasse Doku**
## Konstruktor
* `public Map()`
liest die Karte aus dem direkt im Konstruktor gespeicherten Pfad `const string fileaddress="data/map.txt"` ein und füllt die Felder der Klasse. Mehr im Abschnitt "Zu-Grunde-liegende Karte"
## Felder
* `private const float Grid=250.0f;` //Gitter in m  
* `private Position NWReference;` //Referenz Punkt am Nord-West Ende der Karte  
* `private Position SEReference;` //Referenzpunkt gegenüber  
* `private string UTMZoneReference;` //UTM Zonen Referenz, nicht benötigt im Weiteren  
* `private double[][] MapData;` //Höhenrasterdaten
## Methoden
* `public bool PositionOnMap(Position position)` //gibt true zurück, wenn die übergebene Position sich auf der Karte befindet  
* `public int getGradient(Position position)` //Berechnet den Gradienten an der Stelle der übergebenen Position auf Grundlage der Karte (`MapData`), prüft vorher `PositionOnMap`  
* `public Direction? getDirection(Position position)` //Berechnet die Exposition/Himmelsrichtung an der übergebenen Position, prüft vorher `PositionOnMap`  
* `public int getHeightAboveSL(Position position)` //Berechnet die Höhe über NN an der übergebenen Position auf Basis von bilinearer Interpolation, prüft vorher `PositionOnMap`  

## Zu-Grunde-liegende Karte
Die Karte wird durch den Konstruktor unter dem Pfad `data/map.txt` geladen. Sie stellt ein Array dar, was aus der Textdatei geladen wird. Die Textdatei muss daher einem strengen Aufbau folgen, um vom Programm akzeptiert zu werden:

### Aufbau
1. Nord-West-Referenz (nord-westlichster Punkt) der Karte, entspricht den Koordinaten des ersten Eintrages in der Liste der Höhenwerte: `Schlüsselwort North-West-Reference:` Leerzeichen `Kartenausschnitt` Leerzeichen `Längenwert(x)` Leerzeichen `Breitenwert(y)`  
2. mit Komma getrennt die Dimensionen (Anzahl der Einträge) `xdim,ydim`    
3. Spalten-(y) und Zeilenweise getrennt die `Höhenwerte(z)` durch Tabstopps `\t` getrennt (Zeilen=x-Richtung, ein y-Wert)  

#### Beispiel:  
`North-West-Reference: 32T 649740 5253860`  
`49,49`  
`0.0333564014835872\t0.0632480721672403 ...`  
`...`  

### Karten-Daten
Die zur Zeit zu Grunde liegenden Daten sind künstlich erzeugt und entsprechen keinen realen Bergen.
Es sind die die Beträge der Werte folgender, auch als Peaks-function bekannten Funktion:  
z =  3*(1-x)^2*exp(-(x^2) - (y+1)^2) - 10*(x/5 - x^3 - y^5)*exp(-x^2-y^2) - 1/3*exp(-(x+1)^2 - y^2)
![Softwareentwicklung_map](https://user-images.githubusercontent.com/102985804/179988180-dade45e4-84e5-4c11-8e81-e761cbe5bfa9.jpg)


# **`Warnings` Doku**
Hier sind die verschiedenen Warnungen an die Skitourenden programiert. Werden durch das `Event` `OnRisk` ausgelöst, wenn verknüpft.
## Methoden
* `public static void PushMessage(object? caller,RiskEventArgs args)` liefert eine Nachricht an die Console gefüllt mit dem Wortlaut der Warnung, der aktuellen Zeit und Position sowie der Risikostufe für Lawinenabgang und dem zugehörigen Schneeproblem.  
* `public static void Sound(object? caller,RiskEventArgs args)` löst einen Piepton aus.
Eine Nachricht mit Ton und Text wäre folglich eine Kombination aus beidem.  
* `public static void MessagewithFlashingLight(object? caller,RiskEventArgs args)` gibt eine Blinknachricht. Sie leuchtet fünf Mal abwechselnd rot (Intervall von 100ms) und schwarz (Intervall von 50ms). Ruft anschließend eine `PushMessage` auf.
