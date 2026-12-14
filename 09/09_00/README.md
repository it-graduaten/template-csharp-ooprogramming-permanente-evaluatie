# 09_00

## Klassen

### Overzicht

![Klassediagram](svg/Overview.svg)

### Auto

**Methode `Equals`**

Een auto is gelijk aan een andere auto als ze beiden van het type `Auto` zijn en hetzelfde chassisnummer hebben.

**Methode `ToString`**

De methode `ToString` geeft een string terug: `De <Merk> met chassisnummer <Chassisnummer> heeft volgende kenmerken: <Motor>.`

### Motor

**Methode `ToString`**

De methode `ToString` geeft een string terug: `Cilinderinhoud: <Cilinderinhoud> - Pk: <Pk>`

## Console applicatie

Bij het opstarten van de applicatie krijgt de gebruiker een menu met de volgende opties:

1. Auto toevoegen
2. Auto verwijderen
3. Afsluiten
   
Bij het selecteren van `Auto toevoegen` vraagt het programma alle gegevens voor een object van een auto met een motor aan te maken (Chassisnummer, Merk, Cilinderinhoud en aantal PK). Indien dit een auto is die nog niet in de lijst bestaat, zal deze toegevoegd worden aan de lijst.

Bij het selecteren van `Auto verwijderen` vraagt het programma het chassisnummer om deze in de lijst te kunnen zoeken. Indien dit een auto is die in de lijst bestaat, zal deze verwijderd worden uit de lijst.

Na het toevoegen of verwijderen van een auto, zal een overzicht van alle auto's in de lijst getoond worden.

Zolang optie 3 niet geselecteerd wordt, zal het programma blijven vragen om een nieuwe keuze op te geven na het toevoegen of verwijderen van een auto.

## Fuzz Test Cases

Below are the automatically generated input/output expectations.

---

### Case 1

**Complete console output:**

```
Er zijn nog geen auto's.

Kies een optie:
1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
3
```

**Input:**

```
3
1
1-XYZ-456
Audi
4
96
3
```

**Expected Output:**

```
Er zijn nog geen auto's.
```

---

### Case 2

**Complete console output:**

```
Er zijn nog geen auto's.

Kies een optie:
1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
1
Geef het chassisnummer: 2-ABC-123
Geef het merk: BMW
Geef de cilinderinhoud: 4
Geef het aantal pk: 95
1. De BMW met chassisnummer 2-ABC-123 heeft de volgende kenmerken:
Cilinderinhoud: 4 - Pk: 95

Kies een optie:
1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
1
Geef het chassisnummer: 2-DEF-789
Geef het merk: Mercedes
Geef de cilinderinhoud: 4
Geef het aantal pk: 142
1. De BMW met chassisnummer 2-ABC-123 heeft de volgende kenmerken:
Cilinderinhoud: 4 - Pk: 95
2. De Mercedes met chassisnummer 2-DEF-789 heeft de volgende kenmerken:
Cilinderinhoud: 4 - Pk: 142

Kies een optie:
1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
3
```

**Input:**

```
1
2-ABC-123
BMW
4
95
1
2-DEF-789
Mercedes
4
142
3
```

**Expected Output:**

```
Er zijn nog geen auto's.
1. De BMW met chassisnummer 2-ABC-123 heeft de volgende kenmerken:
Cilinderinhoud: 4 - Pk: 95
1. De BMW met chassisnummer 2-ABC-123 heeft de volgende kenmerken:
Cilinderinhoud: 4 - Pk: 95
2. De Mercedes met chassisnummer 2-DEF-789 heeft de volgende kenmerken:
Cilinderinhoud: 4 - Pk: 142
```

---

### Case 3

**Complete console output:**

```
Er zijn nog geen auto's.

Kies een optie:
1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
2
Geef het chassisnummer: 1-XYZ-456
Er zijn nog geen auto's.

Kies een optie:
1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
2
Geef het chassisnummer: 2-ABC-123
Er zijn nog geen auto's.

Kies een optie:
1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
3
```

**Input:**

```
2
1-XYZ-456
2
2-ABC-123
3
1
2-ABC-123
BMW
2
120
3
3
```

**Expected Output:**

```
Er zijn nog geen auto's.
Er zijn nog geen auto's.
Er zijn nog geen auto's.
```

---

### Case 4

**Complete console output:**

```
Er zijn nog geen auto's.

Kies een optie:
1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
2
Geef het chassisnummer: 2-ABC-123
Er zijn nog geen auto's.

Kies een optie:
1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
2
Geef het chassisnummer: 2-ABC-123
Er zijn nog geen auto's.

Kies een optie:
1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
3
```

**Input:**

```
2
2-ABC-123
2
2-ABC-123
3
```

**Expected Output:**

```
Er zijn nog geen auto's.
Er zijn nog geen auto's.
Er zijn nog geen auto's.
```

---

### Case 5

**Complete console output:**

```
Er zijn nog geen auto's.

Kies een optie:
1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
3
```

**Input:**

```
3
3
```

**Expected Output:**

```
Er zijn nog geen auto's.
```

---
