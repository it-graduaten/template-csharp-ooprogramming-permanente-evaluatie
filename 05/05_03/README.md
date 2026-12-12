# 05_03

Maak een applicatie die het mogelijk maakt voor een winkelier om te berekenen wat zijn eigen inkomen is en dat van zijn medewerkers. Bekijk de voorbeelden voor de correcte werking. Het maandloon wordt berekend op basis van een werkweek van 40 uur, waarbij een maand 4 weken telt.

![Klassediagram](svg/Overview.svg)

![Klassediagram](svg/Eigenaar.svg)

![Klassediagram](svg/Medewerker.svg)

## Fuzz Test Cases

Below are the automatically generated input/output expectations.

---

### Case 1

**Complete console output:**

```
Kies een medewerker:
1. 2
Medewerker
2. Joren
Eigenaar
Geef de voornaam: Lovelace
Geef de familienaam: 11
Geef het uurloon: Geef het vast inkomen: Joren Lovelace verdient 4260 euro per maand. 2500
Dit is ook de eigenaar en daarom is het loon hoger.
```

**Input:**

```
2
Joren
Lovelace
11
2500
```

**Expected Output:**

```
Kies een medewerker:
Medewerker
Eigenaar
Dit is ook de eigenaar en daarom is het loon hoger.
```

---

### Case 2

**Complete console output:**

```
Kies een medewerker:
1. 2
Medewerker
2. Mia
Eigenaar
Geef de voornaam: Lovelace
Geef de familienaam: 0
Geef het uurloon: Geef het vast inkomen: Mia Lovelace verdient 1500 euro per maand. 1500
Dit is ook de eigenaar en daarom is het loon hoger.
```

**Input:**

```
2
Mia
Lovelace
0
1500
```

**Expected Output:**

```
Kies een medewerker:
Medewerker
Eigenaar
Dit is ook de eigenaar en daarom is het loon hoger.
```

---

### Case 3

**Complete console output:**

```
Kies een medewerker:
1. 1
Medewerker
2. Joren
Eigenaar
Geef de voornaam: De Smet
Geef de familienaam: 17
Geef het uurloon: Joren De Smet verdient 2720 euro per maand.
```

**Input:**

```
1
Joren
De Smet
17
```

**Expected Output:**

```
Kies een medewerker:
Medewerker
Eigenaar
Joren De Smet verdient 2720 euro per maand.
```

---

### Case 4

**Complete console output:**

```
Kies een medewerker:
1. 1
Medewerker
2. Ada
Eigenaar
Geef de voornaam: De Smet
Geef de familienaam: 1
Geef het uurloon: Ada De Smet verdient 160 euro per maand.
```

**Input:**

```
1
Ada
De Smet
1
```

**Expected Output:**

```
Kies een medewerker:
Medewerker
Eigenaar
Ada De Smet verdient 160 euro per maand.
```

---

### Case 5

**Complete console output:**

```
Kies een medewerker:
1. 1
Medewerker
2. Ada
Eigenaar
Geef de voornaam: Synaeve
Geef de familienaam: 17
Geef het uurloon: Ada Synaeve verdient 2720 euro per maand.
```

**Input:**

```
1
Ada
Synaeve
17
```

**Expected Output:**

```
Kies een medewerker:
Medewerker
Eigenaar
Ada Synaeve verdient 2720 euro per maand.
```

---

### Case 6

**Complete console output:**

```
Kies een medewerker:
1. 1
Medewerker
2. Noor
Eigenaar
Geef de voornaam: Synaeve
Geef de familienaam: 0
Geef het uurloon: Noor Synaeve verdient 0 euro per maand.
```

**Input:**

```
1
Noor
Synaeve
0
```

**Expected Output:**

```
Kies een medewerker:
Medewerker
Eigenaar
Noor Synaeve verdient 0 euro per maand.
```

---

### Case 7

**Complete console output:**

```
Kies een medewerker:
1. 2
Medewerker
2. Ada
Eigenaar
Geef de voornaam: Peeters
Geef de familienaam: 25
Geef het uurloon: Geef het vast inkomen: Ada Peeters verdient 5500 euro per maand. 1500
Dit is ook de eigenaar en daarom is het loon hoger.
```

**Input:**

```
2
Ada
Peeters
25
1500
```

**Expected Output:**

```
Kies een medewerker:
Medewerker
Eigenaar
Dit is ook de eigenaar en daarom is het loon hoger.
```

---

### Case 8

**Complete console output:**

```
Kies een medewerker:
1. 1
Medewerker
2. Noor
Eigenaar
Geef de voornaam: Synaeve
Geef de familienaam: 25
Geef het uurloon: Noor Synaeve verdient 4000 euro per maand.
```

**Input:**

```
1
Noor
Synaeve
25
```

**Expected Output:**

```
Kies een medewerker:
Medewerker
Eigenaar
Noor Synaeve verdient 4000 euro per maand.
```

---

### Case 9

**Complete console output:**

```
Kies een medewerker:
1. 2
Medewerker
2. Joren
Eigenaar
Geef de voornaam: Lovelace
Geef de familienaam: 0
Geef het uurloon: Geef het vast inkomen: Joren Lovelace verdient 0 euro per maand. 0
Dit is ook de eigenaar en daarom is het loon hoger.
```

**Input:**

```
2
Joren
Lovelace
0
0
```

**Expected Output:**

```
Kies een medewerker:
Medewerker
Eigenaar
Dit is ook de eigenaar en daarom is het loon hoger.
```

---

### Case 10

**Complete console output:**

```
Kies een medewerker:
1. 1
Medewerker
2. Noor
Eigenaar
Geef de voornaam: Lovelace
Geef de familienaam: 17
Geef het uurloon: Noor Lovelace verdient 2720 euro per maand.
```

**Input:**

```
1
Noor
Lovelace
17
```

**Expected Output:**

```
Kies een medewerker:
Medewerker
Eigenaar
Noor Lovelace verdient 2720 euro per maand.
```

---

### Case 11

**Complete console output:**

```
Kies een medewerker:
1. 2
Medewerker
2. Ada
Eigenaar
Geef de voornaam: Lovelace
Geef de familienaam: 25
Geef het uurloon: Geef het vast inkomen: Ada Lovelace verdient 5500 euro per maand. 1500
Dit is ook de eigenaar en daarom is het loon hoger.
```

**Input:**

```
2
Ada
Lovelace
25
1500
```

**Expected Output:**

```
Kies een medewerker:
Medewerker
Eigenaar
Dit is ook de eigenaar en daarom is het loon hoger.
```

---

### Case 12

**Complete console output:**

```
Kies een medewerker:
1. 1
Medewerker
2. Joren
Eigenaar
Geef de voornaam: De Smet
Geef de familienaam: 0
Geef het uurloon: Joren De Smet verdient 0 euro per maand.
```

**Input:**

```
1
Joren
De Smet
0
```

**Expected Output:**

```
Kies een medewerker:
Medewerker
Eigenaar
Joren De Smet verdient 0 euro per maand.
```

---
