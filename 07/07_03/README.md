# 07_03

## Klassen

### Vorm

- Abstracte read-only property `Naam` geeft de naam van de vorm terug.
- Abstracte read-only property `Afmetingen` beschrijft de afmetingen van de vorm.
- Abstracte methode `BerekenOppervlakte()` geeft de oppervlakte terug.
- Niet-abstracte methode `ToonGegevens()` toont de naam, afmetingen en oppervlakte.

### Cirkel

- Bewaart een positieve `Straal`.
- Berekent de oppervlakte met `π × straal × straal`.

### Vierkant

- Bewaart een positieve `Zijde`.
- Berekent de oppervlakte met `zijde × zijde`.

### Driehoek

- Bewaart een positieve `Basis` en `Hoogte`.
- Berekent de oppervlakte met `basis × hoogte / 2`.

## Consoleapplicatie

Start de applicatie vanuit de map van deze oefening met `dotnet run --project consoleapp`.

Je kan cirkels, vierkanten en driehoeken aan een lijst toevoegen. De applicatie behandelt alle objecten als `Vorm` en berekent de oppervlakte via dezelfde abstracte methode. Afmetingen voer je in centimeters in; de resultaten worden in vierkante centimeters getoond. Gebruik een komma voor decimalen.

Kies `0` om het overzicht met de oppervlaktes en de totale oppervlakte te tonen en de applicatie af te sluiten. Afmetingen moeten groter zijn dan nul.

### Voorbeeld 1: meerdere vormen

```text
Oppervlakteberekening

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 1
Geef de straal in cm: 2
Vorm toegevoegd.

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 2
Geef de zijde in cm: 3
Vorm toegevoegd.

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 3
Geef de basis in cm: 6
Geef de hoogte in cm: 4
Vorm toegevoegd.

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 0
Overzicht van de vormen:
Cirkel (straal: 2,00 cm): oppervlakte 12,57 cm²
Vierkant (zijde: 3,00 cm): oppervlakte 9,00 cm²
Driehoek (basis: 6,00 cm, hoogte: 4,00 cm): oppervlakte 12,00 cm²
Totale oppervlakte: 33,57 cm²
```

### Voorbeeld 2: ongeldige afmeting

Een straal van nul wordt geweigerd. De applicatie vraagt opnieuw naar de straal.

```text
Oppervlakteberekening

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 1
Geef de straal in cm: 0
Ongeldig getal. Geef een getal groter dan nul in.
Geef de straal in cm: 1,5
Vorm toegevoegd.

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 0
Overzicht van de vormen:
Cirkel (straal: 1,50 cm): oppervlakte 7,07 cm²
Totale oppervlakte: 7,07 cm²
```

## Fuzz Test Cases

Below are the automatically generated input/output expectations.

---

### Case 1

**Complete console output:**

```
Oppervlakteberekening

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 0
Er zijn geen vormen toegevoegd.
```

**Input:**

```
0
0
```

**Expected Output:**

```
Oppervlakteberekening
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Er zijn geen vormen toegevoegd.
```

---

### Case 2

**Complete console output:**

```
Oppervlakteberekening

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 1
Geef de straal in cm: 3
Vorm toegevoegd.

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 2
Geef de zijde in cm: 0
Ongeldig getal. Geef een getal groter dan nul in.
Geef de zijde in cm: 1
Vorm toegevoegd.

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 3
Geef de basis in cm: 4
Geef de hoogte in cm: 3
Vorm toegevoegd.

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 0
Overzicht van de vormen:
Cirkel (straal: 3,00 cm): oppervlakte 28,27 cmÂ²
Vierkant (zijde: 1,00 cm): oppervlakte 1,00 cmÂ²
Driehoek (basis: 4,00 cm, hoogte: 3,00 cm): oppervlakte 6,00 cmÂ²
Totale oppervlakte: 35,27 cmÂ²
```

**Input:**

```
1
3
2
0
1
3
4
3
0
```

**Expected Output:**

```
Oppervlakteberekening
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Vorm toegevoegd.
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Ongeldig getal. Geef een getal groter dan nul in.
Vorm toegevoegd.
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Vorm toegevoegd.
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Overzicht van de vormen:
Cirkel (straal: 3,00 cm): oppervlakte 28,27 cmÂ²
Vierkant (zijde: 1,00 cm): oppervlakte 1,00 cmÂ²
Driehoek (basis: 4,00 cm, hoogte: 3,00 cm): oppervlakte 6,00 cmÂ²
Totale oppervlakte: 35,27 cmÂ²
```

---

### Case 3

**Complete console output:**

```
Oppervlakteberekening

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 1
Geef de straal in cm: 1
Vorm toegevoegd.

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 2
Geef de zijde in cm: 2
Vorm toegevoegd.

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 3
Geef de basis in cm: 4
Geef de hoogte in cm: 4
Vorm toegevoegd.

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 0
Overzicht van de vormen:
Cirkel (straal: 1,00 cm): oppervlakte 3,14 cmÂ²
Vierkant (zijde: 2,00 cm): oppervlakte 4,00 cmÂ²
Driehoek (basis: 4,00 cm, hoogte: 4,00 cm): oppervlakte 8,00 cmÂ²
Totale oppervlakte: 15,14 cmÂ²
```

**Input:**

```
1
1
2
2
3
4
4
0
```

**Expected Output:**

```
Oppervlakteberekening
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Vorm toegevoegd.
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Vorm toegevoegd.
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Vorm toegevoegd.
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Overzicht van de vormen:
Cirkel (straal: 1,00 cm): oppervlakte 3,14 cmÂ²
Vierkant (zijde: 2,00 cm): oppervlakte 4,00 cmÂ²
Driehoek (basis: 4,00 cm, hoogte: 4,00 cm): oppervlakte 8,00 cmÂ²
Totale oppervlakte: 15,14 cmÂ²
```

---

### Case 4

**Complete console output:**

```
Oppervlakteberekening

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 0
Er zijn geen vormen toegevoegd.
```

**Input:**

```
0
0
```

**Expected Output:**

```
Oppervlakteberekening
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Er zijn geen vormen toegevoegd.
```

---

### Case 5

**Complete console output:**

```
Oppervlakteberekening

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 0
Er zijn geen vormen toegevoegd.
```

**Input:**

```
0
0
```

**Expected Output:**

```
Oppervlakteberekening
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Er zijn geen vormen toegevoegd.
```

---

### Case 6

**Complete console output:**

```
Oppervlakteberekening

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 0
Er zijn geen vormen toegevoegd.
```

**Input:**

```
0
0
```

**Expected Output:**

```
Oppervlakteberekening
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Er zijn geen vormen toegevoegd.
```

---

### Case 7

**Complete console output:**

```
Oppervlakteberekening

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 1
Geef de straal in cm: 2
Vorm toegevoegd.

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 2
Geef de zijde in cm: 3
Vorm toegevoegd.

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 3
Geef de basis in cm: 4
Geef de hoogte in cm: 3
Vorm toegevoegd.

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 0
Overzicht van de vormen:
Cirkel (straal: 2,00 cm): oppervlakte 12,57 cmÂ²
Vierkant (zijde: 3,00 cm): oppervlakte 9,00 cmÂ²
Driehoek (basis: 4,00 cm, hoogte: 3,00 cm): oppervlakte 6,00 cmÂ²
Totale oppervlakte: 27,57 cmÂ²
```

**Input:**

```
1
2
2
3
3
4
3
0
```

**Expected Output:**

```
Oppervlakteberekening
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Vorm toegevoegd.
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Vorm toegevoegd.
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Vorm toegevoegd.
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Overzicht van de vormen:
Cirkel (straal: 2,00 cm): oppervlakte 12,57 cmÂ²
Vierkant (zijde: 3,00 cm): oppervlakte 9,00 cmÂ²
Driehoek (basis: 4,00 cm, hoogte: 3,00 cm): oppervlakte 6,00 cmÂ²
Totale oppervlakte: 27,57 cmÂ²
```

---

### Case 8

**Complete console output:**

```
Oppervlakteberekening

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 1
Geef de straal in cm: 2
Vorm toegevoegd.

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 2
Geef de zijde in cm: 3
Vorm toegevoegd.

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 3
Geef de basis in cm: 2
Geef de hoogte in cm: 0
Ongeldig getal. Geef een getal groter dan nul in.
Geef de hoogte in cm: 3
Vorm toegevoegd.

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 0
Overzicht van de vormen:
Cirkel (straal: 2,00 cm): oppervlakte 12,57 cmÂ²
Vierkant (zijde: 3,00 cm): oppervlakte 9,00 cmÂ²
Driehoek (basis: 2,00 cm, hoogte: 3,00 cm): oppervlakte 3,00 cmÂ²
Totale oppervlakte: 24,57 cmÂ²
```

**Input:**

```
1
2
2
3
3
2
0
3
0
```

**Expected Output:**

```
Oppervlakteberekening
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Vorm toegevoegd.
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Vorm toegevoegd.
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Ongeldig getal. Geef een getal groter dan nul in.
Vorm toegevoegd.
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Overzicht van de vormen:
Cirkel (straal: 2,00 cm): oppervlakte 12,57 cmÂ²
Vierkant (zijde: 3,00 cm): oppervlakte 9,00 cmÂ²
Driehoek (basis: 2,00 cm, hoogte: 3,00 cm): oppervlakte 3,00 cmÂ²
Totale oppervlakte: 24,57 cmÂ²
```

---

### Case 9

**Complete console output:**

```
Oppervlakteberekening

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 1
Geef de straal in cm: 0
Ongeldig getal. Geef een getal groter dan nul in.
Geef de straal in cm: 3
Vorm toegevoegd.

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 2
Geef de zijde in cm: 0
Ongeldig getal. Geef een getal groter dan nul in.
Geef de zijde in cm: 1
Vorm toegevoegd.

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 3
Geef de basis in cm: 4
Geef de hoogte in cm: 3
Vorm toegevoegd.

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 0
Overzicht van de vormen:
Cirkel (straal: 3,00 cm): oppervlakte 28,27 cmÂ²
Vierkant (zijde: 1,00 cm): oppervlakte 1,00 cmÂ²
Driehoek (basis: 4,00 cm, hoogte: 3,00 cm): oppervlakte 6,00 cmÂ²
Totale oppervlakte: 35,27 cmÂ²
```

**Input:**

```
1
0
3
2
0
1
3
4
3
0
```

**Expected Output:**

```
Oppervlakteberekening
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Ongeldig getal. Geef een getal groter dan nul in.
Vorm toegevoegd.
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Ongeldig getal. Geef een getal groter dan nul in.
Vorm toegevoegd.
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Vorm toegevoegd.
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Overzicht van de vormen:
Cirkel (straal: 3,00 cm): oppervlakte 28,27 cmÂ²
Vierkant (zijde: 1,00 cm): oppervlakte 1,00 cmÂ²
Driehoek (basis: 4,00 cm, hoogte: 3,00 cm): oppervlakte 6,00 cmÂ²
Totale oppervlakte: 35,27 cmÂ²
```

---

### Case 10

**Complete console output:**

```
Oppervlakteberekening

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 0
Er zijn geen vormen toegevoegd.
```

**Input:**

```
0
0
```

**Expected Output:**

```
Oppervlakteberekening
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Er zijn geen vormen toegevoegd.
```

---

### Case 11

**Complete console output:**

```
Oppervlakteberekening

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 1
Geef de straal in cm: 1
Vorm toegevoegd.

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 2
Geef de zijde in cm: 0
Ongeldig getal. Geef een getal groter dan nul in.
Geef de zijde in cm: 3
Vorm toegevoegd.

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 3
Geef de basis in cm: 0
Ongeldig getal. Geef een getal groter dan nul in.
Geef de basis in cm: 2
Geef de hoogte in cm: 3
Vorm toegevoegd.

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 0
Overzicht van de vormen:
Cirkel (straal: 1,00 cm): oppervlakte 3,14 cmÂ²
Vierkant (zijde: 3,00 cm): oppervlakte 9,00 cmÂ²
Driehoek (basis: 2,00 cm, hoogte: 3,00 cm): oppervlakte 3,00 cmÂ²
Totale oppervlakte: 15,14 cmÂ²
```

**Input:**

```
1
1
2
0
3
3
0
2
3
0
```

**Expected Output:**

```
Oppervlakteberekening
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Vorm toegevoegd.
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Ongeldig getal. Geef een getal groter dan nul in.
Vorm toegevoegd.
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Ongeldig getal. Geef een getal groter dan nul in.
Vorm toegevoegd.
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Overzicht van de vormen:
Cirkel (straal: 1,00 cm): oppervlakte 3,14 cmÂ²
Vierkant (zijde: 3,00 cm): oppervlakte 9,00 cmÂ²
Driehoek (basis: 2,00 cm, hoogte: 3,00 cm): oppervlakte 3,00 cmÂ²
Totale oppervlakte: 15,14 cmÂ²
```

---

### Case 12

**Complete console output:**

```
Oppervlakteberekening

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 1
Geef de straal in cm: 0
Ongeldig getal. Geef een getal groter dan nul in.
Geef de straal in cm: 2
Vorm toegevoegd.

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 2
Geef de zijde in cm: 2
Vorm toegevoegd.

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 3
Geef de basis in cm: 4
Geef de hoogte in cm: 2
Vorm toegevoegd.

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 0
Overzicht van de vormen:
Cirkel (straal: 2,00 cm): oppervlakte 12,57 cmÂ²
Vierkant (zijde: 2,00 cm): oppervlakte 4,00 cmÂ²
Driehoek (basis: 4,00 cm, hoogte: 2,00 cm): oppervlakte 4,00 cmÂ²
Totale oppervlakte: 20,57 cmÂ²
```

**Input:**

```
1
0
2
2
2
3
4
2
0
```

**Expected Output:**

```
Oppervlakteberekening
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Ongeldig getal. Geef een getal groter dan nul in.
Vorm toegevoegd.
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Vorm toegevoegd.
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Vorm toegevoegd.
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Overzicht van de vormen:
Cirkel (straal: 2,00 cm): oppervlakte 12,57 cmÂ²
Vierkant (zijde: 2,00 cm): oppervlakte 4,00 cmÂ²
Driehoek (basis: 4,00 cm, hoogte: 2,00 cm): oppervlakte 4,00 cmÂ²
Totale oppervlakte: 20,57 cmÂ²
```

---

### Case 13

**Complete console output:**

```
Oppervlakteberekening

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 1
Geef de straal in cm: 0
Ongeldig getal. Geef een getal groter dan nul in.
Geef de straal in cm: 3
Vorm toegevoegd.

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 2
Geef de zijde in cm: 2
Vorm toegevoegd.

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 3
Geef de basis in cm: 2
Geef de hoogte in cm: 2
Vorm toegevoegd.

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 0
Overzicht van de vormen:
Cirkel (straal: 3,00 cm): oppervlakte 28,27 cmÂ²
Vierkant (zijde: 2,00 cm): oppervlakte 4,00 cmÂ²
Driehoek (basis: 2,00 cm, hoogte: 2,00 cm): oppervlakte 2,00 cmÂ²
Totale oppervlakte: 34,27 cmÂ²
```

**Input:**

```
1
0
3
2
2
3
2
2
0
```

**Expected Output:**

```
Oppervlakteberekening
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Ongeldig getal. Geef een getal groter dan nul in.
Vorm toegevoegd.
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Vorm toegevoegd.
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Vorm toegevoegd.
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Overzicht van de vormen:
Cirkel (straal: 3,00 cm): oppervlakte 28,27 cmÂ²
Vierkant (zijde: 2,00 cm): oppervlakte 4,00 cmÂ²
Driehoek (basis: 2,00 cm, hoogte: 2,00 cm): oppervlakte 2,00 cmÂ²
Totale oppervlakte: 34,27 cmÂ²
```

---

### Case 14

**Complete console output:**

```
Oppervlakteberekening

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 1
Geef de straal in cm: 2
Vorm toegevoegd.

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 2
Geef de zijde in cm: 3
Vorm toegevoegd.

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 3
Geef de basis in cm: 6
Geef de hoogte in cm: 3
Vorm toegevoegd.

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 0
Overzicht van de vormen:
Cirkel (straal: 2,00 cm): oppervlakte 12,57 cmÂ²
Vierkant (zijde: 3,00 cm): oppervlakte 9,00 cmÂ²
Driehoek (basis: 6,00 cm, hoogte: 3,00 cm): oppervlakte 9,00 cmÂ²
Totale oppervlakte: 30,57 cmÂ²
```

**Input:**

```
1
2
2
3
3
6
3
0
```

**Expected Output:**

```
Oppervlakteberekening
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Vorm toegevoegd.
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Vorm toegevoegd.
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Vorm toegevoegd.
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Overzicht van de vormen:
Cirkel (straal: 2,00 cm): oppervlakte 12,57 cmÂ²
Vierkant (zijde: 3,00 cm): oppervlakte 9,00 cmÂ²
Driehoek (basis: 6,00 cm, hoogte: 3,00 cm): oppervlakte 9,00 cmÂ²
Totale oppervlakte: 30,57 cmÂ²
```

---

### Case 15

**Complete console output:**

```
Oppervlakteberekening

Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Maak je keuze: 0
Er zijn geen vormen toegevoegd.
```

**Input:**

```
0
0
```

**Expected Output:**

```
Oppervlakteberekening
Kies een vorm om toe te voegen:
1. Cirkel
2. Vierkant
3. Driehoek
0. Toon overzicht en stop
Er zijn geen vormen toegevoegd.
```

---
