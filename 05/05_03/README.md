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
Kies een optie:
1. Medewerker
2. Eigenaar
1
Geef de voornaam: 
Laurens
Geef de familienaam: 
Heylen
Geef het uurloon: 
17
Laurens Heylen verdient 2720 euro per maand.
```

**Input:**

```
1
Laurens
Heylen
17
```

**Expected Output:**

```
Laurens Heylen verdient 2720 euro per maand.
```

---

### Case 2

**Complete console output:**

```
Kies een optie:
1. Medewerker
2. Eigenaar
1
Geef de voornaam: 
Marianne
Geef de familienaam: 
Claes
Geef het uurloon: 
1
Marianne Claes verdient 160 euro per maand.
```

**Input:**

```
1
Marianne
Claes
1
```

**Expected Output:**

```
Marianne Claes verdient 160 euro per maand.
```

---

### Case 3

**Complete console output:**

```
Kies een optie:
1. Medewerker
2. Eigenaar
2
Geef de voornaam: 
Lucie
Geef de familienaam: 
Michiels
Geef het uurloon: 
11
Geef het vast inkomen: 
1500
Lucie Michiels verdient 3260 euro per maand. Dit is ook de eigenaar en daarom is het loon hoger.
```

**Input:**

```
2
Lucie
Michiels
11
1500
```

**Expected Output:**

```
Lucie Michiels verdient 3260 euro per maand. Dit is ook de eigenaar en daarom is het loon hoger.
```

---

### Case 4

**Complete console output:**

```
Kies een optie:
1. Medewerker
2. Eigenaar
2
Geef de voornaam: 
Tom
Geef de familienaam: 
Troch
Geef het uurloon: 
1
Geef het vast inkomen: 
2500
Tom Troch verdient 2660 euro per maand. Dit is ook de eigenaar en daarom is het loon hoger.
```

**Input:**

```
2
Tom
Troch
1
2500
```

**Expected Output:**

```
Tom Troch verdient 2660 euro per maand. Dit is ook de eigenaar en daarom is het loon hoger.
```

---

### Case 5

**Complete console output:**

```
Kies een optie:
1. Medewerker
2. Eigenaar
2
Geef de voornaam: 
Pieter
Geef de familienaam: 
Van den Bergh
Geef het uurloon: 
11
Geef het vast inkomen: 
500
Pieter Van den Bergh verdient 2260 euro per maand. Dit is ook de eigenaar en daarom is het loon hoger.
```

**Input:**

```
2
Pieter
Van den Bergh
11
500
```

**Expected Output:**

```
Pieter Van den Bergh verdient 2260 euro per maand. Dit is ook de eigenaar en daarom is het loon hoger.
```

---

### Case 6

**Complete console output:**

```
Kies een optie:
1. Medewerker
2. Eigenaar
1
Geef de voornaam: 
Kasper
Geef de familienaam: 
Huyghe
Geef het uurloon: 
17
Kasper Huyghe verdient 2720 euro per maand.
```

**Input:**

```
1
Kasper
Huyghe
17
```

**Expected Output:**

```
Kasper Huyghe verdient 2720 euro per maand.
```

---

### Case 7

**Complete console output:**

```
Kies een optie:
1. Medewerker
2. Eigenaar
2
Geef de voornaam: 
Willem
Geef de familienaam: 
Diallo
Geef het uurloon: 
17
Geef het vast inkomen: 
500
Willem Diallo verdient 3220 euro per maand. Dit is ook de eigenaar en daarom is het loon hoger.
```

**Input:**

```
2
Willem
Diallo
17
500
```

**Expected Output:**

```
Willem Diallo verdient 3220 euro per maand. Dit is ook de eigenaar en daarom is het loon hoger.
```

---

### Case 8

**Complete console output:**

```
Kies een optie:
1. Medewerker
2. Eigenaar
2
Geef de voornaam: 
Tim
Geef de familienaam: 
Smets
Geef het uurloon: 
25
Geef het vast inkomen: 
0
Tim Smets verdient 4000 euro per maand. Dit is ook de eigenaar en daarom is het loon hoger.
```

**Input:**

```
2
Tim
Smets
25
0
```

**Expected Output:**

```
Tim Smets verdient 4000 euro per maand. Dit is ook de eigenaar en daarom is het loon hoger.
```

---

### Case 9

**Complete console output:**

```
Kies een optie:
1. Medewerker
2. Eigenaar
1
Geef de voornaam: 
Sven
Geef de familienaam: 
Verschueren
Geef het uurloon: 
1
Sven Verschueren verdient 160 euro per maand.
```

**Input:**

```
1
Sven
Verschueren
1
```

**Expected Output:**

```
Sven Verschueren verdient 160 euro per maand.
```

---

### Case 10

**Complete console output:**

```
Kies een optie:
1. Medewerker
2. Eigenaar
1
Geef de voornaam: 
Christiaan
Geef de familienaam: 
Jansen
Geef het uurloon: 
0
Christiaan Jansen verdient 0 euro per maand.
```

**Input:**

```
1
Christiaan
Jansen
0
```

**Expected Output:**

```
Christiaan Jansen verdient 0 euro per maand.
```

---

### Case 11

**Complete console output:**

```
Kies een optie:
1. Medewerker
2. Eigenaar
1
Geef de voornaam: 
Lieve
Geef de familienaam: 
De Backer
Geef het uurloon: 
11
Lieve De Backer verdient 1760 euro per maand.
```

**Input:**

```
1
Lieve
De Backer
11
```

**Expected Output:**

```
Lieve De Backer verdient 1760 euro per maand.
```

---

### Case 12

**Complete console output:**

```
Kies een optie:
1. Medewerker
2. Eigenaar
2
Geef de voornaam: 
Eddy
Geef de familienaam: 
Dierickx
Geef het uurloon: 
1
Geef het vast inkomen: 
500
Eddy Dierickx verdient 660 euro per maand. Dit is ook de eigenaar en daarom is het loon hoger.
```

**Input:**

```
2
Eddy
Dierickx
1
500
```

**Expected Output:**

```
Eddy Dierickx verdient 660 euro per maand. Dit is ook de eigenaar en daarom is het loon hoger.
```

---
