# 03_03

Maak een applicatie die het mogelijk maakt om geldigheid te controleren van persoonsgegevens. Voorzie een klasse die het mogelijk maakt om de geldigheid te controleren van een rijksregisternummer en een iban-nummer.

- Regels in verband met geldigheid rijksregisternummer

    - Een rijksregisternummer is als volgt opgebouwd: yy mm dd xxx zz
        met yy: geboortejaar
        mm: geboortemaand
        dd: geboortedag
        xxx: willekeurige getallen
        zz: controlegetal

    - Voor rijksregisternummers met een even jaartal:
    Neem de eerste 9 getallen van het nummer en deel deze door 97. Van deze deling heb je de rest nodig. Trek nu die rest af van 97. Het verschil (dus 97 - rest) moet overeenkomen met het controlegetal.

    Vb: rijksregisternummer 54041523094 -> 540415230 / 97 = 5571291 rest 3 -> 97-3 = 94 -> komt overeen met het controlegetal -> geldig rijksregisternummer
  
    - Voor rijksregisternummer met een oneven jaartal:
    Neem de cijfers op de plaats xxx (dus tussen de geboortedag en het controlegetal). Plaats voor deze getallen een 2. Deel nu dit getal door 20 en neem de rest hiervan. Het rijksregisternummer is geldig als deze rest gelijk is aan het controlegetal.

    Vb. rijksregisternummer 93051822303 ->
    2223 / 20 = 111 rest 3 ->
    3 = 03 -> komt overeen met het controlegetal -> geldig rijksregisternummer

- Regels ivm geldigheid met geldigheid Iban.

    - Een iban is correct wanneer de laatste 2 cijfers van de iban gelijk zijn aan de rest van volgende deling: getal gevormd door de eerste 10 cijfers van de iban / 97.

    Vb. Iban 979-9315445-55
    9799315445 / 97 = 55 -> Geldige iban

## Console applicatie
Bij het opstarten van de applicatie kan de gebruiker de voornaam, familienaam, rijksregisternummer en iban van een persoon opvragen. Daarna worden de gegevens getoond in een overzicht.

Input:
```
Voornaam: Joeri
Familienaam: Verlooy
Rijksregisternummer: 92.09.02-316.55
Iban: 979-9315445-55
```

Output:
```
Volledige naam: Joeri Verlooy
Rijksregisternummer: 92.09.02-316.55 (ongeldig)
IBAN: 979-9315445-55 (geldig)
```

## Fuzz Test Cases

Below are the automatically generated input/output expectations.

---

### Case 1

**Complete console output:**

```
Voornaam: Ruben
Familienaam: Vissers
Rijksregisternummer: 92.09.02-316.55
IBAN: 979931544555
Volledige naam: Ruben Vissers
Rijksregisternummer: 92.09.02-316.55 (ongeldig)
IBAN: 979931544555 (geldig)
```

**Input:**

```
Ruben
Vissers
92.09.02-316.55
979931544555
```

**Expected Output:**

```
Volledige naam: Ruben Vissers
92.09.02-316.55 (ongeldig)
979931544555 (geldig)
```

---

### Case 2

**Complete console output:**

```
Voornaam: Marc
Familienaam: Dierckx
Rijksregisternummer: 92.09.02-316.55
IBAN: 979931544554
Volledige naam: Marc Dierckx
Rijksregisternummer: 92.09.02-316.55 (ongeldig)
IBAN: 979931544554 (ongeldig)
```

**Input:**

```
Marc
Dierckx
92.09.02-316.55
979931544554
```

**Expected Output:**

```
Volledige naam: Marc Dierckx
92.09.02-316.55 (ongeldig)
979931544554 (ongeldig)
```

---

### Case 3

**Complete console output:**

```
Voornaam: Martine
Familienaam: De Winter
Rijksregisternummer: 92.11.10-678.61
IBAN: abcdefghijkl
Volledige naam: Martine De Winter
Rijksregisternummer: 92.11.10-678.61 (geldig)
IBAN: abcdefghijkl (ongeldig)
```

**Input:**

```
Martine
De Winter
92.11.10-678.61
abcdefghijkl
```

**Expected Output:**

```
Volledige naam: Martine De Winter
92.11.10-678.61 (geldig)
abcdefghijkl (ongeldig)
```

---

### Case 4

**Complete console output:**

```
Voornaam: Chantal
Familienaam: De Decker
Rijksregisternummer: 54.04.15-230.94
IBAN: 123
Volledige naam: Chantal De Decker
Rijksregisternummer: 54.04.15-230.94 (geldig)
IBAN: 123 (ongeldig)
```

**Input:**

```
Chantal
De Decker
54.04.15-230.94
123
```

**Expected Output:**

```
Volledige naam: Chantal De Decker
54.04.15-230.94 (geldig)
123 (ongeldig)
```

---

### Case 5

**Complete console output:**

```
Voornaam: Kristien
Familienaam: Stroobants
Rijksregisternummer: 93051822303
IBAN: 979-9315445-55
Volledige naam: Kristien Stroobants
Rijksregisternummer: 93051822303 (geldig)
IBAN: 979-9315445-55 (geldig)
```

**Input:**

```
Kristien
Stroobants
93051822303
979-9315445-55
```

**Expected Output:**

```
Volledige naam: Kristien Stroobants
93051822303 (geldig)
979-9315445-55 (geldig)
```

---

### Case 6

**Complete console output:**

```
Voornaam: Patrick
Familienaam: Leysen
Rijksregisternummer: 92.09.02-316.55
IBAN: 979931544554
Volledige naam: Patrick Leysen
Rijksregisternummer: 92.09.02-316.55 (ongeldig)
IBAN: 979931544554 (ongeldig)
```

**Input:**

```
Patrick
Leysen
92.09.02-316.55
979931544554
```

**Expected Output:**

```
Volledige naam: Patrick Leysen
92.09.02-316.55 (ongeldig)
979931544554 (ongeldig)
```

---

### Case 7

**Complete console output:**

```
Voornaam: Evelien
Familienaam: Claes
Rijksregisternummer: 93.07.19-415.18
IBAN: 979-9315445-54
Volledige naam: Evelien Claes
Rijksregisternummer: 93.07.19-415.18 (ongeldig)
IBAN: 979-9315445-54 (ongeldig)
```

**Input:**

```
Evelien
Claes
93.07.19-415.18
979-9315445-54
```

**Expected Output:**

```
Volledige naam: Evelien Claes
93.07.19-415.18 (ongeldig)
979-9315445-54 (ongeldig)
```

---

### Case 8

**Complete console output:**

```
Voornaam: Maxim
Familienaam: Vanneste
Rijksregisternummer: 93.05.18-223.03
IBAN: 123
Volledige naam: Maxim Vanneste
Rijksregisternummer: 93.05.18-223.03 (geldig)
IBAN: 123 (ongeldig)
```

**Input:**

```
Maxim
Vanneste
93.05.18-223.03
123
```

**Expected Output:**

```
Volledige naam: Maxim Vanneste
93.05.18-223.03 (geldig)
123 (ongeldig)
```

---

### Case 9

**Complete console output:**

```
Voornaam: Olivia
Familienaam: Maes
Rijksregisternummer: 92.09.02-316.55
IBAN: 979-9315445-54
Volledige naam: Olivia Maes
Rijksregisternummer: 92.09.02-316.55 (ongeldig)
IBAN: 979-9315445-54 (ongeldig)
```

**Input:**

```
Olivia
Maes
92.09.02-316.55
979-9315445-54
```

**Expected Output:**

```
Volledige naam: Olivia Maes
92.09.02-316.55 (ongeldig)
979-9315445-54 (ongeldig)
```

---

### Case 10

**Complete console output:**

```
Voornaam: Camille
Familienaam: Moerman
Rijksregisternummer: 93.07.19-415.18
IBAN: 979931544555
Volledige naam: Camille Moerman
Rijksregisternummer: 93.07.19-415.18 (ongeldig)
IBAN: 979931544555 (geldig)
```

**Input:**

```
Camille
Moerman
93.07.19-415.18
979931544555
```

**Expected Output:**

```
Volledige naam: Camille Moerman
93.07.19-415.18 (ongeldig)
979931544555 (geldig)
```

---

### Case 11

**Complete console output:**

```
Voornaam: Paul
Familienaam: Merckx
Rijksregisternummer: 93.07.19-415.18
IBAN: 123
Volledige naam: Paul Merckx
Rijksregisternummer: 93.07.19-415.18 (ongeldig)
IBAN: 123 (ongeldig)
```

**Input:**

```
Paul
Merckx
93.07.19-415.18
123
```

**Expected Output:**

```
Volledige naam: Paul Merckx
93.07.19-415.18 (ongeldig)
123 (ongeldig)
```

---

### Case 12

**Complete console output:**

```
Voornaam: Wendy
Familienaam: Thijs
Rijksregisternummer: 93.07.19-415.18
IBAN: 979-9315445-54
Volledige naam: Wendy Thijs
Rijksregisternummer: 93.07.19-415.18 (ongeldig)
IBAN: 979-9315445-54 (ongeldig)
```

**Input:**

```
Wendy
Thijs
93.07.19-415.18
979-9315445-54
```

**Expected Output:**

```
Volledige naam: Wendy Thijs
93.07.19-415.18 (ongeldig)
979-9315445-54 (ongeldig)
```

---

### Case 13

**Complete console output:**

```
Voornaam: Sander
Familienaam: Mahieu
Rijksregisternummer: 123
IBAN: 979931544554
Volledige naam: Sander Mahieu
Rijksregisternummer: 123 (ongeldig)
IBAN: 979931544554 (ongeldig)
```

**Input:**

```
Sander
Mahieu
123
979931544554
```

**Expected Output:**

```
Volledige naam: Sander Mahieu
123 (ongeldig)
979931544554 (ongeldig)
```

---

### Case 14

**Complete console output:**

```
Voornaam: Stefan
Familienaam: De Smet
Rijksregisternummer: 93.07.19-415.18
IBAN: 979931544555
Volledige naam: Stefan De Smet
Rijksregisternummer: 93.07.19-415.18 (ongeldig)
IBAN: 979931544555 (geldig)
```

**Input:**

```
Stefan
De Smet
93.07.19-415.18
979931544555
```

**Expected Output:**

```
Volledige naam: Stefan De Smet
93.07.19-415.18 (ongeldig)
979931544555 (geldig)
```

---

### Case 15

**Complete console output:**

```
Voornaam: Michiel
Familienaam: Janssens
Rijksregisternummer: 54.04.15-230.94
IBAN: 979-9315445-55
Volledige naam: Michiel Janssens
Rijksregisternummer: 54.04.15-230.94 (geldig)
IBAN: 979-9315445-55 (geldig)
```

**Input:**

```
Michiel
Janssens
54.04.15-230.94
979-9315445-55
```

**Expected Output:**

```
Volledige naam: Michiel Janssens
54.04.15-230.94 (geldig)
979-9315445-55 (geldig)
```

---
