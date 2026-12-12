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
Jouw auto's
-----------
Er zijn nog geen auto's.

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
2
Geef het chassisnummer: 0009-C03
Jouw auto's
-----------
Er zijn nog geen auto's.

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
1
Geef het chassisnummer: 0009-A01
Geef het merk: Volvo
Geef de cilinderinhoud: 1407
Geef het aantal pk: 70
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1407 - Pk: 70

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
1
Geef het chassisnummer: 0009-B02
Geef het merk: Volvo
Geef de cilinderinhoud: 1941
Geef het aantal pk: 209
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1407 - Pk: 70
2. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 1941 - Pk: 209

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
1
Geef het chassisnummer: 0009-A01
Geef het merk: Saab
Geef de cilinderinhoud: 2500
Geef het aantal pk: 220
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1407 - Pk: 70
2. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 1941 - Pk: 209

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
2
Geef het chassisnummer: 0009-C03
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1407 - Pk: 70
2. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 1941 - Pk: 209

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
2
Geef het chassisnummer: 0009-A01
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 1941 - Pk: 209

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
2
Geef het chassisnummer: 0009-B02
Jouw auto's
-----------
Er zijn nog geen auto's.

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
1
Geef het chassisnummer: 0009-A01
Geef het merk: Volkswagen
Geef de cilinderinhoud: 1283
Geef het aantal pk: 96
Jouw auto's
-----------
1. De Volkswagen met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1283 - Pk: 96

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten3
```

**Input:**

```
2
0009-C03
1
0009-A01
Volvo
1407
70
1
0009-B02
Volvo
1941
209
1
0009-A01
Saab
2500
220
2
0009-C03
2
0009-A01
2
0009-B02
1
0009-A01
Volkswagen
1283
96
3
```

**Expected Output:**

```
Jouw auto's
-----------
Er zijn nog geen auto's.
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
Er zijn nog geen auto's.
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1407 - Pk: 70
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1407 - Pk: 70
2. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 1941 - Pk: 209
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1407 - Pk: 70
2. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 1941 - Pk: 209
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1407 - Pk: 70
2. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 1941 - Pk: 209
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 1941 - Pk: 209
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
Er zijn nog geen auto's.
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
1. De Volkswagen met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1283 - Pk: 96
1. Auto toevoegen
2. Auto verwijderen
```

---

### Case 2

**Complete console output:**

```
Jouw auto's
-----------
Er zijn nog geen auto's.

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
2
Geef het chassisnummer: 0009-C03
Jouw auto's
-----------
Er zijn nog geen auto's.

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
1
Geef het chassisnummer: 0009-A01
Geef het merk: Volvo
Geef de cilinderinhoud: 1239
Geef het aantal pk: 94
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1239 - Pk: 94

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
1
Geef het chassisnummer: 0009-B02
Geef het merk: Volvo
Geef de cilinderinhoud: 1749
Geef het aantal pk: 143
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1239 - Pk: 94
2. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 1749 - Pk: 143

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
1
Geef het chassisnummer: 0009-A01
Geef het merk: Saab
Geef de cilinderinhoud: 2500
Geef het aantal pk: 220
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1239 - Pk: 94
2. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 1749 - Pk: 143

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
2
Geef het chassisnummer: 0009-C03
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1239 - Pk: 94
2. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 1749 - Pk: 143

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
2
Geef het chassisnummer: 0009-A01
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 1749 - Pk: 143

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
2
Geef het chassisnummer: 0009-B02
Jouw auto's
-----------
Er zijn nog geen auto's.

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
1
Geef het chassisnummer: 0009-A01
Geef het merk: Volkswagen
Geef de cilinderinhoud: 1381
Geef het aantal pk: 123
Jouw auto's
-----------
1. De Volkswagen met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1381 - Pk: 123

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten3
```

**Input:**

```
2
0009-C03
1
0009-A01
Volvo
1239
94
1
0009-B02
Volvo
1749
143
1
0009-A01
Saab
2500
220
2
0009-C03
2
0009-A01
2
0009-B02
1
0009-A01
Volkswagen
1381
123
3
```

**Expected Output:**

```
Jouw auto's
-----------
Er zijn nog geen auto's.
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
Er zijn nog geen auto's.
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1239 - Pk: 94
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1239 - Pk: 94
2. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 1749 - Pk: 143
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1239 - Pk: 94
2. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 1749 - Pk: 143
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1239 - Pk: 94
2. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 1749 - Pk: 143
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 1749 - Pk: 143
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
Er zijn nog geen auto's.
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
1. De Volkswagen met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1381 - Pk: 123
1. Auto toevoegen
2. Auto verwijderen
```

---

### Case 3

**Complete console output:**

```
Jouw auto's
-----------
Er zijn nog geen auto's.

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
2
Geef het chassisnummer: 0009-C03
Jouw auto's
-----------
Er zijn nog geen auto's.

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
1
Geef het chassisnummer: 0009-A01
Geef het merk: Volvo
Geef de cilinderinhoud: 1339
Geef het aantal pk: 68
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1339 - Pk: 68

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
1
Geef het chassisnummer: 0009-B02
Geef het merk: Volvo
Geef de cilinderinhoud: 2180
Geef het aantal pk: 191
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1339 - Pk: 68
2. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 2180 - Pk: 191

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
1
Geef het chassisnummer: 0009-A01
Geef het merk: Saab
Geef de cilinderinhoud: 2500
Geef het aantal pk: 220
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1339 - Pk: 68
2. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 2180 - Pk: 191

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
2
Geef het chassisnummer: 0009-C03
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1339 - Pk: 68
2. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 2180 - Pk: 191

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
2
Geef het chassisnummer: 0009-A01
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 2180 - Pk: 191

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
2
Geef het chassisnummer: 0009-B02
Jouw auto's
-----------
Er zijn nog geen auto's.

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
1
Geef het chassisnummer: 0009-A01
Geef het merk: Alfa Romeo
Geef de cilinderinhoud: 1154
Geef het aantal pk: 138
Jouw auto's
-----------
1. De Alfa Romeo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1154 - Pk: 138

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten3
```

**Input:**

```
2
0009-C03
1
0009-A01
Volvo
1339
68
1
0009-B02
Volvo
2180
191
1
0009-A01
Saab
2500
220
2
0009-C03
2
0009-A01
2
0009-B02
1
0009-A01
Alfa Romeo
1154
138
3
```

**Expected Output:**

```
Jouw auto's
-----------
Er zijn nog geen auto's.
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
Er zijn nog geen auto's.
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1339 - Pk: 68
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1339 - Pk: 68
2. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 2180 - Pk: 191
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1339 - Pk: 68
2. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 2180 - Pk: 191
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1339 - Pk: 68
2. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 2180 - Pk: 191
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 2180 - Pk: 191
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
Er zijn nog geen auto's.
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
1. De Alfa Romeo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1154 - Pk: 138
1. Auto toevoegen
2. Auto verwijderen
```

---

### Case 4

**Complete console output:**

```
Jouw auto's
-----------
Er zijn nog geen auto's.

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
2
Geef het chassisnummer: 0009-C03
Jouw auto's
-----------
Er zijn nog geen auto's.

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
1
Geef het chassisnummer: 0009-A01
Geef het merk: Volvo
Geef de cilinderinhoud: 1323
Geef het aantal pk: 97
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1323 - Pk: 97

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
1
Geef het chassisnummer: 0009-B02
Geef het merk: Volvo
Geef de cilinderinhoud: 2195
Geef het aantal pk: 173
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1323 - Pk: 97
2. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 2195 - Pk: 173

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
1
Geef het chassisnummer: 0009-A01
Geef het merk: Saab
Geef de cilinderinhoud: 2500
Geef het aantal pk: 220
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1323 - Pk: 97
2. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 2195 - Pk: 173

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
2
Geef het chassisnummer: 0009-C03
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1323 - Pk: 97
2. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 2195 - Pk: 173

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
2
Geef het chassisnummer: 0009-A01
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 2195 - Pk: 173

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
2
Geef het chassisnummer: 0009-B02
Jouw auto's
-----------
Er zijn nog geen auto's.

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
1
Geef het chassisnummer: 0009-A01
Geef het merk: Volkswagen
Geef de cilinderinhoud: 1326
Geef het aantal pk: 75
Jouw auto's
-----------
1. De Volkswagen met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1326 - Pk: 75

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten3
```

**Input:**

```
2
0009-C03
1
0009-A01
Volvo
1323
97
1
0009-B02
Volvo
2195
173
1
0009-A01
Saab
2500
220
2
0009-C03
2
0009-A01
2
0009-B02
1
0009-A01
Volkswagen
1326
75
3
```

**Expected Output:**

```
Jouw auto's
-----------
Er zijn nog geen auto's.
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
Er zijn nog geen auto's.
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1323 - Pk: 97
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1323 - Pk: 97
2. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 2195 - Pk: 173
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1323 - Pk: 97
2. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 2195 - Pk: 173
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1323 - Pk: 97
2. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 2195 - Pk: 173
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 2195 - Pk: 173
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
Er zijn nog geen auto's.
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
1. De Volkswagen met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1326 - Pk: 75
1. Auto toevoegen
2. Auto verwijderen
```

---

### Case 5

**Complete console output:**

```
Jouw auto's
-----------
Er zijn nog geen auto's.

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
2
Geef het chassisnummer: 0009-C03
Jouw auto's
-----------
Er zijn nog geen auto's.

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
1
Geef het chassisnummer: 0009-A01
Geef het merk: Volvo
Geef de cilinderinhoud: 1111
Geef het aantal pk: 108
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1111 - Pk: 108

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
1
Geef het chassisnummer: 0009-B02
Geef het merk: Volvo
Geef de cilinderinhoud: 2214
Geef het aantal pk: 208
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1111 - Pk: 108
2. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 2214 - Pk: 208

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
1
Geef het chassisnummer: 0009-A01
Geef het merk: Saab
Geef de cilinderinhoud: 2500
Geef het aantal pk: 220
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1111 - Pk: 108
2. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 2214 - Pk: 208

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
2
Geef het chassisnummer: 0009-C03
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1111 - Pk: 108
2. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 2214 - Pk: 208

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
2
Geef het chassisnummer: 0009-A01
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 2214 - Pk: 208

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
2
Geef het chassisnummer: 0009-B02
Jouw auto's
-----------
Er zijn nog geen auto's.

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten
1
Geef het chassisnummer: 0009-A01
Geef het merk: Alfa Romeo
Geef de cilinderinhoud: 1614
Geef het aantal pk: 79
Jouw auto's
-----------
1. De Alfa Romeo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1614 - Pk: 79

1. Auto toevoegen
2. Auto verwijderen
3. Aflsuiten3
```

**Input:**

```
2
0009-C03
1
0009-A01
Volvo
1111
108
1
0009-B02
Volvo
2214
208
1
0009-A01
Saab
2500
220
2
0009-C03
2
0009-A01
2
0009-B02
1
0009-A01
Alfa Romeo
1614
79
3
```

**Expected Output:**

```
Jouw auto's
-----------
Er zijn nog geen auto's.
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
Er zijn nog geen auto's.
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1111 - Pk: 108
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1111 - Pk: 108
2. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 2214 - Pk: 208
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1111 - Pk: 108
2. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 2214 - Pk: 208
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1111 - Pk: 108
2. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 2214 - Pk: 208
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
1. De Volvo met chassisnummer 0009-B02 heeft de volgende kenmerken:
Cilinderinhoud: 2214 - Pk: 208
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
Er zijn nog geen auto's.
1. Auto toevoegen
2. Auto verwijderen
Jouw auto's
-----------
1. De Alfa Romeo met chassisnummer 0009-A01 heeft de volgende kenmerken:
Cilinderinhoud: 1614 - Pk: 79
1. Auto toevoegen
2. Auto verwijderen
```

---
