# 04_01

## Klassen

### Overzicht

![Klassendiagram](svg/Overview.svg)

### Punt

![Klassendiagram](svg/Punt.svg)

**Property `Omschrijving`**
Dit geeft als returnwaarde de tekstuele waarde `<klassenaam>:coord=(<X>,<Y>)` Tip: De klassenaam is op te vragen door de methode this.GetType().Name
**Methode `ToonGegevens()`**
Returnwaarde is de omschrijving.

### Cirkel

![Klassendiagram](svg/Cirkel.svg)

**Property `Omschrijving`**
Dit geeft als returnwaarde de waarde
`<klassenaam>:coord=(<X>,<Y>) straal <R>`
Tip: De klassenaam is op te vragen door de methode this.GetType().Name

**Methode `Omtrek()`**
Returnwaarde is de omtrek van de cirkel
Formule: `2 * π * r`. Rond af tot 2 cijfers na de komma adhv Math.Round().

**Methode `Oppervlakte()`**
Returnwaarde is de oppervlakte van de cirkel
Formule: `π * r²`. Rond af tot 2 cijfers na de komma adhv Math.Round().

**Methode `ToonGegevens()`**
Geeft de tekstuele voorstelling van het object als volgt
`<klassenaam>:coord=(<X>,<Y>) straal <R>
Oppervlakte: <Oppervlakte>
Omtrek: <Omtrek>`
Maak gebruik van de property Omschrijving!

### Cilinder

![Klassendiagram](svg/Cilinder.svg)

**Property `Omschrijving`**
Dit geeft als returnwaarde de waarde
`<klassenaam>:coord=(<X>,<Y>) straal <R>, hoogte<H>`
Tip: De klassenaam is op te vragen door de methode this.GetType().Name

**Methode `Volume()`**
Berekent het volume van de cilinder
Formule = `π * r² * h`
Maak gebruik van de oppervlakte van de cirkel die in de klasse Cirkel is aangemaakt

**Methode `Oppervlakte()`**
Berekent de oppervlakte van de cilinder
Formule = `2 * π * r² + 2 * π * r * h`
Maak in de formule gebruik van de oppervlakte en de omtrek die in de klasse Cirkel is aangemaakt

**Methode `ToonGegevens()`**
Geeft de tekstuele voorstelling van het object als volgt
`<klassenaam>:coord=(<X>,<Y>) straal <R>, hoogte<H>
Oppervlakte: <Oppervlakte>
Volume: <Volume>`
Maak gebruik van de property Omschrijving!

## Console applicatie
Bij het opstarten van de applicatie krijgt de gebruiker een menu met de volgende opties:
```
0. Punt
1. Cirkel
2. Cilinder
```

Afhankelijk van de keuze, worden de benodigde gegevens opgevraagd. Ingegeven waardes moeten numeriek zijn en groter dan 0. Hierna word een object aangemaakt met opgevraagde waardes en word deze vervolgens getoond.

## Fuzz Test Cases

Below are the automatically generated input/output expectations.

---

### Case 1

**Complete console output:**

```
0. Punt
1. Cirkel
2. Cilinder
Maak uw keuze: 2
Geef een getal groter dan 0 voor X: 3
Geef een getal groter dan 0 voor Y: 3
Geef een getal groter dan 0 voor R: 1
Geef een getal groter dan 0 voor H: 10
Cilinder: coord=(3,3) straal 1, hoogte = 10
Oppervlakte: 69.08
Volume: 31.40
```

**Input:**

```
2
3
3
1
10
```

**Expected Output:**

```
0. Punt
1. Cirkel
2. Cilinder
Cilinder: coord=(3,3) straal 1, hoogte = 10
Oppervlakte: 69.08
Volume: 31.40
```

---

### Case 2

**Complete console output:**

```
0. Punt
1. Cirkel
2. Cilinder
Maak uw keuze: 1
Geef een getal groter dan 0 voor X: 9
Geef een getal groter dan 0 voor Y: 3
Geef een getal groter dan 0 voor R: 9
Cirkel: coord=(9,3) straal 9
Oppervlakte: 254.47
Omtrek: 56.55
```

**Input:**

```
1
9
3
9
```

**Expected Output:**

```
0. Punt
1. Cirkel
2. Cilinder
Cirkel: coord=(9,3) straal 9
Oppervlakte: 254.47
Omtrek: 56.55
```

---

### Case 3

**Complete console output:**

```
0. Punt
1. Cirkel
2. Cilinder
Maak uw keuze: 1
Geef een getal groter dan 0 voor X: 10
Geef een getal groter dan 0 voor Y: 7
Geef een getal groter dan 0 voor R: 2
Cirkel: coord=(10,7) straal 2
Oppervlakte: 12.57
Omtrek: 12.57
```

**Input:**

```
1
10
7
2
```

**Expected Output:**

```
0. Punt
1. Cirkel
2. Cilinder
Cirkel: coord=(10,7) straal 2
Oppervlakte: 12.57
Omtrek: 12.57
```

---

### Case 4

**Complete console output:**

```
0. Punt
1. Cirkel
2. Cilinder
Maak uw keuze: 0
Geef een getal groter dan 0 voor X: 2
Geef een getal groter dan 0 voor Y: 2
Punt: coord=(2,2)
```

**Input:**

```
0
2
2
```

**Expected Output:**

```
0. Punt
1. Cirkel
2. Cilinder
Punt: coord=(2,2)
```

---

### Case 5

**Complete console output:**

```
0. Punt
1. Cirkel
2. Cilinder
Maak uw keuze: 1
Geef een getal groter dan 0 voor X: 2
Geef een getal groter dan 0 voor Y: 1
Geef een getal groter dan 0 voor R: 9
Cirkel: coord=(2,1) straal 9
Oppervlakte: 254.47
Omtrek: 56.55
```

**Input:**

```
1
2
1
9
```

**Expected Output:**

```
0. Punt
1. Cirkel
2. Cilinder
Cirkel: coord=(2,1) straal 9
Oppervlakte: 254.47
Omtrek: 56.55
```

---

### Case 6

**Complete console output:**

```
0. Punt
1. Cirkel
2. Cilinder
Maak uw keuze: 0
Geef een getal groter dan 0 voor X: 10
Geef een getal groter dan 0 voor Y: 8
Punt: coord=(10,8)
```

**Input:**

```
0
10
8
```

**Expected Output:**

```
0. Punt
1. Cirkel
2. Cilinder
Punt: coord=(10,8)
```

---

### Case 7

**Complete console output:**

```
0. Punt
1. Cirkel
2. Cilinder
Maak uw keuze: 1
Geef een getal groter dan 0 voor X: 9
Geef een getal groter dan 0 voor Y: 10
Geef een getal groter dan 0 voor R: 6
Cirkel: coord=(9,10) straal 6
Oppervlakte: 113.10
Omtrek: 37.70
```

**Input:**

```
1
9
10
6
```

**Expected Output:**

```
0. Punt
1. Cirkel
2. Cilinder
Cirkel: coord=(9,10) straal 6
Oppervlakte: 113.10
Omtrek: 37.70
```

---

### Case 8

**Complete console output:**

```
0. Punt
1. Cirkel
2. Cilinder
Maak uw keuze: 1
Geef een getal groter dan 0 voor X: 9
Geef een getal groter dan 0 voor Y: 2
Geef een getal groter dan 0 voor R: 1
Cirkel: coord=(9,2) straal 1
Oppervlakte: 3.14
Omtrek: 6.28
```

**Input:**

```
1
9
2
1
```

**Expected Output:**

```
0. Punt
1. Cirkel
2. Cilinder
Cirkel: coord=(9,2) straal 1
Oppervlakte: 3.14
Omtrek: 6.28
```

---

### Case 9

**Complete console output:**

```
0. Punt
1. Cirkel
2. Cilinder
Maak uw keuze: 1
Geef een getal groter dan 0 voor X: 2
Geef een getal groter dan 0 voor Y: 1
Geef een getal groter dan 0 voor R: 9
Cirkel: coord=(2,1) straal 9
Oppervlakte: 254.47
Omtrek: 56.55
```

**Input:**

```
1
2
1
9
```

**Expected Output:**

```
0. Punt
1. Cirkel
2. Cilinder
Cirkel: coord=(2,1) straal 9
Oppervlakte: 254.47
Omtrek: 56.55
```

---

### Case 10

**Complete console output:**

```
0. Punt
1. Cirkel
2. Cilinder
Maak uw keuze: 0
Geef een getal groter dan 0 voor X: 3
Geef een getal groter dan 0 voor Y: 1
Punt: coord=(3,1)
```

**Input:**

```
0
3
1
```

**Expected Output:**

```
0. Punt
1. Cirkel
2. Cilinder
Punt: coord=(3,1)
```

---

### Case 11

**Complete console output:**

```
0. Punt
1. Cirkel
2. Cilinder
Maak uw keuze: 0
Geef een getal groter dan 0 voor X: 9
Geef een getal groter dan 0 voor Y: 3
Punt: coord=(9,3)
```

**Input:**

```
0
9
3
```

**Expected Output:**

```
0. Punt
1. Cirkel
2. Cilinder
Punt: coord=(9,3)
```

---

### Case 12

**Complete console output:**

```
0. Punt
1. Cirkel
2. Cilinder
Maak uw keuze: 2
Geef een getal groter dan 0 voor X: 1
Geef een getal groter dan 0 voor Y: 2
Geef een getal groter dan 0 voor R: 7
Geef een getal groter dan 0 voor H: 3
Cilinder: coord=(1,2) straal 7, hoogte = 3
Oppervlakte: 439.82
Volume: 461.82
```

**Input:**

```
2
1
2
7
3
```

**Expected Output:**

```
0. Punt
1. Cirkel
2. Cilinder
Cilinder: coord=(1,2) straal 7, hoogte = 3
Oppervlakte: 439.82
Volume: 461.82
```

---

### Case 13

**Complete console output:**

```
0. Punt
1. Cirkel
2. Cilinder
Maak uw keuze: 1
Geef een getal groter dan 0 voor X: 6
Geef een getal groter dan 0 voor Y: 7
Geef een getal groter dan 0 voor R: 5
Cirkel: coord=(6,7) straal 5
Oppervlakte: 78.54
Omtrek: 31.42
```

**Input:**

```
1
6
7
5
```

**Expected Output:**

```
0. Punt
1. Cirkel
2. Cilinder
Cirkel: coord=(6,7) straal 5
Oppervlakte: 78.54
Omtrek: 31.42
```

---

### Case 14

**Complete console output:**

```
0. Punt
1. Cirkel
2. Cilinder
Maak uw keuze: 1
Geef een getal groter dan 0 voor X: 8
Geef een getal groter dan 0 voor Y: 8
Geef een getal groter dan 0 voor R: 1
Cirkel: coord=(8,8) straal 1
Oppervlakte: 3.14
Omtrek: 6.28
```

**Input:**

```
1
8
8
1
```

**Expected Output:**

```
0. Punt
1. Cirkel
2. Cilinder
Cirkel: coord=(8,8) straal 1
Oppervlakte: 3.14
Omtrek: 6.28
```

---

### Case 15

**Complete console output:**

```
0. Punt
1. Cirkel
2. Cilinder
Maak uw keuze: 0
Geef een getal groter dan 0 voor X: 1
Geef een getal groter dan 0 voor Y: 8
Punt: coord=(1,8)
```

**Input:**

```
0
1
8
```

**Expected Output:**

```
0. Punt
1. Cirkel
2. Cilinder
Punt: coord=(1,8)
```

---
