# 03_00

## klasse

### FileOperations

![Klassediagram](svg/FileOperations.svg)

**Statische property `BestandStudenten`**
Dit attribuut bevat de bestandsnaam waaruit de studenten kunnen uitgelezen worden. De waarde is "studenten.txt". Voorzie dat dit bestand in je project is opgenomen.

**Statische property `BestandScores`**
Dit attribuut bevat de bestandsnaam waaruit de scores kunnen uitgelezen worden. De waarde is "scores.txt". Voorzie dat dit bestand in je project is opgenomen.

**Statische methode `StudentenLezen`**
Deze methode zal de studenten uitlezen aan de hand van de bestandsnaam via het statische attriubuut BestandStudenten.

**Statische methode `ScoresLezen`**
Deze methode zal de scores uitlezen aan de hand van de bestandsnaam via het statische attriubuut BestandScores.

## Console applicatie
*Maak gebruik van bestanden ``studenten.txt` en `scores.txt`*

Bij het opstarten van de applicatie krijgt de gebruiker een menu met opties waaruit deze kan kiezen.

Bij het ingeven van een 0 of 1 krijgt de gebruiker een lijst met de studenten of scores die uit de respectievelijke bestanden gehaald worden door de methodes van FileOperations.
Bij het ingeven van een 2 krijgt de gebruiker een lijst te zien waarbij de studenten en scores gecombineerd worden. Je kan hier dezelfde index voor gebruiken in beide lijsten.
Een regel ziet er als volgt uit: <student> (<score>)

### Voorbeelden:

Input:
```
Opties
------

0. Studenten
1. Scores
2. Studenten met scores

Geef een keuze: 0
```


Output:
```
Studenten
---------

Jan klaas
Koen Vermeulen
Vince Gijs
Goedele Dekkers
Dries Hendriks
Charlotte Van Leeuwen
Sara Bos
```

Input:
```
Opties
------

0. Studenten
1. Scores
2. Studenten met scores

Geef een keuze: 2
```

Output:
```
Studenten met scores
---------

Jan klaas (14)
Koen Vermeulen (15)
Vince Gijs (20)
Goedele Dekkers (8)
Dries Hendriks (12)
Charlotte Van Leeuwen (4)
Sara Bos (1)
```

## Fuzz Test Cases

Below are the automatically generated input/output expectations.

---

### Case 1

**Complete console output:**

```
0 Studenten/n1 Scores/n2 Studenten met scores/n
Geef een keuze: 1
14/n15/n20/n8/n12/n4/n1/n
```

**Input:**

```
1
```

**Expected Output:**

```
0 Studenten/n1 Scores/n2 Studenten met scores/n
14/n15/n20/n8/n12/n4/n1/n
```

---

### Case 2

**Complete console output:**

```
0 Studenten/n1 Scores/n2 Studenten met scores/n
Geef een keuze: 0
Jan klaas/nKoen Vermeulen/nVince Gijs/nGoedele Dekkers/nDries Hendriks/nCharlotte Van Leeuwen/nSara Bos/n
```

**Input:**

```
0
```

**Expected Output:**

```
0 Studenten/n1 Scores/n2 Studenten met scores/n
Jan klaas/nKoen Vermeulen/nVince Gijs/nGoedele Dekkers/nDries Hendriks/nCharlotte Van Leeuwen/nSara Bos/n
```

---

### Case 3

**Complete console output:**

```
0 Studenten/n1 Scores/n2 Studenten met scores/n
Geef een keuze: 2
Jan klaas (14)/nKoen Vermeulen (15)/nVince Gijs (20)/nGoedele Dekkers (8)/nDries Hendriks (12)/nCharlotte Van Leeuwen (4)/nSara Bos (1)/n
```

**Input:**

```
2
```

**Expected Output:**

```
0 Studenten/n1 Scores/n2 Studenten met scores/n
Jan klaas (14)/nKoen Vermeulen (15)/nVince Gijs (20)/nGoedele Dekkers (8)/nDries Hendriks (12)/nCharlotte Van Leeuwen (4)/nSara Bos (1)/n
```

---

### Case 4

**Complete console output:**

```
0 Studenten/n1 Scores/n2 Studenten met scores/n
Geef een keuze: 1
14/n15/n20/n8/n12/n4/n1/n
```

**Input:**

```
1
```

**Expected Output:**

```
0 Studenten/n1 Scores/n2 Studenten met scores/n
14/n15/n20/n8/n12/n4/n1/n
```

---

### Case 5

**Complete console output:**

```
0 Studenten/n1 Scores/n2 Studenten met scores/n
Geef een keuze: 0
Jan klaas/nKoen Vermeulen/nVince Gijs/nGoedele Dekkers/nDries Hendriks/nCharlotte Van Leeuwen/nSara Bos/n
```

**Input:**

```
0
```

**Expected Output:**

```
0 Studenten/n1 Scores/n2 Studenten met scores/n
Jan klaas/nKoen Vermeulen/nVince Gijs/nGoedele Dekkers/nDries Hendriks/nCharlotte Van Leeuwen/nSara Bos/n
```

---

### Case 6

**Complete console output:**

```
0 Studenten/n1 Scores/n2 Studenten met scores/n
Geef een keuze: 2
Jan klaas (14)/nKoen Vermeulen (15)/nVince Gijs (20)/nGoedele Dekkers (8)/nDries Hendriks (12)/nCharlotte Van Leeuwen (4)/nSara Bos (1)/n
```

**Input:**

```
2
```

**Expected Output:**

```
0 Studenten/n1 Scores/n2 Studenten met scores/n
Jan klaas (14)/nKoen Vermeulen (15)/nVince Gijs (20)/nGoedele Dekkers (8)/nDries Hendriks (12)/nCharlotte Van Leeuwen (4)/nSara Bos (1)/n
```

---

### Case 7

**Complete console output:**

```
0 Studenten/n1 Scores/n2 Studenten met scores/n
Geef een keuze: 0
Jan klaas/nKoen Vermeulen/nVince Gijs/nGoedele Dekkers/nDries Hendriks/nCharlotte Van Leeuwen/nSara Bos/n
```

**Input:**

```
0
```

**Expected Output:**

```
0 Studenten/n1 Scores/n2 Studenten met scores/n
Jan klaas/nKoen Vermeulen/nVince Gijs/nGoedele Dekkers/nDries Hendriks/nCharlotte Van Leeuwen/nSara Bos/n
```

---

### Case 8

**Complete console output:**

```
0 Studenten/n1 Scores/n2 Studenten met scores/n
Geef een keuze: 0
Jan klaas/nKoen Vermeulen/nVince Gijs/nGoedele Dekkers/nDries Hendriks/nCharlotte Van Leeuwen/nSara Bos/n
```

**Input:**

```
0
```

**Expected Output:**

```
0 Studenten/n1 Scores/n2 Studenten met scores/n
Jan klaas/nKoen Vermeulen/nVince Gijs/nGoedele Dekkers/nDries Hendriks/nCharlotte Van Leeuwen/nSara Bos/n
```

---

### Case 9

**Complete console output:**

```
0 Studenten/n1 Scores/n2 Studenten met scores/n
Geef een keuze: 0
Jan klaas/nKoen Vermeulen/nVince Gijs/nGoedele Dekkers/nDries Hendriks/nCharlotte Van Leeuwen/nSara Bos/n
```

**Input:**

```
0
```

**Expected Output:**

```
0 Studenten/n1 Scores/n2 Studenten met scores/n
Jan klaas/nKoen Vermeulen/nVince Gijs/nGoedele Dekkers/nDries Hendriks/nCharlotte Van Leeuwen/nSara Bos/n
```

---

### Case 10

**Complete console output:**

```
0 Studenten/n1 Scores/n2 Studenten met scores/n
Geef een keuze: 0
Jan klaas/nKoen Vermeulen/nVince Gijs/nGoedele Dekkers/nDries Hendriks/nCharlotte Van Leeuwen/nSara Bos/n
```

**Input:**

```
0
```

**Expected Output:**

```
0 Studenten/n1 Scores/n2 Studenten met scores/n
Jan klaas/nKoen Vermeulen/nVince Gijs/nGoedele Dekkers/nDries Hendriks/nCharlotte Van Leeuwen/nSara Bos/n
```

---

### Case 11

**Complete console output:**

```
0 Studenten/n1 Scores/n2 Studenten met scores/n
Geef een keuze: 1
14/n15/n20/n8/n12/n4/n1/n
```

**Input:**

```
1
```

**Expected Output:**

```
0 Studenten/n1 Scores/n2 Studenten met scores/n
14/n15/n20/n8/n12/n4/n1/n
```

---

### Case 12

**Complete console output:**

```
0 Studenten/n1 Scores/n2 Studenten met scores/n
Geef een keuze: abc
Geef een keuze: 1
14/n15/n20/n8/n12/n4/n1/n
```

**Input:**

```
abc
1
```

**Expected Output:**

```
0 Studenten/n1 Scores/n2 Studenten met scores/n
14/n15/n20/n8/n12/n4/n1/n
```

---

### Case 13

**Complete console output:**

```
0 Studenten/n1 Scores/n2 Studenten met scores/n
Geef een keuze: 1
14/n15/n20/n8/n12/n4/n1/n
```

**Input:**

```
1
```

**Expected Output:**

```
0 Studenten/n1 Scores/n2 Studenten met scores/n
14/n15/n20/n8/n12/n4/n1/n
```

---

### Case 14

**Complete console output:**

```
0 Studenten/n1 Scores/n2 Studenten met scores/n
Geef een keuze: 2
Jan klaas (14)/nKoen Vermeulen (15)/nVince Gijs (20)/nGoedele Dekkers (8)/nDries Hendriks (12)/nCharlotte Van Leeuwen (4)/nSara Bos (1)/n
```

**Input:**

```
2
```

**Expected Output:**

```
0 Studenten/n1 Scores/n2 Studenten met scores/n
Jan klaas (14)/nKoen Vermeulen (15)/nVince Gijs (20)/nGoedele Dekkers (8)/nDries Hendriks (12)/nCharlotte Van Leeuwen (4)/nSara Bos (1)/n
```

---

### Case 15

**Complete console output:**

```
0 Studenten/n1 Scores/n2 Studenten met scores/n
Geef een keuze: 2
Jan klaas (14)/nKoen Vermeulen (15)/nVince Gijs (20)/nGoedele Dekkers (8)/nDries Hendriks (12)/nCharlotte Van Leeuwen (4)/nSara Bos (1)/n
```

**Input:**

```
2
```

**Expected Output:**

```
0 Studenten/n1 Scores/n2 Studenten met scores/n
Jan klaas (14)/nKoen Vermeulen (15)/nVince Gijs (20)/nGoedele Dekkers (8)/nDries Hendriks (12)/nCharlotte Van Leeuwen (4)/nSara Bos (1)/n
```

---
