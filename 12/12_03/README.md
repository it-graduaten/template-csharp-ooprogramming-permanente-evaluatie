# 12_03

## Klassen

![Klassendiagram](svg/Calculations.svg)

**Methode `DivideNumbers`**

- Voert de deling uit van het dividend door de divisor.
- Genereert een `DivideByZeroException` als de divisor nul is.

**Methode `CalculateSquareRoot`**

- Berekent de vierkantswortel van het opgegeven getal.
- Genereert een `ArithmeticException` als het opgegeven getal negatief is.

## Console applicatie

Vraag de gebruiker om 2 getallen in te geven. Deze getallen mogen kommagetallen zijn met minimum -100 en maximum 100. Bereken volgende resultaten en toon deze aan de gebruiker: de deling van de 2 getallen en het resultaat van de vierkantswortel van deze deling. Indien er zich een exception voordoet tijdens de berekening, toon je de message van de exception aan de gebruiker. Behandel volgende exceptions:

- `DivideByZeroException`
- `ArithmeticException`
- `FormatException`
- `Exception`

## Voorbeelden

```plaintext
Enter the first number: 16
Enter the second number: 4
Result: 4     
Square root: 2
```

```plaintext
Enter the first number: 16
Enter the second number: 0
Error: Division by zero is not allowed
```

## Fuzz Test Cases

Below are the automatically generated input/output expectations.

---

### Case 1

**Complete console output:**

```
Enter the first number: 
Enter the second number: 
Arithmetic Error: Cannot calculate square root of a negative number.
```

**Input:**

```
-16
4
```

**Expected Output:**

```
Enter the first number:
Enter the second number:
Arithmetic Error: Cannot calculate square root of a negative number.
```

---

### Case 2

**Complete console output:**

```
Enter the first number: 
Enter the second number: 
Arithmetic Error: Cannot calculate square root of a negative number.
```

**Input:**

```
25e-2
-5e-1
```

**Expected Output:**

```
Enter the first number:
Enter the second number:
Arithmetic Error: Cannot calculate square root of a negative number.
```

---

### Case 3

**Complete console output:**

```
Enter the first number: 
Enter the second number: 
Result: -0
Square root: -0
```

**Input:**

```
0
-100
```

**Expected Output:**

```
Enter the first number:
Enter the second number:
Result: -0
Square root: -0
```

---

### Case 4

**Complete console output:**

```
Enter the first number: 
Enter the second number: 
Result: 0
Square root: 0
```

**Input:**

```
0
25e-2
```

**Expected Output:**

```
Enter the first number:
Enter the second number:
Result: 0
Square root: 0
```

---

### Case 5

**Complete console output:**

```
Enter the first number: 
Enter the second number: 
Result: 64
Square root: 8
```

**Input:**

```
16
25e-2
```

**Expected Output:**

```
Enter the first number:
Enter the second number:
Result: 64
Square root: 8
```

---

### Case 6

**Complete console output:**

```
Enter the first number: 
Enter the second number: 
Result: 0
Square root: 0
```

**Input:**

```
0
25e-2
```

**Expected Output:**

```
Enter the first number:
Enter the second number:
Result: 0
Square root: 0
```

---

### Case 7

**Complete console output:**

```
Enter the first number: 
Enter the second number: 
Arithmetic Error: Cannot calculate square root of a negative number.
```

**Input:**

```
25e-2
-4
```

**Expected Output:**

```
Enter the first number:
Enter the second number:
Arithmetic Error: Cannot calculate square root of a negative number.
```

---

### Case 8

**Complete console output:**

```
Enter the first number: 
Enter the second number: 
Result: 9
Square root: 3
```

**Input:**

```
225e-2
25e-2
```

**Expected Output:**

```
Enter the first number:
Enter the second number:
Result: 9
Square root: 3
```

---

### Case 9

**Complete console output:**

```
Enter the first number: 
Enter the second number: 
Result: 0,0025
Square root: 0,05
```

**Input:**

```
25e-2
100
```

**Expected Output:**

```
Enter the first number:
Enter the second number:
Result: 0,0025
Square root: 0,05
```

---

### Case 10

**Complete console output:**

```
Enter the first number: 
Enter the second number: 
Arithmetic Error: Cannot calculate square root of a negative number.
```

**Input:**

```
25e-2
-4
```

**Expected Output:**

```
Enter the first number:
Enter the second number:
Arithmetic Error: Cannot calculate square root of a negative number.
```

---

### Case 11

**Complete console output:**

```
Enter the first number: 
Enter the second number: 
Result: 0,16
Square root: 0,4
```

**Input:**

```
-16
-100
```

**Expected Output:**

```
Enter the first number:
Enter the second number:
Result: 0,16
Square root: 0,4
```

---

### Case 12

**Complete console output:**

```
Enter the first number: 
Enter the second number: 
Arithmetic Error: Cannot calculate square root of a negative number.
```

**Input:**

```
-100
100
```

**Expected Output:**

```
Enter the first number:
Enter the second number:
Arithmetic Error: Cannot calculate square root of a negative number.
```

---

### Case 13

**Complete console output:**

```
Enter the first number: 
Enter the second number: 
Arithmetic Error: Cannot calculate square root of a negative number.
```

**Input:**

```
16
-100
```

**Expected Output:**

```
Enter the first number:
Enter the second number:
Arithmetic Error: Cannot calculate square root of a negative number.
```

---

### Case 14

**Complete console output:**

```
Enter the first number: 
Enter the second number: 
Error: Division by zero is not allowed.
```

**Input:**

```
-225e-2
0
```

**Expected Output:**

```
Enter the first number:
Enter the second number:
Error: Division by zero is not allowed.
```

---

### Case 15

**Complete console output:**

```
Enter the first number: 
Enter the second number: 
Error: Division by zero is not allowed.
```

**Input:**

```
25e-2
0
```

**Expected Output:**

```
Enter the first number:
Enter the second number:
Error: Division by zero is not allowed.
```

---
