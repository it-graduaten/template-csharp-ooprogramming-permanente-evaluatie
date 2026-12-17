# 12_01

## Klassen

### Overzicht

![Klassendiagram](svg/Overview.svg)

### KlantNietGevondenException

![Klassendiagram](svg/KlantNietGevondenException.svg)

**Constructor**

Geeft een tekstuele voorstelling van de Exception als volgt: `Klant met nummer <Klantnummer> bestaat niet.`. Maak hiervoor gebruik van constructor chaining.

### OngeldigBtwNummerException

![Klassendiagram](svg/OngeldigBtwNummerException.svg)

**Constructor**

Geeft een tekstuele voorstelling van de Exception als volgt: `Het BTW-nummer moet beginnen met BE.`. Maak hiervoor gebruik van constructor chaining.

### Klant

![Klassendiagram](svg/Klant.svg)

**Methode `ToString`**

Deze methode geeft een tekstuele voorstelling van het object als volgt:

```plaintext
<Klantnummer>
<Naam>
<Adres>
<Postcode> <Gemeente>
```

**Methode `Equals` en `GetHashCode`**

Deze methode vergelijkt twee objecten van de klasse `Klant` met elkaar. De objecten zijn gelijk als de klantnummers gelijk zijn.

### ZakelijkeKlant

![Klassendiagram](svg/ZakelijkeKlant.svg)

**Property `BtwNummer`**

Deze property bevat het BTW-nummer van de zakelijke klant. Dit gooit een `OngeldigBtwNummerException` wanneer het BTW-nummer niet begint met `BE`.

### FileOperations

![Klassendiagram](svg/FileOperations.svg)

**Methode `KlantenInlezen`**

Lees alle klanten uit het txt-bestand. Fouten die zich voordoen worden gelogd via de `FoutLoggen` methode.

**Methode `ZoekKlantViaNummer`**

Zoek een klant via het klantnummer. Gooi een `KlantNietGevondenException` wanneer de klant niet gevonden wordt.

**Methode `FoutLoggen`**

Log een foutmelding naar een txt-bestand. Volgende zaken van de exception worden weggeschreven: type, message en stacktrace.

## Console applicatie

Bij het opstarten van de applicatie krijgt de gebruiker een menu met de volgende opties:

```plaintext
0. Alle klanten
1. Klant zoeken
```

Bij het selecteren van `Alle klanten`, zullen alle klanten op het scherm getoond worden. Bij het selecteren van `Klant zoeken`, zal een nummer gevraagd worden aan de gebruiker. Vervolgens wordt deze klant dan getoond.

Indien de klant niet wordt gevonden, wordt een `KlantNietGevondenException` gegooid. Deze exception wordt opgevangen en de message wordt getoond aan de gebruiker.

## Fuzz Test Cases

Below are the automatically generated input/output expectations.

---

### Case 1

**Complete console output:**

```
Kies een optie:
0. Alle klanten
1. Klant zoeken
Maak een keuze: 
Geef het nummer van de klant: 
Klant met nummer 999 bestaat niet.
```

**Input:**

```
1
999
```

**Expected Output:**

```
Maak een keuze:
Geef het nummer van de klant:
Klant met nummer 999 bestaat niet.
```

---

### Case 2

**Complete console output:**

```
Kies een optie:
0. Alle klanten
1. Klant zoeken
Maak een keuze: 
Geef het nummer van de klant: 
Klant met nummer 999 bestaat niet.
```

**Input:**

```
1
999
```

**Expected Output:**

```
Maak een keuze:
Geef het nummer van de klant:
Klant met nummer 999 bestaat niet.
```

---

### Case 3

**Complete console output:**

```
Kies een optie:
0. Alle klanten
1. Klant zoeken
Maak een keuze: 
Geef het nummer van de klant: 
Klant met nummer 2147483647 bestaat niet.
```

**Input:**

```
1
2147483647
```

**Expected Output:**

```
Maak een keuze:
Geef het nummer van de klant:
Klant met nummer 2147483647 bestaat niet.
```

---

### Case 4

**Complete console output:**

```
Kies een optie:
0. Alle klanten
1. Klant zoeken
Maak een keuze: 
Geef het nummer van de klant: 
Klant met nummer 2147483647 bestaat niet.
```

**Input:**

```
1
2147483647
```

**Expected Output:**

```
Maak een keuze:
Geef het nummer van de klant:
Klant met nummer 2147483647 bestaat niet.
```

---

### Case 5

**Complete console output:**

```
Kies een optie:
0. Alle klanten
1. Klant zoeken
Maak een keuze: 
Geef het nummer van de klant: 
1003
Ronda Chavan
518 Comanche Dr.
27410 Greensboro
```

**Input:**

```
1
1003
```

**Expected Output:**

```
Maak een keuze:
Geef het nummer van de klant:
1003
Ronda Chavan
518 Comanche Dr.
27410 Greensboro
```

---

### Case 6

**Complete console output:**

```
Kies een optie:
0. Alle klanten
1. Klant zoeken
Maak een keuze: 
1. 1000
Andrew Antosca
485 Duane Terrace
48108 Ann Arbor
2. 1001
Barbara White
3400 Richmond Parkway #3423
06010 Bristol
3. 1002
Karl Vang
327 Franklin Street
55435 Edina
4. 1003
Ronda Chavan
518 Comanche Dr.
27410 Greensboro
5. 1004
Sam Carol
9379 N. Street
90806 Long Beach
```

**Input:**

```
0
```

**Expected Output:**

```
Maak een keuze:
1. 1000
Andrew Antosca
485 Duane Terrace
48108 Ann Arbor
2. 1001
Barbara White
3400 Richmond Parkway #3423
06010 Bristol
3. 1002
Karl Vang
327 Franklin Street
55435 Edina
4. 1003
Ronda Chavan
518 Comanche Dr.
27410 Greensboro
5. 1004
Sam Carol
9379 N. Street
90806 Long Beach
```

---

### Case 7

**Complete console output:**

```
Kies een optie:
0. Alle klanten
1. Klant zoeken
Maak een keuze: 
Geef het nummer van de klant: 
Klant met nummer 1005 bestaat niet.
```

**Input:**

```
1
1005
```

**Expected Output:**

```
Maak een keuze:
Geef het nummer van de klant:
Klant met nummer 1005 bestaat niet.
```

---

### Case 8

**Complete console output:**

```
Kies een optie:
0. Alle klanten
1. Klant zoeken
Maak een keuze: 
Geef het nummer van de klant: 
1004
Sam Carol
9379 N. Street
90806 Long Beach
```

**Input:**

```
1
1004
```

**Expected Output:**

```
Maak een keuze:
Geef het nummer van de klant:
1004
Sam Carol
9379 N. Street
90806 Long Beach
```

---

### Case 9

**Complete console output:**

```
Kies een optie:
0. Alle klanten
1. Klant zoeken
Maak een keuze: 
1. 1000
Andrew Antosca
485 Duane Terrace
48108 Ann Arbor
2. 1001
Barbara White
3400 Richmond Parkway #3423
06010 Bristol
3. 1002
Karl Vang
327 Franklin Street
55435 Edina
4. 1003
Ronda Chavan
518 Comanche Dr.
27410 Greensboro
5. 1004
Sam Carol
9379 N. Street
90806 Long Beach
```

**Input:**

```
0
```

**Expected Output:**

```
Maak een keuze:
1. 1000
Andrew Antosca
485 Duane Terrace
48108 Ann Arbor
2. 1001
Barbara White
3400 Richmond Parkway #3423
06010 Bristol
3. 1002
Karl Vang
327 Franklin Street
55435 Edina
4. 1003
Ronda Chavan
518 Comanche Dr.
27410 Greensboro
5. 1004
Sam Carol
9379 N. Street
90806 Long Beach
```

---

### Case 10

**Complete console output:**

```
Kies een optie:
0. Alle klanten
1. Klant zoeken
Maak een keuze: 
Geef het nummer van de klant: 
Klant met nummer 1 bestaat niet.
```

**Input:**

```
1
1
```

**Expected Output:**

```
Maak een keuze:
Geef het nummer van de klant:
Klant met nummer 1 bestaat niet.
```

---

### Case 11

**Complete console output:**

```
Kies een optie:
0. Alle klanten
1. Klant zoeken
Maak een keuze: 
Geef het nummer van de klant: 
1002
Karl Vang
327 Franklin Street
55435 Edina
```

**Input:**

```
1
1002
```

**Expected Output:**

```
Maak een keuze:
Geef het nummer van de klant:
1002
Karl Vang
327 Franklin Street
55435 Edina
```

---

### Case 12

**Complete console output:**

```
Kies een optie:
0. Alle klanten
1. Klant zoeken
Maak een keuze: 
Geef het nummer van de klant: 
Klant met nummer 1005 bestaat niet.
```

**Input:**

```
1
1005
```

**Expected Output:**

```
Maak een keuze:
Geef het nummer van de klant:
Klant met nummer 1005 bestaat niet.
```

---

### Case 13

**Complete console output:**

```
Kies een optie:
0. Alle klanten
1. Klant zoeken
Maak een keuze: 
Geef het nummer van de klant: 
1001
Barbara White
3400 Richmond Parkway #3423
06010 Bristol
```

**Input:**

```
1
1001
```

**Expected Output:**

```
Maak een keuze:
Geef het nummer van de klant:
1001
Barbara White
3400 Richmond Parkway #3423
06010 Bristol
```

---

### Case 14

**Complete console output:**

```
Kies een optie:
0. Alle klanten
1. Klant zoeken
Maak een keuze: 
1. 1000
Andrew Antosca
485 Duane Terrace
48108 Ann Arbor
2. 1001
Barbara White
3400 Richmond Parkway #3423
06010 Bristol
3. 1002
Karl Vang
327 Franklin Street
55435 Edina
4. 1003
Ronda Chavan
518 Comanche Dr.
27410 Greensboro
5. 1004
Sam Carol
9379 N. Street
90806 Long Beach
```

**Input:**

```
0
```

**Expected Output:**

```
Maak een keuze:
1. 1000
Andrew Antosca
485 Duane Terrace
48108 Ann Arbor
2. 1001
Barbara White
3400 Richmond Parkway #3423
06010 Bristol
3. 1002
Karl Vang
327 Franklin Street
55435 Edina
4. 1003
Ronda Chavan
518 Comanche Dr.
27410 Greensboro
5. 1004
Sam Carol
9379 N. Street
90806 Long Beach
```

---

### Case 15

**Complete console output:**

```
Kies een optie:
0. Alle klanten
1. Klant zoeken
Maak een keuze: 
Geef het nummer van de klant: 
Klant met nummer 999 bestaat niet.
```

**Input:**

```
1
999
```

**Expected Output:**

```
Maak een keuze:
Geef het nummer van de klant:
Klant met nummer 999 bestaat niet.
```

---
