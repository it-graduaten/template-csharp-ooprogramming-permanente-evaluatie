# 03_01

## klasse

### MeetkundigeFormules

![Klassediagram](svg/MeetkundigeFormules.svg)

**Statische methode `OppervlakteRechthoek`**
Deze methode zal de oppervlakte van een rechthoek berekenen aan de hand van de meegegeven lengte en breedte.
De formule hiervoor is: `<lengte> * <breedte>`

**Statische methode `OppervlakteCirkel`**
Deze methode zal de oppervlakte van een cirkel berekenen aan de hand van de meegegeven straal.
De formule hiervoor is: `π * <straal>²`

**Statische methode `VolumeBalk`**
Deze methode zal de volume van een balk berekenen aan de hand van de meegegeven lengte, breedte en hoogte.
De formule hiervoor is: `<lengte> * <breedte> * <hoogte>`

**Statische methode `VolumeCilinder`**
Deze methode zal de volume van een cilinder berekenen aan de hand van de meegegeven straal en hoogte.
De formule hiervoor is: `π * <straal>² * <hoogte>`


## Console applicatie
Bij het opstarten van de applicatie krijgt de gebruiker een menu met opties waaruit deze kan kiezen. Bij het ingeven van de optie worden vervolgens de juiste benodigde gegevens gevraagd. Hierna word het resultaat getoond.


### Voorbeelden:

Input:
```
Opties
------

0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder

Geef een optie: 1

Geef een straal: 5
```

Output
```
De oppervlakte van de cirkel is: 78,5 cm²
```

Input:
```
Opties
------

0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder

Geef een optie: 2

Geef een lengte: 5
Geef een breedte: 10
Geef een hoogte: 7
```

Output
```
De volume van de balk is: 350 cm3
```

## Fuzz Test Cases

Below are the automatically generated input/output expectations.

---

### Case 1

**Complete console output:**

```
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
Geef een optie in: 1
Geef een straal in: 2,5
2,5^2 * 3,14 = 19,63
```

**Input:**

```
1
2,5
```

**Expected Output:**

```
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
2,5^2 * 3,14 = 19,63
```

---

### Case 2

**Complete console output:**

```
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
Geef een optie in: 4
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
Geef een optie in: 2
Geef een lengte in: 0
Geef een breedte in: 2,5
Geef een hoogte in: 5
0 * 2,5 * 5 = 0,00
```

**Input:**

```
4
2
0
2,5
5
```

**Expected Output:**

```
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
0 * 2,5 * 5 = 0,00
```

---

### Case 3

**Complete console output:**

```
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
Geef een optie in: 1
Geef een straal in: 10
10^2 * 3,14 = 314,16
```

**Input:**

```
1
10
```

**Expected Output:**

```
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
10^2 * 3,14 = 314,16
```

---

### Case 4

**Complete console output:**

```
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
Geef een optie in: 4
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
Geef een optie in: 0
Geef een lengte in: 5
Geef een breedte in: 2,5
5 * 2,5 = 12,50
```

**Input:**

```
4
0
5
2,5
```

**Expected Output:**

```
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
5 * 2,5 = 12,50
```

---

### Case 5

**Complete console output:**

```
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
Geef een optie in: 4
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
Geef een optie in: 0
Geef een lengte in: 2,5
Geef een breedte in: 5
2,5 * 5 = 12,50
```

**Input:**

```
4
0
2,5
5
```

**Expected Output:**

```
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
2,5 * 5 = 12,50
```

---

### Case 6

**Complete console output:**

```
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
Geef een optie in: -1
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
Geef een optie in: 2
Geef een lengte in: 2,5
Geef een breedte in: 10
Geef een hoogte in: 5
2,5 * 10 * 5 = 125,00
```

**Input:**

```
-1
2
2,5
10
5
```

**Expected Output:**

```
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
2,5 * 10 * 5 = 125,00
```

---

### Case 7

**Complete console output:**

```
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
Geef een optie in: 1
Geef een straal in: 7,25
7,25^2 * 3,14 = 165,13
```

**Input:**

```
1
7,25
```

**Expected Output:**

```
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
7,25^2 * 3,14 = 165,13
```

---

### Case 8

**Complete console output:**

```
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
Geef een optie in: 4
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
Geef een optie in: 0
Geef een lengte in: 5
Geef een breedte in: 10
5 * 10 = 50,00
```

**Input:**

```
4
0
5
10
```

**Expected Output:**

```
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
5 * 10 = 50,00
```

---

### Case 9

**Complete console output:**

```
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
Geef een optie in: -1
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
Geef een optie in: 1
Geef een straal in: 10
10^2 * 3,14 = 314,16
```

**Input:**

```
-1
1
10
```

**Expected Output:**

```
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
10^2 * 3,14 = 314,16
```

---

### Case 10

**Complete console output:**

```
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
Geef een optie in: -1
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
Geef een optie in: 2
Geef een lengte in: 7,25
Geef een breedte in: 7,25
Geef een hoogte in: 7,25
7,25 * 7,25 * 7,25 = 381,08
```

**Input:**

```
-1
2
7,25
7,25
7,25
```

**Expected Output:**

```
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
7,25 * 7,25 * 7,25 = 381,08
```

---

### Case 11

**Complete console output:**

```
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
Geef een optie in: 1
Geef een straal in: 10
10^2 * 3,14 = 314,16
```

**Input:**

```
1
10
```

**Expected Output:**

```
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
10^2 * 3,14 = 314,16
```

---

### Case 12

**Complete console output:**

```
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
Geef een optie in: 1
Geef een straal in: 7,25
7,25^2 * 3,14 = 165,13
```

**Input:**

```
1
7,25
```

**Expected Output:**

```
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
7,25^2 * 3,14 = 165,13
```

---

### Case 13

**Complete console output:**

```
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
Geef een optie in: 0
Geef een lengte in: 5
Geef een breedte in: 7,25
5 * 7,25 = 36,25
```

**Input:**

```
0
5
7,25
```

**Expected Output:**

```
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
5 * 7,25 = 36,25
```

---

### Case 14

**Complete console output:**

```
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
Geef een optie in: 4
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
Geef een optie in: 3
Geef een straal in: 10
Geef een hoogte in: 10
10^2 * 3,14 * 10 = 3.141,59
```

**Input:**

```
4
3
10
10
```

**Expected Output:**

```
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
10^2 * 3,14 * 10 = 3.141,59
```

---

### Case 15

**Complete console output:**

```
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
Geef een optie in: 3
Geef een straal in: 2,5
Geef een hoogte in: 7,25
2,5^2 * 3,14 * 7,25 = 142,35
```

**Input:**

```
3
2,5
7,25
```

**Expected Output:**

```
0. Oppervlakte rechthoek
1. Oppervlakte cirkel
2. Volume balk
3. Volume cilinder
2,5^2 * 3,14 * 7,25 = 142,35
```

---
