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
Voornaam: Amina
Familienaam: Janssens
Rijksregisternummer: 93.07.19-415.18
IBAN: 979931544554
Volledige naam: Amina Janssens
Rijksregisternummer: 93.07.19-415.18 (ongeldig)
IBAN: 979931544554 (ongeldig)
```

**Input:**

```
Amina
Janssens
93.07.19-415.18
979931544554
```

**Expected Output:**

```
Volledige naam: Amina Janssens
93.07.19-415.18 (ongeldig)
979931544554 (ongeldig)
```

---

### Case 2

**Complete console output:**

```
Voornaam: 
Voornaam: Amina
Familienaam: 
Familienaam: Peeters
Rijksregisternummer: 93051822303
IBAN: 123
Volledige naam: Amina Peeters
Rijksregisternummer: 93051822303 (geldig)
IBAN: 123 (ongeldig)
```

**Input:**

```

Amina

Peeters
93051822303
123
```

**Expected Output:**

```
Volledige naam: Amina Peeters
93051822303 (geldig)
123 (ongeldig)
```

---

### Case 3

**Complete console output:**

```
Voornaam: Amina
Familienaam: Janssens
Rijksregisternummer: 92.09.02-316.55
IBAN: 123
Volledige naam: Amina Janssens
Rijksregisternummer: 92.09.02-316.55 (ongeldig)
IBAN: 123 (ongeldig)
```

**Input:**

```
Amina
Janssens
92.09.02-316.55
123
```

**Expected Output:**

```
Volledige naam: Amina Janssens
92.09.02-316.55 (ongeldig)
123 (ongeldig)
```

---

### Case 4

**Complete console output:**

```
Voornaam: Joeri
Familienaam: 
Familienaam: Lovelace
Rijksregisternummer: 92.09.02-316.55
IBAN: 979931544554
Volledige naam: Joeri Lovelace
Rijksregisternummer: 92.09.02-316.55 (ongeldig)
IBAN: 979931544554 (ongeldig)
```

**Input:**

```
Joeri

Lovelace
92.09.02-316.55
979931544554
```

**Expected Output:**

```
Volledige naam: Joeri Lovelace
92.09.02-316.55 (ongeldig)
979931544554 (ongeldig)
```

---

### Case 5

**Complete console output:**

```
Voornaam: Amina
Familienaam: Lovelace
Rijksregisternummer: 93.05.18-223.03
IBAN: 979-9315445-54
Volledige naam: Amina Lovelace
Rijksregisternummer: 93.05.18-223.03 (geldig)
IBAN: 979-9315445-54 (ongeldig)
```

**Input:**

```
Amina
Lovelace
93.05.18-223.03
979-9315445-54
```

**Expected Output:**

```
Volledige naam: Amina Lovelace
93.05.18-223.03 (geldig)
979-9315445-54 (ongeldig)
```

---

### Case 6

**Complete console output:**

```
Voornaam: Joeri
Familienaam: Peeters
Rijksregisternummer: 92.09.02-316.55
IBAN: 
IBAN: abcdefghijkl
Volledige naam: Joeri Peeters
Rijksregisternummer: 92.09.02-316.55 (ongeldig)
IBAN: abcdefghijkl (ongeldig)
```

**Input:**

```
Joeri
Peeters
92.09.02-316.55

abcdefghijkl
```

**Expected Output:**

```
Volledige naam: Joeri Peeters
92.09.02-316.55 (ongeldig)
abcdefghijkl (ongeldig)
```

---

### Case 7

**Complete console output:**

```
Voornaam: Amina
Familienaam: Peeters
Rijksregisternummer: 92.09.02-316.55
IBAN: abcdefghijkl
Volledige naam: Amina Peeters
Rijksregisternummer: 92.09.02-316.55 (ongeldig)
IBAN: abcdefghijkl (ongeldig)
```

**Input:**

```
Amina
Peeters
92.09.02-316.55
abcdefghijkl
```

**Expected Output:**

```
Volledige naam: Amina Peeters
92.09.02-316.55 (ongeldig)
abcdefghijkl (ongeldig)
```

---

### Case 8

**Complete console output:**

```
Voornaam: Noah
Familienaam: Verlooy
Rijksregisternummer: 92.09.02-316.55
IBAN: abcdefghijkl
Volledige naam: Noah Verlooy
Rijksregisternummer: 92.09.02-316.55 (ongeldig)
IBAN: abcdefghijkl (ongeldig)
```

**Input:**

```
Noah
Verlooy
92.09.02-316.55
abcdefghijkl
```

**Expected Output:**

```
Volledige naam: Noah Verlooy
92.09.02-316.55 (ongeldig)
abcdefghijkl (ongeldig)
```

---

### Case 9

**Complete console output:**

```
Voornaam: Amina
Familienaam: Janssens
Rijksregisternummer: 54.04.15-230.94
IBAN: 979-9315445-55
Volledige naam: Amina Janssens
Rijksregisternummer: 54.04.15-230.94 (geldig)
IBAN: 979-9315445-55 (geldig)
```

**Input:**

```
Amina
Janssens
54.04.15-230.94
979-9315445-55
```

**Expected Output:**

```
Volledige naam: Amina Janssens
54.04.15-230.94 (geldig)
979-9315445-55 (geldig)
```

---

### Case 10

**Complete console output:**

```
Voornaam: Sara
Familienaam: Lovelace
Rijksregisternummer: 92.09.02-316.55
IBAN: 
IBAN: abcdefghijkl
Volledige naam: Sara Lovelace
Rijksregisternummer: 92.09.02-316.55 (ongeldig)
IBAN: abcdefghijkl (ongeldig)
```

**Input:**

```
Sara
Lovelace
92.09.02-316.55

abcdefghijkl
```

**Expected Output:**

```
Volledige naam: Sara Lovelace
92.09.02-316.55 (ongeldig)
abcdefghijkl (ongeldig)
```

---

### Case 11

**Complete console output:**

```
Voornaam: Noah
Familienaam: Peeters
Rijksregisternummer: 
Rijksregisternummer: 93.07.19-415.18
IBAN: 123
Volledige naam: Noah Peeters
Rijksregisternummer: 93.07.19-415.18 (ongeldig)
IBAN: 123 (ongeldig)
```

**Input:**

```
Noah
Peeters

93.07.19-415.18
123
```

**Expected Output:**

```
Volledige naam: Noah Peeters
93.07.19-415.18 (ongeldig)
123 (ongeldig)
```

---

### Case 12

**Complete console output:**

```
Voornaam: Amina
Familienaam: 
Familienaam: Janssens
Rijksregisternummer: 93.07.19-415.18
IBAN: 979931544554
Volledige naam: Amina Janssens
Rijksregisternummer: 93.07.19-415.18 (ongeldig)
IBAN: 979931544554 (ongeldig)
```

**Input:**

```
Amina

Janssens
93.07.19-415.18
979931544554
```

**Expected Output:**

```
Volledige naam: Amina Janssens
93.07.19-415.18 (ongeldig)
979931544554 (ongeldig)
```

---

### Case 13

**Complete console output:**

```
Voornaam: Amina
Familienaam: Lovelace
Rijksregisternummer: 
Rijksregisternummer: 93.05.18-223.03
IBAN: 979-9315445-54
Volledige naam: Amina Lovelace
Rijksregisternummer: 93.05.18-223.03 (geldig)
IBAN: 979-9315445-54 (ongeldig)
```

**Input:**

```
Amina
Lovelace

93.05.18-223.03
979-9315445-54
```

**Expected Output:**

```
Volledige naam: Amina Lovelace
93.05.18-223.03 (geldig)
979-9315445-54 (ongeldig)
```

---

### Case 14

**Complete console output:**

```
Voornaam: Sara
Familienaam: Lovelace
Rijksregisternummer: 123
IBAN: 979-9315445-55
Volledige naam: Sara Lovelace
Rijksregisternummer: 123 (ongeldig)
IBAN: 979-9315445-55 (geldig)
```

**Input:**

```
Sara
Lovelace
123
979-9315445-55
```

**Expected Output:**

```
Volledige naam: Sara Lovelace
123 (ongeldig)
979-9315445-55 (geldig)
```

---

### Case 15

**Complete console output:**

```
Voornaam: Amina
Familienaam: Janssens
Rijksregisternummer: 93.07.19-415.18
IBAN: 979931544555
Volledige naam: Amina Janssens
Rijksregisternummer: 93.07.19-415.18 (ongeldig)
IBAN: 979931544555 (geldig)
```

**Input:**

```
Amina
Janssens
93.07.19-415.18
979931544555
```

**Expected Output:**

```
Volledige naam: Amina Janssens
93.07.19-415.18 (ongeldig)
979931544555 (geldig)
```

---
