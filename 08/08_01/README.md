# 08_01

## Klassen

![Klassendiagram](svg/Overview.svg)

### Smartphone

- Constructors
    - De standaard waarde voor de lengte- en breedtegraad zijn 0
    - De standaard waarde voor het volume is 5
- Methode `VerhoogVolume()` verhoogt het volume met 1 indien het volume nog niet reeds 10 is. De returnwaarde zal true zijn indien het gelukt is het volume te verhogen. Anders wordt een false teruggegeven.
- Methode `VerlaagVolume()` verlaagt het volume met 1 indien het volume nog niet reeds 0 is. De returnwaarde zal true zijn indien het gelukt is het volume te verlagen. Anders wordt een false teruggegeven.
- Methode `BepaalHuidigeLocatie()` zal de waardes van `HuidigeLengtegraad` en `HuidigeBreedtegraad` aanpassen aan de hand van de meegegeven parameters
- Methode `BepaalLocatieBestemming()` zal de waardes van `LengtegraadBestemming` en `BreedtegraadBestemming` aanpassen aan de hand van de meegegeven parameters
- Methode `BerekenRoute()` zal een true of false teruggeven afhankelijk of alle 4 de benodigde graden ingevuld zijn

## Consoleapplicatie

Start de applicatie vanuit de map van deze oefening met `dotnet run --project consoleapp`.

Het menu laat je de huidige locatie en bestemming instellen, een route berekenen en het volume verhogen of verlagen. De smartphone start met volume 5. Elke druk op volume omhoog of omlaag verandert het volume met één stap. Het volume blijft tussen 0 en 10.

Coördinaten voer je in als lengtegraad en daarna breedtegraad. Gebruik een komma voor decimalen. In de huidige `Smartphone`-implementatie betekent coördinaat `0` dat een waarde nog niet is ingevuld; een route wordt dus alleen berekend als alle vier coördinaten niet nul zijn.

### Voorbeeld 1: route berekenen

Zonder locaties kan de route niet berekend worden. Nadat de huidige locatie en bestemming zijn ingevoerd, lukt dit wel.

```text
Smartphonebeheer

Volume: 5/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 3
Route kan niet berekend worden. Vul eerst beide locaties in en gebruik geen 0 als coördinaat.
...
Maak je keuze: 1
Geef de lengtegraad van de huidige locatie: 4,35
Geef de breedtegraad van de huidige locatie: 50,85
Huidige locatie ingesteld.
...
Maak je keuze: 2
Geef de lengtegraad van de bestemming: 4,40
Geef de breedtegraad van de bestemming: 51,00
Bestemming ingesteld.
...
Maak je keuze: 3
Route kan berekend worden.
...
Maak je keuze: 0
Applicatie afgesloten.
```

### Voorbeeld 2: volume aanpassen

Het volume start op 5. Een extra verhoging bij 10 of verlaging bij 0 verandert het volume niet en geeft `false` terug.

```text
Volume: 5/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 4
Volume verhoogd naar 6.
...
Volume: 6/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 5.
```

## Fuzz Test Cases

Below are the automatically generated input/output expectations.

---

### Case 1

**Complete console output:**

```
Smartphonebeheer

Volume: 5/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: ongeldig
Ongeldige keuze. Probeer opnieuw.
Maak je keuze: 3
Route kan niet berekend worden. Vul eerst beide locaties in en gebruik geen 0 als coÃ¶rdinaat.

Volume: 5/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 1
Geef de lengtegraad van de huidige locatie: 0
Geef de breedtegraad van de huidige locatie: ongeldig
Ongeldige coÃ¶rdinaat. Geef een getal in.
Geef de breedtegraad van de huidige locatie: 50,85
Huidige locatie ingesteld.

Volume: 5/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 2
Geef de lengtegraad van de bestemming: 4,40
Geef de breedtegraad van de bestemming: 40,75
Bestemming ingesteld.

Volume: 5/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 3
Route kan niet berekend worden. Vul eerst beide locaties in en gebruik geen 0 als coÃ¶rdinaat.

Volume: 5/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 1
Geef de lengtegraad van de huidige locatie: -73,98
Geef de breedtegraad van de huidige locatie: 50,85
Huidige locatie ingesteld.

Volume: 5/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 3
Route kan berekend worden.

Volume: 5/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 4
Volume verhoogd naar 6.

Volume: 6/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 4
Volume verhoogd naar 7.

Volume: 7/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 4
Volume verhoogd naar 8.

Volume: 8/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 4
Volume verhoogd naar 9.

Volume: 9/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 4
Volume verhoogd naar 10.

Volume: 10/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 4
Volume is al maximaal (10).

Volume: 10/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 9.

Volume: 9/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 8.

Volume: 8/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 7.

Volume: 7/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 6.

Volume: 6/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 5.

Volume: 5/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 4.

Volume: 4/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 3.

Volume: 3/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 2.

Volume: 2/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 1.

Volume: 1/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 0.

Volume: 0/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume is al minimaal (0).

Volume: 0/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 0
Applicatie afgesloten.
```

**Input:**

```
ongeldig
3
1
0
ongeldig
50,85
2
4,40
40,75
3
1
-73,98
50,85
3
4
4
4
4
4
4
5
5
5
5
5
5
5
5
5
5
5
0
```

**Expected Output:**

```
Smartphonebeheer
Volume: 5/10
0. Stoppen
Ongeldige keuze. Probeer opnieuw.
Route kan niet berekend worden. Vul eerst beide locaties in en gebruik geen 0 als coÃ¶rdinaat.
Volume: 5/10
0. Stoppen
Ongeldige coÃ¶rdinaat. Geef een getal in.
Huidige locatie ingesteld.
Volume: 5/10
0. Stoppen
Bestemming ingesteld.
Volume: 5/10
0. Stoppen
Route kan niet berekend worden. Vul eerst beide locaties in en gebruik geen 0 als coÃ¶rdinaat.
Volume: 5/10
0. Stoppen
Huidige locatie ingesteld.
Volume: 5/10
0. Stoppen
Route kan berekend worden.
Volume: 5/10
0. Stoppen
Volume verhoogd naar 6.
Volume: 6/10
0. Stoppen
Volume verhoogd naar 7.
Volume: 7/10
0. Stoppen
Volume verhoogd naar 8.
Volume: 8/10
0. Stoppen
Volume verhoogd naar 9.
Volume: 9/10
0. Stoppen
Volume verhoogd naar 10.
Volume: 10/10
0. Stoppen
Volume is al maximaal (10).
Volume: 10/10
0. Stoppen
Volume verlaagd naar 9.
Volume: 9/10
0. Stoppen
Volume verlaagd naar 8.
Volume: 8/10
0. Stoppen
Volume verlaagd naar 7.
Volume: 7/10
0. Stoppen
Volume verlaagd naar 6.
Volume: 6/10
0. Stoppen
Volume verlaagd naar 5.
Volume: 5/10
0. Stoppen
Volume verlaagd naar 4.
Volume: 4/10
0. Stoppen
Volume verlaagd naar 3.
Volume: 3/10
0. Stoppen
Volume verlaagd naar 2.
Volume: 2/10
0. Stoppen
Volume verlaagd naar 1.
Volume: 1/10
0. Stoppen
Volume verlaagd naar 0.
Volume: 0/10
0. Stoppen
Volume is al minimaal (0).
Volume: 0/10
0. Stoppen
Applicatie afgesloten.
```

---

### Case 2

**Complete console output:**

```
Smartphonebeheer

Volume: 5/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 3
Route kan niet berekend worden. Vul eerst beide locaties in en gebruik geen 0 als coÃ¶rdinaat.

Volume: 5/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 1
Geef de lengtegraad van de huidige locatie: 0
Geef de breedtegraad van de huidige locatie: 40,71
Huidige locatie ingesteld.

Volume: 5/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 2
Geef de lengtegraad van de bestemming: -74,00
Geef de breedtegraad van de bestemming: 51,00
Bestemming ingesteld.

Volume: 5/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 3
Route kan niet berekend worden. Vul eerst beide locaties in en gebruik geen 0 als coÃ¶rdinaat.

Volume: 5/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 1
Geef de lengtegraad van de huidige locatie: -73,98
Geef de breedtegraad van de huidige locatie: 50,85
Huidige locatie ingesteld.

Volume: 5/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 3
Route kan berekend worden.

Volume: 5/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 4
Volume verhoogd naar 6.

Volume: 6/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 4
Volume verhoogd naar 7.

Volume: 7/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 4
Volume verhoogd naar 8.

Volume: 8/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 4
Volume verhoogd naar 9.

Volume: 9/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 4
Volume verhoogd naar 10.

Volume: 10/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 4
Volume is al maximaal (10).

Volume: 10/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 9.

Volume: 9/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 8.

Volume: 8/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 7.

Volume: 7/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 6.

Volume: 6/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 5.

Volume: 5/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 4.

Volume: 4/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 3.

Volume: 3/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 2.

Volume: 2/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 1.

Volume: 1/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 0.

Volume: 0/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume is al minimaal (0).

Volume: 0/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 0
Applicatie afgesloten.
```

**Input:**

```
3
1
0
40,71
2
-74,00
51,00
3
1
-73,98
50,85
3
4
4
4
4
4
4
5
5
5
5
5
5
5
5
5
5
5
0
```

**Expected Output:**

```
Smartphonebeheer
Volume: 5/10
0. Stoppen
Route kan niet berekend worden. Vul eerst beide locaties in en gebruik geen 0 als coÃ¶rdinaat.
Volume: 5/10
0. Stoppen
Huidige locatie ingesteld.
Volume: 5/10
0. Stoppen
Bestemming ingesteld.
Volume: 5/10
0. Stoppen
Route kan niet berekend worden. Vul eerst beide locaties in en gebruik geen 0 als coÃ¶rdinaat.
Volume: 5/10
0. Stoppen
Huidige locatie ingesteld.
Volume: 5/10
0. Stoppen
Route kan berekend worden.
Volume: 5/10
0. Stoppen
Volume verhoogd naar 6.
Volume: 6/10
0. Stoppen
Volume verhoogd naar 7.
Volume: 7/10
0. Stoppen
Volume verhoogd naar 8.
Volume: 8/10
0. Stoppen
Volume verhoogd naar 9.
Volume: 9/10
0. Stoppen
Volume verhoogd naar 10.
Volume: 10/10
0. Stoppen
Volume is al maximaal (10).
Volume: 10/10
0. Stoppen
Volume verlaagd naar 9.
Volume: 9/10
0. Stoppen
Volume verlaagd naar 8.
Volume: 8/10
0. Stoppen
Volume verlaagd naar 7.
Volume: 7/10
0. Stoppen
Volume verlaagd naar 6.
Volume: 6/10
0. Stoppen
Volume verlaagd naar 5.
Volume: 5/10
0. Stoppen
Volume verlaagd naar 4.
Volume: 4/10
0. Stoppen
Volume verlaagd naar 3.
Volume: 3/10
0. Stoppen
Volume verlaagd naar 2.
Volume: 2/10
0. Stoppen
Volume verlaagd naar 1.
Volume: 1/10
0. Stoppen
Volume verlaagd naar 0.
Volume: 0/10
0. Stoppen
Volume is al minimaal (0).
Volume: 0/10
0. Stoppen
Applicatie afgesloten.
```

---

### Case 3

**Complete console output:**

```
Smartphonebeheer

Volume: 5/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 3
Route kan niet berekend worden. Vul eerst beide locaties in en gebruik geen 0 als coÃ¶rdinaat.

Volume: 5/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 1
Geef de lengtegraad van de huidige locatie: 0
Geef de breedtegraad van de huidige locatie: ongeldig
Ongeldige coÃ¶rdinaat. Geef een getal in.
Geef de breedtegraad van de huidige locatie: 40,71
Huidige locatie ingesteld.

Volume: 5/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 2
Geef de lengtegraad van de bestemming: -74,00
Geef de breedtegraad van de bestemming: ongeldig
Ongeldige coÃ¶rdinaat. Geef een getal in.
Geef de breedtegraad van de bestemming: 40,75
Bestemming ingesteld.

Volume: 5/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 3
Route kan niet berekend worden. Vul eerst beide locaties in en gebruik geen 0 als coÃ¶rdinaat.

Volume: 5/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 1
Geef de lengtegraad van de huidige locatie: -73,98
Geef de breedtegraad van de huidige locatie: 50,85
Huidige locatie ingesteld.

Volume: 5/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 3
Route kan berekend worden.

Volume: 5/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 4
Volume verhoogd naar 6.

Volume: 6/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 4
Volume verhoogd naar 7.

Volume: 7/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 4
Volume verhoogd naar 8.

Volume: 8/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 4
Volume verhoogd naar 9.

Volume: 9/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 4
Volume verhoogd naar 10.

Volume: 10/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 4
Volume is al maximaal (10).

Volume: 10/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 9.

Volume: 9/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 8.

Volume: 8/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 7.

Volume: 7/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 6.

Volume: 6/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 5.

Volume: 5/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 4.

Volume: 4/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 3.

Volume: 3/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 2.

Volume: 2/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 1.

Volume: 1/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 0.

Volume: 0/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume is al minimaal (0).

Volume: 0/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 0
Applicatie afgesloten.
```

**Input:**

```
3
1
0
ongeldig
40,71
2
-74,00
ongeldig
40,75
3
1
-73,98
50,85
3
4
4
4
4
4
4
5
5
5
5
5
5
5
5
5
5
5
0
```

**Expected Output:**

```
Smartphonebeheer
Volume: 5/10
0. Stoppen
Route kan niet berekend worden. Vul eerst beide locaties in en gebruik geen 0 als coÃ¶rdinaat.
Volume: 5/10
0. Stoppen
Ongeldige coÃ¶rdinaat. Geef een getal in.
Huidige locatie ingesteld.
Volume: 5/10
0. Stoppen
Ongeldige coÃ¶rdinaat. Geef een getal in.
Bestemming ingesteld.
Volume: 5/10
0. Stoppen
Route kan niet berekend worden. Vul eerst beide locaties in en gebruik geen 0 als coÃ¶rdinaat.
Volume: 5/10
0. Stoppen
Huidige locatie ingesteld.
Volume: 5/10
0. Stoppen
Route kan berekend worden.
Volume: 5/10
0. Stoppen
Volume verhoogd naar 6.
Volume: 6/10
0. Stoppen
Volume verhoogd naar 7.
Volume: 7/10
0. Stoppen
Volume verhoogd naar 8.
Volume: 8/10
0. Stoppen
Volume verhoogd naar 9.
Volume: 9/10
0. Stoppen
Volume verhoogd naar 10.
Volume: 10/10
0. Stoppen
Volume is al maximaal (10).
Volume: 10/10
0. Stoppen
Volume verlaagd naar 9.
Volume: 9/10
0. Stoppen
Volume verlaagd naar 8.
Volume: 8/10
0. Stoppen
Volume verlaagd naar 7.
Volume: 7/10
0. Stoppen
Volume verlaagd naar 6.
Volume: 6/10
0. Stoppen
Volume verlaagd naar 5.
Volume: 5/10
0. Stoppen
Volume verlaagd naar 4.
Volume: 4/10
0. Stoppen
Volume verlaagd naar 3.
Volume: 3/10
0. Stoppen
Volume verlaagd naar 2.
Volume: 2/10
0. Stoppen
Volume verlaagd naar 1.
Volume: 1/10
0. Stoppen
Volume verlaagd naar 0.
Volume: 0/10
0. Stoppen
Volume is al minimaal (0).
Volume: 0/10
0. Stoppen
Applicatie afgesloten.
```

---

### Case 4

**Complete console output:**

```
Smartphonebeheer

Volume: 5/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 3
Route kan niet berekend worden. Vul eerst beide locaties in en gebruik geen 0 als coÃ¶rdinaat.

Volume: 5/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 1
Geef de lengtegraad van de huidige locatie: 0
Geef de breedtegraad van de huidige locatie: 50,85
Huidige locatie ingesteld.

Volume: 5/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 2
Geef de lengtegraad van de bestemming: 4,40
Geef de breedtegraad van de bestemming: 51,00
Bestemming ingesteld.

Volume: 5/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 3
Route kan niet berekend worden. Vul eerst beide locaties in en gebruik geen 0 als coÃ¶rdinaat.

Volume: 5/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 1
Geef de lengtegraad van de huidige locatie: ongeldig
Ongeldige coÃ¶rdinaat. Geef een getal in.
Geef de lengtegraad van de huidige locatie: -73,98
Geef de breedtegraad van de huidige locatie: 50,85
Huidige locatie ingesteld.

Volume: 5/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 3
Route kan berekend worden.

Volume: 5/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 4
Volume verhoogd naar 6.

Volume: 6/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 4
Volume verhoogd naar 7.

Volume: 7/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 4
Volume verhoogd naar 8.

Volume: 8/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 4
Volume verhoogd naar 9.

Volume: 9/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 4
Volume verhoogd naar 10.

Volume: 10/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 4
Volume is al maximaal (10).

Volume: 10/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 9.

Volume: 9/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 8.

Volume: 8/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 7.

Volume: 7/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 6.

Volume: 6/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 5.

Volume: 5/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 4.

Volume: 4/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 3.

Volume: 3/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 2.

Volume: 2/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 1.

Volume: 1/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume verlaagd naar 0.

Volume: 0/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 5
Volume is al minimaal (0).

Volume: 0/10
Kies een bewerking:
1. Huidige locatie instellen
2. Bestemming instellen
3. Route berekenen
4. Volume verhogen
5. Volume verlagen
0. Stoppen
Maak je keuze: 0
Applicatie afgesloten.
```

**Input:**

```
3
1
0
50,85
2
4,40
51,00
3
1
ongeldig
-73,98
50,85
3
4
4
4
4
4
4
5
5
5
5
5
5
5
5
5
5
5
0
```

**Expected Output:**

```
Smartphonebeheer
Volume: 5/10
0. Stoppen
Route kan niet berekend worden. Vul eerst beide locaties in en gebruik geen 0 als coÃ¶rdinaat.
Volume: 5/10
0. Stoppen
Huidige locatie ingesteld.
Volume: 5/10
0. Stoppen
Bestemming ingesteld.
Volume: 5/10
0. Stoppen
Route kan niet berekend worden. Vul eerst beide locaties in en gebruik geen 0 als coÃ¶rdinaat.
Volume: 5/10
0. Stoppen
Ongeldige coÃ¶rdinaat. Geef een getal in.
Huidige locatie ingesteld.
Volume: 5/10
0. Stoppen
Route kan berekend worden.
Volume: 5/10
0. Stoppen
Volume verhoogd naar 6.
Volume: 6/10
0. Stoppen
Volume verhoogd naar 7.
Volume: 7/10
0. Stoppen
Volume verhoogd naar 8.
Volume: 8/10
0. Stoppen
Volume verhoogd naar 9.
Volume: 9/10
0. Stoppen
Volume verhoogd naar 10.
Volume: 10/10
0. Stoppen
Volume is al maximaal (10).
Volume: 10/10
0. Stoppen
Volume verlaagd naar 9.
Volume: 9/10
0. Stoppen
Volume verlaagd naar 8.
Volume: 8/10
0. Stoppen
Volume verlaagd naar 7.
Volume: 7/10
0. Stoppen
Volume verlaagd naar 6.
Volume: 6/10
0. Stoppen
Volume verlaagd naar 5.
Volume: 5/10
0. Stoppen
Volume verlaagd naar 4.
Volume: 4/10
0. Stoppen
Volume verlaagd naar 3.
Volume: 3/10
0. Stoppen
Volume verlaagd naar 2.
Volume: 2/10
0. Stoppen
Volume verlaagd naar 1.
Volume: 1/10
0. Stoppen
Volume verlaagd naar 0.
Volume: 0/10
0. Stoppen
Volume is al minimaal (0).
Volume: 0/10
0. Stoppen
Applicatie afgesloten.
```

---
