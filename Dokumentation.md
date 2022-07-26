# **`AvalancheLevel_Height`**
Fasst die Daten für die Lawinenlagestufe (Variable vom Typ `AvalancheLevel`) und zugehörige Höhenobergrenze (Typ `int`) in einem Typ zusammen, um Variablen vom Typ `AvalancheLevel_Height` in generischen Datentypen (v.A. `List<T>`) verwenden zu können. Enthält außerdem einen Konstruktor für die einfache Benutzung.


# **`AvalancheStatusReport`**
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


# **`AvalancheWarnSystem`**
## Konstruktoren
* `public AvalancheWarnSystem()` Standard-Konstruktor der Klasse. Erstellt neue Risiko Matrix (`RiskMatrixFromText`), erstellt neuen Lawinenlagebericht ( dessen Konstruktor `new AvalancheStatusReport()`) und neue Karte (`new Map()`) und ruft dann die Methode zum Einstellen der Warnungen auf (`ConfigurateWarnings`).  
* `public AvalancheWarnSystem(object test)` Konstruktor, der bewirkt, dass der vorimplementierte Test-Lawinenlagebericht geladen wird. Wie Standard-Konstruktor nur wird der Lawinenlagebericht mit dem Konstruktor `new AvalancheStatusReport(test)`  

## Felder
* `public event EventHandler<PositionChangedEventArgs>? OnPositionChanged` durch Positionsänderung ausgelöstes Event.  
* `public event EventHandler<RiskEventArgs>? OnRiskmid` durch erhöhte Gefahr (mitlere Stufe) ausgelöstes Event.  
* `public event EventHandler<RiskEventArgs>? OnRiskhigh` durch hohe Gefahr (höchste Stufe) ausgelöstes Event. 
* `private Logging? myLogging` Instanz der Protokollierungs- (Logging-)Klasse. Wenn nicht null, stellt es die Methoden zum Protokollieren bereit, die mit den Events verknüpft werden können.  
* `public Map thisMap` Feld enthält Instanz der `Map` Klasse mit zugrundeliegender Karte.  
* `public AvalancheStatusReport myAVSReport` Instanz der `AvalancheStatusReport` Klasse mit aktuellem Lawinenlagebericht.  
* `public RiskLevel[][] RiskMatrix` Vier kreuz Fünf Matrix (Gradient)(Lawinenlagestufe), enthält ein GefährdungsLevel (`RiskLevel`). Die Einträge für den Gradienten (erster Index) ergeben sich nach folgendem Schema: 0 entspricht <30°, 1 entspricht <35°, 2 entspricht <40°, 3 entspricht >=40°.  
* `private Position CurrentPosition` Repäsentiert die aktuelle Position des Systems. Wird das System nach der Prototypen-Phase im Feld verwended, kann dieser Wert von einem Positionssensor (GPS-Sensor) bezogen werden.

## Methoden
* `public void manipulatePosition(Position position)` Methode um die Position des Systems in dieser Prototypen-Phase zu verändern (Bewegung zu simulieren).   
* `public void EvaluatePosition()` wertet die Postition im Bezug auf die Gefährdung aus. Dazu wird die Position zwischengespeichert, sodass diese konstant ist während der Auswertung. Dann werden der Gradient, die Höhe und die Exposition der aktuellen Position aus der zugrunde-liegenden Karte bezogen und anhand der Risiko Matrix (`RiskMatrix`) ausgewertet. Ergibt sich ein erhöhtes oder gar hohes persönliches Risiko, wird das zugehörige Event ausgelöst.  
* `public void CountinuousEvaluatePosition(object? sleepTime)` führt die Positionsauswertung (`EvaluatePosition` siehe oben) laufend aus. Zwischen zwei Auswetungen wird um die möglicherweise übergebene Zeitspanne `sleepTime` oder ansonsten die vorimlementierte Zeitspanne (`const int StandardSleepTime=500`) pausiert.  
* `private void InitiateLogging()` richtet Protokollierung ein. Dazu erstellt die Methode Instanz der Loggingklasse (`myLogging` siehe oben) mit dem fest implementierten Dateipfad (`const string Logfilepath="data/LogDatei.txt"`) und verknüpft die Events mit den zugehörigen Methoden der Instanz. Wird von der Methode zum Einstellen der Warnungen (`ConfigurateWarnings()`) aufgerufen.  
* `private void ConfigurateWarnings()` Methode zum Einrichten und Einstellen der Warnungen. Wird vom Konstruktor aufgerufen. Fragt ab ob diese Selbst eingestellt oder die Standard-Werte bezogen werden sollen. Zur Wahl stehen ob eine Protokolldatei geschrieben werden soll und welche Warnungen für die beiden Gefährungsstufen (erhöhtes und hohes Risiko) ausgelöst werden sollen. Die Warn-Möglichkeiten sind Push-benachrichtigung,  Push-benachrichtigung mit Warnton oder Push-benachrichtigung mit Warnton und Blinklicht. Wird die Auswahl abgebrochen, werden ebenfalls die Standard-Werte geladen.  
* `private RiskLevel[][] RiskMatrixFromTxt(string path)` liest die unter dem übergebenen Dateipfad (`path`) liegende Datei ein und gibt eine Risiko-Matrix zurück. Wird vom Konstruktor verwendet um das Feld `RiskMatrix` zu füllen. Die Datei muss genau vier zeilen, mit je genau fünf durch Komma getrennten Werten zwischen eins und fünf enthalten.


# **`Enums`**
In den Enums stehen die Konstanten, die für den jeweiligen Werttyp relevant sind. Ihre Konstantenwerte werden von Null an hochgezählt.

* `Direction`
Die Himmelsrichtungen gehören alle zu den Directions, weshalb sie sich im Selben Enum befinden. Den vier Himmelsrichtungen wurden zur Differenzierung und damit genaueren Bestimmung der Lawinenlage Unterrichtungen zugeordnet. Diese liegen jeweils mittig zwischen den beiden äußeren Richtungen.


* `SnowProblem`
Die seperaten Schneeprobleme wurden einem Enum SnowProblem zugeordnet. Im folgenden sind die Probleme durch die Schneeformen mit Hilfe der [Wikipedia](https://de.wikipedia.org/wiki/Lawine#Entstehung) erklärt:

**Neuschnee**

Das Problem mit Neuschnee ist die Menge. Je nach Situation erhöht sich die Lawinengefahr ab 50 oder schon ab 10 cm Neuschnee.

**Triebschnee**

Triebschnee wird durch den Wind transportiert. So werden die Eiskristalle abgeschliffen und können sich nicht so gut wie bei Neuschnee verzahnen, das verringert den Zusammenhalt deutlich. Triebschnee lagert sich Aufgrund seiner Entstehung an windabgewendeten und unten an windzugewandten Hängen ab. Rinnen und Mulden sind auch gefährdet. Triebschnee bildet Schneewehen, die hart und weich sein können. Dadurch entsteht ein großes Gefahrenpotential für sogenannte Schneebrettlawinen, die auch durch Neuschnee nicht verhindert werden können

![Schneebrettlawine](https://upload.wikimedia.org/wikipedia/commons/a/ab/Schneebrett.jpg)

**Nassschnee**

Kommt es zu einem plötzlichen und starken Temperaturanstieg feuchtet der Schnee bis auf den Boden durch und die Schneekristalle verändern ihre Struktur. Dadurch steigt die Gefahr für sogenannte Nassschneelawinen. Diese bilden sich auch an Südhängen oder solchen mit nahezu rechtwinkliger Sonneneinstrahlung.

**Altschnee**

Ist die Schneeschicht schon alt, besteht sie aus verschiedenen Schneetypen, die untereinander verschiedene Festigkeiten aufweisen. Unter dem über die Zeit wachsenden Druck reicht dann ein kleines Zusatzgewicht (z.B. ein Skitourer) oder das erste Durchfeuchten der Schicht um den Altschnee als Lawine abgehen zu lassen.

**Gleitschnee**

Die durch Gleitschichten ausgelösten Schneebrettlawinen (s.o.) stellen die klassische Gefahr für Skifahrende dar. Eine Gleitschicht entsteht durch den [Nigg-Effekt](https://de.wikipedia.org/wiki/Nigg-Effekt). Demnach bildet sich auf der Schneeoberfläche Reif und die darurch entstehende Gefahrenlage ist schwer einzusehen. Diese Form tritt häufig zu Beginn und am Ende des Winters auf. Ein anderer Grund für Gleitschneelawinen ist glatter Untergrund wie z.B. Grashänge.

* `AvalancheLevel`
In diesem Enum stehen die fünf [europäischen Gefahrenstufen](https://de.wikipedia.org/wiki/Europ%C3%A4ische_Gefahrenskala_f%C3%BCr_Lawinen). Die Skala existiert seit 1933 und richtet sich hauptsächlich an Wintersportler ausherhalb der Pisten.



* `Risklevel`
Hier sind die verschiedenen Risiken für Skitourende aufgelistet.




# **`Logging`**
Hier werden die Daten für den späteren Abruf in einer Protokoll-Datei gespeichert. Die Methoden der Klasse sind zum aktuellen Zeitpunkt keine `static` Methoden. Zur Verwendung muss daher ein Objekt dieser Klasse instanziert werden. Damit wird sichergestellt, dass durch den Konstruktor ein Dateipfad in der Variable `Filepath` abgelegt wird. Events können daher ebenfalls nur über Verweise auf ein Objekt der Klasse mit den Methoden verknüpft werden.
## Konstruktor
* `public Logging(string filepath)` - Konstruktor der Klasse, notwendig bevor Methoden ausgeführt werden können, da filepath gefüllt sein muss.
## Felder
* `private string? Filepath` ist der Dateipfad unter der die Log-datei geschrieben wird.
## Methoden
* `public void LogPosition(object? caller, PositionChangedEventArgs args)` schreibt die Position mit Länge, Breite und aktueller Zeit in die Datei unter `filepath`, wird durch zugehöriges Event OnPositionChanged ausgelöst, wenn verknüpft. Gibt eine Warnung wenn das nicht möglich ist.  
* `public void LogWarning(object? caller,RiskEventArgs args)` schreibt die gesendeten Lawinenwarnungen in die Dateiunter `filepath`. Gibt eine Warnung wenn das nicht möglich ist.


# **`Map`**
## Konstruktor
* `public Map()`
liest die Karte aus dem direkt im Konstruktor gespeicherten Pfad `const string fileaddress="data/map.txt"` ein und füllt die Felder der Klasse. Mehr im Abschnitt "Zu-Grunde-liegende Karte"
## Felder
* `private const float Grid=250.0f` Gitter in m  
* `private Position NWReference` Referenz Punkt am Nord-West Ende der Karte  
* `private Position SEReference` Referenzpunkt gegenüber  
* `private string UTMZoneReference` UTM Zonen Referenz, nicht benötigt im Weiteren  
* `private double[][] MapData` Höhenrasterdaten
## Methoden
* `public bool PositionOnMap(Position position)` gibt true zurück, wenn die übergebene Position sich auf der Karte befindet  
* `public int getGradient(Position position)` Berechnet den Gradienten an der Stelle der übergebenen Position auf Grundlage der Karte (`MapData`), prüft vorher `PositionOnMap`  
* `public Direction? getDirection(Position position)` Berechnet die Exposition/Himmelsrichtung an der übergebenen Position, prüft vorher `PositionOnMap`  
* `public int getHeightAboveSL(Position position)` Berechnet die Höhe über NN an der übergebenen Position auf Basis von bilinearer Interpolation, prüft vorher `PositionOnMap`  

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


# **`Position`**
Feld, dass die Werte für geographische Länge (longitude, x-Wert, Rechtswert, Ost-West, ...) und Breite (latitude, y-Wert, Hochwert, Nord-Süd,  ...) zur Verwendung in generischen Datentypen in einer Variable zusammenfasst. Enthält für einfache Benutzung Konstruktor und ToString() Methode für die unkomplizierte Ausgabe.
## Konstruktoren
* `public Position(int x, int y)`
## Methoden
* `public override string ToString()` gibt String mit der Position in der Form "O"(x-Wert)"N"(y-Wert) zurück .


# **`PositionChangedEventArgs`**
Von `EventArgs` abgeleitete Klasse, die die wichtigsten Informationen Zeit und Position enthält. Enthält Konstruktor der Signatur `public PositionChangedEventArgs(Position position, DateTime time)`. Ein Objekt dieser Klasse wird, wenn das zugehörige Event ausgelöst wird, als Argument an die passnede Logging Funktion weitergegeben.


# **`RiskEventArgs`**
Von `EventArgs` abgeleitete Klasse, die die aktuelle Position, Zeit, eine Liste der Schneeprobleme und das persönliche Gefährdungslevel enthält. Die Klasse besitzt einen  Konstruktor der Signatur `public RiskEventArgs(Position position, DateTime time, RiskLevel riskLevel, List<SnowProblem> snowProblems)`. Ein Objekt dieser Klasse wird, wenn das zugehörige Event ausgelöst wird, als Argument an die passende Warnfunktion weitergegeben.


# **`Warnings`**
Hier sind die verschiedenen Warnungen an die Skitourenden als statische Methoden implementiert. Werden durch das `Event` `OnRisk` ausgelöst, wenn verknüpft.
## Methoden
* `public static void PushMessage(object? caller,RiskEventArgs args)` liefert eine Nachricht an die Console gefüllt mit dem Wortlaut der Warnung, der aktuellen Zeit und Position sowie der Risikostufe für Lawinenabgang und dem zugehörigen Schneeproblem.  
* `public static void Sound(object? caller,RiskEventArgs args)` löst einen Piepton aus.
Eine Nachricht mit Ton und Text wäre folglich eine Kombination aus beidem.  
* `public static void MessagewithFlashingLight(object? caller,RiskEventArgs args)` gibt eine Blinknachricht. Sie leuchtet fünf Mal abwechselnd rot (Intervall von 100ms) und schwarz (Intervall von 50ms). Ruft anschließend eine `PushMessage` auf.


# **`WorkingPosition`**
Enthält Feld der Klasse bzw `struct` `Position` und eine einen `int` Wert `time`, der repräsentiert, wie lange diese Position unverändert (Nutzer und System an dieser Stelle) bleibt. Von `SimulationSystem` genutzt um Route (`Queue` aus `WorkingPosition`s) zu speichern und zu verabeiten. Enthält Konstruktor der Signatur `public WorkingPosition(int time, int x, int y)`