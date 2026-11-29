# 03_02

## klassen

### TemperatuurConversies

![Klassediagram](svg/TemperatuurConversies.svg)

**Statische methode `ConverteerNaarGradenCelsius`**
Deze methode moet graden Celsius berekenen aan de hand van de meegegeven graden Fahrenheit.
De formule hiervoor is: `(<gradenFahrenheit> - 32) * 5 / 9`.
**Statische methode `ConverteerNaarGradenFahrenheit`**
Deze methode moet graden Fahrenheit berekenen aan de hand van de meegegeven graden Celsius.
De formule hiervoor is: `(<gradenCelsius> x 9 / 5) + 32`.

### Meting

![Klassediagram](svg/Meting.svg)

- Voorzie 3 constructors waarbij men de juiste gebruikt aan de hand van de beschikbare gegevens.
    - Een missende graden Fahrenheit zal berekend worden met de gegeven graden Celcius.
    - Een missend tijdstip zal ingevuld worden met het huidige moment

## Console applicatie
Bij het opstarten van het programma, worden respectievelijk het tijdstip, graden in Celsius en graden in Fahrenheit opgevraagd voor een meting. Bij het tijdstip en graden in Fahrenheit kan een lege waarde ingevuld worden. Bij graden in Celsius blijft de applicatie naar een waarde vragen tot een correct kommagetal ingevoerd wordt. Afhankelijk van de ingevulde gegevens word via de correcte contstructor een instantie van meting aangemaakt. Daarna worden de gegevens van de meting getoond.

Input:
```
Geef aantal graden Celcius: 5
Geef aantal graden Fahrenheit: 
Geef een tijdstip: 20/11/2022 12:30
```

Output:
```
Op 20/11/2022 12:30 werd er 5 graden Celsius en 41 graden Fahrenheit gemeten.
```

## Fuzz Test Cases

Below are the automatically generated input/output expectations.

---

### Case 1

**Complete console output:**

```
Geef aantal graden Celsius: geen getal
Geef aantal graden Celsius: 5,5
Geef aantal graden Fahrenheit: 
Geef een tijdstip: 2023-01-01T12:00:00
Op 01/01/2023 12:00:00 werd er 55 graden Celsius en 131 graden Fahrenheit gemeten.
```

**Input:**

```
geen getal
5,5

2023-01-01T12:00:00
```

**Expected Output:**

```
Op 01/01/2023 12:00:00 werd er 55 graden Celsius en 131 graden Fahrenheit gemeten.
```

---

### Case 2

**Complete console output:**

```
Geef aantal graden Celsius: geen getal
Geef aantal graden Celsius: 20
Geef aantal graden Fahrenheit: 32
Geef een tijdstip: 2023-01-01T12:00:00
Op 01/01/2023 12:00:00 werd er 20 graden Celsius en 32 graden Fahrenheit gemeten.
```

**Input:**

```
geen getal
20
32
2023-01-01T12:00:00
```

**Expected Output:**

```
Op 01/01/2023 12:00:00 werd er 20 graden Celsius en 32 graden Fahrenheit gemeten.
```

---

### Case 3

**Complete console output:**

```
Geef aantal graden Celsius: geen getal
Geef aantal graden Celsius: 100
Geef aantal graden Fahrenheit: 32
Geef een tijdstip: 2023-01-01T12:00:00
Op 01/01/2023 12:00:00 werd er 100 graden Celsius en 32 graden Fahrenheit gemeten.
```

**Input:**

```
geen getal
100
32
2023-01-01T12:00:00
```

**Expected Output:**

```
Op 01/01/2023 12:00:00 werd er 100 graden Celsius en 32 graden Fahrenheit gemeten.
```

---

### Case 4

**Complete console output:**

```
Geef aantal graden Celsius: geen getal
Geef aantal graden Celsius: 100
Geef aantal graden Fahrenheit: 212
Geef een tijdstip: 2022-11-22T12:30:00
Op 22/11/2022 12:30:00 werd er 100 graden Celsius en 212 graden Fahrenheit gemeten.
```

**Input:**

```
geen getal
100
212
2022-11-22T12:30:00
```

**Expected Output:**

```
Op 22/11/2022 12:30:00 werd er 100 graden Celsius en 212 graden Fahrenheit gemeten.
```

---

### Case 5

**Complete console output:**

```
Geef aantal graden Celsius: 0
Geef aantal graden Fahrenheit: 
Geef een tijdstip: 2022-11-22T12:30:00
Op 22/11/2022 12:30:00 werd er 0 graden Celsius en 32 graden Fahrenheit gemeten.
```

**Input:**

```
0

2022-11-22T12:30:00
```

**Expected Output:**

```
Op 22/11/2022 12:30:00 werd er 0 graden Celsius en 32 graden Fahrenheit gemeten.
```

---

### Case 6

**Complete console output:**

```
Geef aantal graden Celsius: 0
Geef aantal graden Fahrenheit: 0
Geef een tijdstip: 2023-01-01T12:00:00
Op 01/01/2023 12:00:00 werd er 0 graden Celsius en 0 graden Fahrenheit gemeten.
```

**Input:**

```
0
0
2023-01-01T12:00:00
```

**Expected Output:**

```
Op 01/01/2023 12:00:00 werd er 0 graden Celsius en 0 graden Fahrenheit gemeten.
```

---

### Case 7

**Complete console output:**

```
Geef aantal graden Celsius: 5
Geef aantal graden Fahrenheit: 
Geef een tijdstip: 2022-11-22T12:30:00
Op 22/11/2022 12:30:00 werd er 5 graden Celsius en 41 graden Fahrenheit gemeten.
```

**Input:**

```
5

2022-11-22T12:30:00
```

**Expected Output:**

```
Op 22/11/2022 12:30:00 werd er 5 graden Celsius en 41 graden Fahrenheit gemeten.
```

---

### Case 8

**Complete console output:**

```
Geef aantal graden Celsius: -0,5
Geef aantal graden Fahrenheit: 
Geef een tijdstip: 
Op 29/11/2026 15:59:22 werd er -5 graden Celsius en 23 graden Fahrenheit gemeten.
```

**Input:**

```
-0,5


```

**Expected Output:**

```
Op 29/11/2026 15:59:22 werd er -5 graden Celsius en 23 graden Fahrenheit gemeten.
```

---

### Case 9

**Complete console output:**

```
Geef aantal graden Celsius: 20
Geef aantal graden Fahrenheit: 
Geef een tijdstip: 2022-11-22T12:30:00
Op 22/11/2022 12:30:00 werd er 20 graden Celsius en 68 graden Fahrenheit gemeten.
```

**Input:**

```
20

2022-11-22T12:30:00
```

**Expected Output:**

```
Op 22/11/2022 12:30:00 werd er 20 graden Celsius en 68 graden Fahrenheit gemeten.
```

---

### Case 10

**Complete console output:**

```
Geef aantal graden Celsius: 5
Geef aantal graden Fahrenheit: 
Geef een tijdstip: 
Op 29/11/2026 15:59:22 werd er 5 graden Celsius en 41 graden Fahrenheit gemeten.
```

**Input:**

```
5


```

**Expected Output:**

```
Op 29/11/2026 15:59:22 werd er 5 graden Celsius en 41 graden Fahrenheit gemeten.
```

---

### Case 11

**Complete console output:**

```
Geef aantal graden Celsius: geen getal
Geef aantal graden Celsius: -40
Geef aantal graden Fahrenheit: 
Geef een tijdstip: 2022-11-22T12:30:00
Op 22/11/2022 12:30:00 werd er -40 graden Celsius en -40 graden Fahrenheit gemeten.
```

**Input:**

```
geen getal
-40

2022-11-22T12:30:00
```

**Expected Output:**

```
Op 22/11/2022 12:30:00 werd er -40 graden Celsius en -40 graden Fahrenheit gemeten.
```

---

### Case 12

**Complete console output:**

```
Geef aantal graden Celsius: geen getal
Geef aantal graden Celsius: 100
Geef aantal graden Fahrenheit: 
Geef een tijdstip: 2022-11-22T12:30:00
Op 22/11/2022 12:30:00 werd er 100 graden Celsius en 212 graden Fahrenheit gemeten.
```

**Input:**

```
geen getal
100

2022-11-22T12:30:00
```

**Expected Output:**

```
Op 22/11/2022 12:30:00 werd er 100 graden Celsius en 212 graden Fahrenheit gemeten.
```

---

### Case 13

**Complete console output:**

```
Geef aantal graden Celsius: geen getal
Geef aantal graden Celsius: 0
Geef aantal graden Fahrenheit: 
Geef een tijdstip: 2022-11-22T12:30:00
Op 22/11/2022 12:30:00 werd er 0 graden Celsius en 32 graden Fahrenheit gemeten.
```

**Input:**

```
geen getal
0

2022-11-22T12:30:00
```

**Expected Output:**

```
Op 22/11/2022 12:30:00 werd er 0 graden Celsius en 32 graden Fahrenheit gemeten.
```

---

### Case 14

**Complete console output:**

```
Geef aantal graden Celsius: geen getal
Geef aantal graden Celsius: 0
Geef aantal graden Fahrenheit: 
Geef een tijdstip: 
Op 29/11/2026 15:59:23 werd er 0 graden Celsius en 32 graden Fahrenheit gemeten.
```

**Input:**

```
geen getal
0


```

**Expected Output:**

```
Op 29/11/2026 15:59:23 werd er 0 graden Celsius en 32 graden Fahrenheit gemeten.
```

---

### Case 15

**Complete console output:**

```
Geef aantal graden Celsius: 5,5
Geef aantal graden Fahrenheit: 
Geef een tijdstip: 
Op 29/11/2026 15:59:23 werd er 55 graden Celsius en 131 graden Fahrenheit gemeten.
```

**Input:**

```
5,5


```

**Expected Output:**

```
Op 29/11/2026 15:59:23 werd er 55 graden Celsius en 131 graden Fahrenheit gemeten.
```

---
