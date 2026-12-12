# 07_01

## Klassen

![Klassendiagram](svg/Overview.svg)

### Rekening

-Abstracte property `Rente` is een read-only property
-Abstracte methode `Afhalen(double bedrag)` geeft een ja/nee returnwaarde
-Abstracte methode `Storten(double bedrag)` geeft een ja/nee returnwaarde
-Niet-abstracte methode `SchrijfRenteBij()` maakt gebruik van rente om de rente bij het huidige bedrag op de rekening toe te voegen
-Niet-abstracte methode `IsGeldig()` controlleert de geldigheid van het iban van de rekening

### BelfiusRekening

-Property `Rente` geeft een returnwaarde van 5,5
-Methode `Afhalen(double bedrag)` zorgt voor een vermindering van het bedrag op de rekening. Dit kan enkel als de vermindering niet groter is dan 200
-Methode `Storten(double bedrag)` zorgt voor een verhoging van het bedrag op de rekening. Dit kan enkel als de vermindering niet groter is dan 100

### ArgentaRekening

-Property `Rente` geeft een returnwaarde van 4,5
-Methode `Afhalen(double bedrag)` zorgt voor een vermindering van het bedrag op de rekening. Dit kan enkel als de vermindering niet groter is dan 100
-Methode `Storten(double bedrag)` zorgt voor een verhoging van het bedrag op de rekening. Dit kan enkel als de vermindering niet groter is dan 200

## Consoleapplicatie

Start de applicatie vanuit de map van deze oefening met `dotnet run --project consoleapp`.

Bij het starten kies je een Belfius- of Argenta-rekening. Daarna geef je een geldig IBAN en een startsaldo in. Het IBAN bestaat uit 12 cijfers; koppeltekens mogen gebruikt worden om de cijfers te groeperen. Een ongeldig IBAN wordt opnieuw gevraagd.

In het menu kan je geld afhalen, geld storten, rente bijschrijven, de rekeninggegevens tonen of het programma afsluiten. Een transactiebedrag moet groter zijn dan nul. De toegelaten maximumbedragen volgen het gekozen rekeningtype:

| Rekening | Maximaal afhalen | Maximaal storten |
| --- | ---: | ---: |
| Belfius | 200 euro | 100 euro |
| Argenta | 100 euro | 200 euro |

### Voorbeeld 1: Belfius

Een opname van meer dan 200 euro wordt geweigerd. Daarna wordt de rente van 5,5% bijgeschreven. Het menu verschijnt na iedere bewerking opnieuw.

```text
Bankrekeningbeheer
Kies een bank:
1. Belfius
2. Argenta
Maak je keuze: 1
Geef een IBAN: 979-9315445-55
Geef het startsaldo: 1000
Rekening aangemaakt.
Bank: Belfius
IBAN: 979-9315445-55 (geldig)
Saldo: 1000,00 euro
Rente: 5,5%

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 1
Hoeveel wil je afhalen? 250
Afhalen mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 1000,00 euro
...
Maak je keuze: 3
Rente bijgeschreven.
Saldo: 1055,00 euro
...
Maak je keuze: 0
Programma afgesloten.
```

### Voorbeeld 2: Argenta

Een foutief IBAN wordt geweigerd. Na het invoeren van een geldig IBAN kan je maximaal 200 euro storten. De rekening krijgt daarna 4,5% rente.

```text
Bankrekeningbeheer
Kies een bank:
1. Belfius
2. Argenta
Maak je keuze: 2
Geef een IBAN: 979-9315445-54
Ongeldig IBAN. Probeer opnieuw.
Geef een IBAN: 979-9315445-55
Geef het startsaldo: 1000
Rekening aangemaakt.
Bank: Argenta
IBAN: 979-9315445-55 (geldig)
Saldo: 1000,00 euro
Rente: 4,5%

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 2
Hoeveel wil je storten? 200
Storten gelukt.
Saldo: 1200,00 euro
...
Maak je keuze: 3
Rente bijgeschreven.
Saldo: 1254,00 euro
...
Maak je keuze: 0
Programma afgesloten.
```

## Fuzz Test Cases

Below are the automatically generated input/output expectations.

---

### Case 1

**Complete console output:**

```
Kies een optie:
1. Belfius
2. Argenta
Maak je keuze: 2
Geef een IBAN: 979931544555
Geef het startsaldo: 500
Rekening aangemaakt.
Bank: Argenta
IBAN: 979931544555 (geldig)
Saldo: 500,00 euro
Rente: 4,5%

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 1
Hoeveel wil je afhalen? 100
Afhalen gelukt.
Saldo: 400,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 1
Hoeveel wil je afhalen? 101
Afhalen mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 400,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 2
Hoeveel wil je storten? 200
Storten gelukt.
Saldo: 600,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 2
Hoeveel wil je storten? 201
Storten mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 600,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 3
Rente bijgeschreven.
Saldo: 627,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 4
Bank: Argenta
IBAN: 979931544555 (geldig)
Saldo: 627,00 euro
Rente: 4,5%

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 0
Programma afgesloten.
```

**Input:**

```
2
979931544555
500
1
100
1
101
2
200
2
201
3
4
0
```

**Expected Output:**

```
Rekening aangemaakt.
Bank: Argenta
IBAN: 979931544555 (geldig)
Saldo: 500,00 euro
Rente: 4,5%
0. Stoppen
Afhalen gelukt.
Saldo: 400,00 euro
0. Stoppen
Afhalen mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 400,00 euro
0. Stoppen
Storten gelukt.
Saldo: 600,00 euro
0. Stoppen
Storten mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 600,00 euro
0. Stoppen
Rente bijgeschreven.
Saldo: 627,00 euro
0. Stoppen
Bank: Argenta
IBAN: 979931544555 (geldig)
Saldo: 627,00 euro
Rente: 4,5%
0. Stoppen
Programma afgesloten.
```

---

### Case 2

**Complete console output:**

```
Kies een optie:
1. Belfius
2. Argenta
Maak je keuze: 2
Geef een IBAN: 979931544555
Geef het startsaldo: 0
Rekening aangemaakt.
Bank: Argenta
IBAN: 979931544555 (geldig)
Saldo: 0,00 euro
Rente: 4,5%

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 2
Hoeveel wil je storten? 200
Storten gelukt.
Saldo: 200,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 2
Hoeveel wil je storten? 201
Storten mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 200,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 3
Rente bijgeschreven.
Saldo: 209,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 4
Bank: Argenta
IBAN: 979931544555 (geldig)
Saldo: 209,00 euro
Rente: 4,5%

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 0
Programma afgesloten.
```

**Input:**

```
2
979931544555
0
2
200
2
201
3
4
0
```

**Expected Output:**

```
Rekening aangemaakt.
Bank: Argenta
IBAN: 979931544555 (geldig)
Saldo: 0,00 euro
Rente: 4,5%
0. Stoppen
Storten gelukt.
Saldo: 200,00 euro
0. Stoppen
Storten mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 200,00 euro
0. Stoppen
Rente bijgeschreven.
Saldo: 209,00 euro
0. Stoppen
Bank: Argenta
IBAN: 979931544555 (geldig)
Saldo: 209,00 euro
Rente: 4,5%
0. Stoppen
Programma afgesloten.
```

---

### Case 3

**Complete console output:**

```
Kies een optie:
1. Belfius
2. Argenta
Maak je keuze: 1
Geef een IBAN: 979931544555
Geef het startsaldo: 500
Rekening aangemaakt.
Bank: Belfius
IBAN: 979931544555 (geldig)
Saldo: 500,00 euro
Rente: 5,5%

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 1
Hoeveel wil je afhalen? 200
Afhalen gelukt.
Saldo: 300,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 1
Hoeveel wil je afhalen? 201
Afhalen mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 300,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 2
Hoeveel wil je storten? 100
Storten gelukt.
Saldo: 400,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 2
Hoeveel wil je storten? 101
Storten mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 400,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 3
Rente bijgeschreven.
Saldo: 422,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 4
Bank: Belfius
IBAN: 979931544555 (geldig)
Saldo: 422,00 euro
Rente: 5,5%

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 0
Programma afgesloten.
```

**Input:**

```
1
979931544555
500
1
200
1
201
2
100
2
101
3
4
0
```

**Expected Output:**

```
Rekening aangemaakt.
Bank: Belfius
IBAN: 979931544555 (geldig)
Saldo: 500,00 euro
Rente: 5,5%
0. Stoppen
Afhalen gelukt.
Saldo: 300,00 euro
0. Stoppen
Afhalen mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 300,00 euro
0. Stoppen
Storten gelukt.
Saldo: 400,00 euro
0. Stoppen
Storten mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 400,00 euro
0. Stoppen
Rente bijgeschreven.
Saldo: 422,00 euro
0. Stoppen
Bank: Belfius
IBAN: 979931544555 (geldig)
Saldo: 422,00 euro
Rente: 5,5%
0. Stoppen
Programma afgesloten.
```

---

### Case 4

**Complete console output:**

```
Kies een optie:
1. Belfius
2. Argenta
Maak je keuze: 1
Geef een IBAN: 979931544555
Geef het startsaldo: 1000
Rekening aangemaakt.
Bank: Belfius
IBAN: 979931544555 (geldig)
Saldo: 1000,00 euro
Rente: 5,5%

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 1
Hoeveel wil je afhalen? 200
Afhalen gelukt.
Saldo: 800,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 1
Hoeveel wil je afhalen? 201
Afhalen mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 800,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 2
Hoeveel wil je storten? 100
Storten gelukt.
Saldo: 900,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 2
Hoeveel wil je storten? 101
Storten mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 900,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 3
Rente bijgeschreven.
Saldo: 949,50 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 4
Bank: Belfius
IBAN: 979931544555 (geldig)
Saldo: 949,50 euro
Rente: 5,5%

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 0
Programma afgesloten.
```

**Input:**

```
1
979931544555
1000
1
200
1
201
2
100
2
101
3
4
0
```

**Expected Output:**

```
Rekening aangemaakt.
Bank: Belfius
IBAN: 979931544555 (geldig)
Saldo: 1000,00 euro
Rente: 5,5%
0. Stoppen
Afhalen gelukt.
Saldo: 800,00 euro
0. Stoppen
Afhalen mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 800,00 euro
0. Stoppen
Storten gelukt.
Saldo: 900,00 euro
0. Stoppen
Storten mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 900,00 euro
0. Stoppen
Rente bijgeschreven.
Saldo: 949,50 euro
0. Stoppen
Bank: Belfius
IBAN: 979931544555 (geldig)
Saldo: 949,50 euro
Rente: 5,5%
0. Stoppen
Programma afgesloten.
```

---

### Case 5

**Complete console output:**

```
Kies een optie:
1. Belfius
2. Argenta
Maak je keuze: 2
Geef een IBAN: 979-9315445-54
Ongeldig IBAN. Probeer opnieuw.
Geef een IBAN: 979931544555
Geef het startsaldo: 500
Rekening aangemaakt.
Bank: Argenta
IBAN: 979931544555 (geldig)
Saldo: 500,00 euro
Rente: 4,5%

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 1
Hoeveel wil je afhalen? 100
Afhalen gelukt.
Saldo: 400,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 1
Hoeveel wil je afhalen? 101
Afhalen mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 400,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 2
Hoeveel wil je storten? 200
Storten gelukt.
Saldo: 600,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 2
Hoeveel wil je storten? 201
Storten mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 600,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 3
Rente bijgeschreven.
Saldo: 627,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 4
Bank: Argenta
IBAN: 979931544555 (geldig)
Saldo: 627,00 euro
Rente: 4,5%

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 0
Programma afgesloten.
```

**Input:**

```
2
979-9315445-54
979931544555
500
1
100
1
101
2
200
2
201
3
4
0
```

**Expected Output:**

```
Ongeldig IBAN. Probeer opnieuw.
Rekening aangemaakt.
Bank: Argenta
IBAN: 979931544555 (geldig)
Saldo: 500,00 euro
Rente: 4,5%
0. Stoppen
Afhalen gelukt.
Saldo: 400,00 euro
0. Stoppen
Afhalen mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 400,00 euro
0. Stoppen
Storten gelukt.
Saldo: 600,00 euro
0. Stoppen
Storten mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 600,00 euro
0. Stoppen
Rente bijgeschreven.
Saldo: 627,00 euro
0. Stoppen
Bank: Argenta
IBAN: 979931544555 (geldig)
Saldo: 627,00 euro
Rente: 4,5%
0. Stoppen
Programma afgesloten.
```

---

### Case 6

**Complete console output:**

```
Kies een optie:
1. Belfius
2. Argenta
Maak je keuze: ongeldig
Ongeldige keuze. Probeer opnieuw.
Maak je keuze: 1
Geef een IBAN: 979931544555
Geef het startsaldo: -1
Ongeldig bedrag. Geef een bedrag van 0 of meer in.
Geef het startsaldo: 1000
Rekening aangemaakt.
Bank: Belfius
IBAN: 979931544555 (geldig)
Saldo: 1000,00 euro
Rente: 5,5%

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 1
Hoeveel wil je afhalen? 200
Afhalen gelukt.
Saldo: 800,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 1
Hoeveel wil je afhalen? 201
Afhalen mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 800,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 2
Hoeveel wil je storten? 0
Ongeldig bedrag. Geef een bedrag groter dan 0 in.
Hoeveel wil je storten? 100
Storten gelukt.
Saldo: 900,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 2
Hoeveel wil je storten? 101
Storten mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 900,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 3
Rente bijgeschreven.
Saldo: 949,50 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 4
Bank: Belfius
IBAN: 979931544555 (geldig)
Saldo: 949,50 euro
Rente: 5,5%

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 0
Programma afgesloten.
```

**Input:**

```
ongeldig
1
979931544555
-1
1000
1
200
1
201
2
0
100
2
101
3
4
0
```

**Expected Output:**

```
Ongeldige keuze. Probeer opnieuw.
Ongeldig bedrag. Geef een bedrag van 0 of meer in.
Rekening aangemaakt.
Bank: Belfius
IBAN: 979931544555 (geldig)
Saldo: 1000,00 euro
Rente: 5,5%
0. Stoppen
Afhalen gelukt.
Saldo: 800,00 euro
0. Stoppen
Afhalen mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 800,00 euro
0. Stoppen
Ongeldig bedrag. Geef een bedrag groter dan 0 in.
Storten gelukt.
Saldo: 900,00 euro
0. Stoppen
Storten mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 900,00 euro
0. Stoppen
Rente bijgeschreven.
Saldo: 949,50 euro
0. Stoppen
Bank: Belfius
IBAN: 979931544555 (geldig)
Saldo: 949,50 euro
Rente: 5,5%
0. Stoppen
Programma afgesloten.
```

---

### Case 7

**Complete console output:**

```
Kies een optie:
1. Belfius
2. Argenta
Maak je keuze: 2
Geef een IBAN: 979931544555
Geef het startsaldo: 1000
Rekening aangemaakt.
Bank: Argenta
IBAN: 979931544555 (geldig)
Saldo: 1000,00 euro
Rente: 4,5%

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 1
Hoeveel wil je afhalen? 100
Afhalen gelukt.
Saldo: 900,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 1
Hoeveel wil je afhalen? 101
Afhalen mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 900,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 2
Hoeveel wil je storten? 200
Storten gelukt.
Saldo: 1100,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 2
Hoeveel wil je storten? 201
Storten mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 1100,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 3
Rente bijgeschreven.
Saldo: 1149,50 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 4
Bank: Argenta
IBAN: 979931544555 (geldig)
Saldo: 1149,50 euro
Rente: 4,5%

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 0
Programma afgesloten.
```

**Input:**

```
2
979931544555
1000
1
100
1
101
2
200
2
201
3
4
0
```

**Expected Output:**

```
Rekening aangemaakt.
Bank: Argenta
IBAN: 979931544555 (geldig)
Saldo: 1000,00 euro
Rente: 4,5%
0. Stoppen
Afhalen gelukt.
Saldo: 900,00 euro
0. Stoppen
Afhalen mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 900,00 euro
0. Stoppen
Storten gelukt.
Saldo: 1100,00 euro
0. Stoppen
Storten mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 1100,00 euro
0. Stoppen
Rente bijgeschreven.
Saldo: 1149,50 euro
0. Stoppen
Bank: Argenta
IBAN: 979931544555 (geldig)
Saldo: 1149,50 euro
Rente: 4,5%
0. Stoppen
Programma afgesloten.
```

---

### Case 8

**Complete console output:**

```
Kies een optie:
1. Belfius
2. Argenta
Maak je keuze: 1
Geef een IBAN: 979931544555
Geef het startsaldo: 500
Rekening aangemaakt.
Bank: Belfius
IBAN: 979931544555 (geldig)
Saldo: 500,00 euro
Rente: 5,5%

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 1
Hoeveel wil je afhalen? 0
Ongeldig bedrag. Geef een bedrag groter dan 0 in.
Hoeveel wil je afhalen? 200
Afhalen gelukt.
Saldo: 300,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 1
Hoeveel wil je afhalen? 201
Afhalen mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 300,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 2
Hoeveel wil je storten? 100
Storten gelukt.
Saldo: 400,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 2
Hoeveel wil je storten? 101
Storten mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 400,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 3
Rente bijgeschreven.
Saldo: 422,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 4
Bank: Belfius
IBAN: 979931544555 (geldig)
Saldo: 422,00 euro
Rente: 5,5%

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 0
Programma afgesloten.
```

**Input:**

```
1
979931544555
500
1
0
200
1
201
2
100
2
101
3
4
0
```

**Expected Output:**

```
Rekening aangemaakt.
Bank: Belfius
IBAN: 979931544555 (geldig)
Saldo: 500,00 euro
Rente: 5,5%
0. Stoppen
Ongeldig bedrag. Geef een bedrag groter dan 0 in.
Afhalen gelukt.
Saldo: 300,00 euro
0. Stoppen
Afhalen mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 300,00 euro
0. Stoppen
Storten gelukt.
Saldo: 400,00 euro
0. Stoppen
Storten mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 400,00 euro
0. Stoppen
Rente bijgeschreven.
Saldo: 422,00 euro
0. Stoppen
Bank: Belfius
IBAN: 979931544555 (geldig)
Saldo: 422,00 euro
Rente: 5,5%
0. Stoppen
Programma afgesloten.
```

---

### Case 9

**Complete console output:**

```
Kies een optie:
1. Belfius
2. Argenta
Maak je keuze: ongeldig
Ongeldige keuze. Probeer opnieuw.
Maak je keuze: 1
Geef een IBAN: 979-9315445-55
Geef het startsaldo: 0
Rekening aangemaakt.
Bank: Belfius
IBAN: 979-9315445-55 (geldig)
Saldo: 0,00 euro
Rente: 5,5%

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 2
Hoeveel wil je storten? 100
Storten gelukt.
Saldo: 100,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 2
Hoeveel wil je storten? 101
Storten mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 100,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 3
Rente bijgeschreven.
Saldo: 105,50 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 4
Bank: Belfius
IBAN: 979-9315445-55 (geldig)
Saldo: 105,50 euro
Rente: 5,5%

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 0
Programma afgesloten.
```

**Input:**

```
ongeldig
1
979-9315445-55
0
2
100
2
101
3
4
0
```

**Expected Output:**

```
Ongeldige keuze. Probeer opnieuw.
Rekening aangemaakt.
Bank: Belfius
IBAN: 979-9315445-55 (geldig)
Saldo: 0,00 euro
Rente: 5,5%
0. Stoppen
Storten gelukt.
Saldo: 100,00 euro
0. Stoppen
Storten mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 100,00 euro
0. Stoppen
Rente bijgeschreven.
Saldo: 105,50 euro
0. Stoppen
Bank: Belfius
IBAN: 979-9315445-55 (geldig)
Saldo: 105,50 euro
Rente: 5,5%
0. Stoppen
Programma afgesloten.
```

---

### Case 10

**Complete console output:**

```
Kies een optie:
1. Belfius
2. Argenta
Maak je keuze: 1
Geef een IBAN: 979931544555
Geef het startsaldo: 1000
Rekening aangemaakt.
Bank: Belfius
IBAN: 979931544555 (geldig)
Saldo: 1000,00 euro
Rente: 5,5%

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 1
Hoeveel wil je afhalen? 200
Afhalen gelukt.
Saldo: 800,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 1
Hoeveel wil je afhalen? 201
Afhalen mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 800,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 2
Hoeveel wil je storten? 100
Storten gelukt.
Saldo: 900,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 2
Hoeveel wil je storten? 101
Storten mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 900,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 3
Rente bijgeschreven.
Saldo: 949,50 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 4
Bank: Belfius
IBAN: 979931544555 (geldig)
Saldo: 949,50 euro
Rente: 5,5%

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 0
Programma afgesloten.
```

**Input:**

```
1
979931544555
1000
1
200
1
201
2
100
2
101
3
4
0
```

**Expected Output:**

```
Rekening aangemaakt.
Bank: Belfius
IBAN: 979931544555 (geldig)
Saldo: 1000,00 euro
Rente: 5,5%
0. Stoppen
Afhalen gelukt.
Saldo: 800,00 euro
0. Stoppen
Afhalen mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 800,00 euro
0. Stoppen
Storten gelukt.
Saldo: 900,00 euro
0. Stoppen
Storten mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 900,00 euro
0. Stoppen
Rente bijgeschreven.
Saldo: 949,50 euro
0. Stoppen
Bank: Belfius
IBAN: 979931544555 (geldig)
Saldo: 949,50 euro
Rente: 5,5%
0. Stoppen
Programma afgesloten.
```

---

### Case 11

**Complete console output:**

```
Kies een optie:
1. Belfius
2. Argenta
Maak je keuze: 2
Geef een IBAN: 979-9315445-54
Ongeldig IBAN. Probeer opnieuw.
Geef een IBAN: 979-9315445-55
Geef het startsaldo: 1000
Rekening aangemaakt.
Bank: Argenta
IBAN: 979-9315445-55 (geldig)
Saldo: 1000,00 euro
Rente: 4,5%

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 1
Hoeveel wil je afhalen? 100
Afhalen gelukt.
Saldo: 900,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 1
Hoeveel wil je afhalen? 101
Afhalen mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 900,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 2
Hoeveel wil je storten? 200
Storten gelukt.
Saldo: 1100,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 2
Hoeveel wil je storten? 201
Storten mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 1100,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 3
Rente bijgeschreven.
Saldo: 1149,50 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 4
Bank: Argenta
IBAN: 979-9315445-55 (geldig)
Saldo: 1149,50 euro
Rente: 4,5%

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 0
Programma afgesloten.
```

**Input:**

```
2
979-9315445-54
979-9315445-55
1000
1
100
1
101
2
200
2
201
3
4
0
```

**Expected Output:**

```
Ongeldig IBAN. Probeer opnieuw.
Rekening aangemaakt.
Bank: Argenta
IBAN: 979-9315445-55 (geldig)
Saldo: 1000,00 euro
Rente: 4,5%
0. Stoppen
Afhalen gelukt.
Saldo: 900,00 euro
0. Stoppen
Afhalen mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 900,00 euro
0. Stoppen
Storten gelukt.
Saldo: 1100,00 euro
0. Stoppen
Storten mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 1100,00 euro
0. Stoppen
Rente bijgeschreven.
Saldo: 1149,50 euro
0. Stoppen
Bank: Argenta
IBAN: 979-9315445-55 (geldig)
Saldo: 1149,50 euro
Rente: 4,5%
0. Stoppen
Programma afgesloten.
```

---

### Case 12

**Complete console output:**

```
Kies een optie:
1. Belfius
2. Argenta
Maak je keuze: 2
Geef een IBAN: 979931544555
Geef het startsaldo: 0
Rekening aangemaakt.
Bank: Argenta
IBAN: 979931544555 (geldig)
Saldo: 0,00 euro
Rente: 4,5%

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 2
Hoeveel wil je storten? 200
Storten gelukt.
Saldo: 200,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 2
Hoeveel wil je storten? 201
Storten mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 200,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 3
Rente bijgeschreven.
Saldo: 209,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 4
Bank: Argenta
IBAN: 979931544555 (geldig)
Saldo: 209,00 euro
Rente: 4,5%

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 0
Programma afgesloten.
```

**Input:**

```
2
979931544555
0
2
200
2
201
3
4
0
```

**Expected Output:**

```
Rekening aangemaakt.
Bank: Argenta
IBAN: 979931544555 (geldig)
Saldo: 0,00 euro
Rente: 4,5%
0. Stoppen
Storten gelukt.
Saldo: 200,00 euro
0. Stoppen
Storten mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 200,00 euro
0. Stoppen
Rente bijgeschreven.
Saldo: 209,00 euro
0. Stoppen
Bank: Argenta
IBAN: 979931544555 (geldig)
Saldo: 209,00 euro
Rente: 4,5%
0. Stoppen
Programma afgesloten.
```

---

### Case 13

**Complete console output:**

```
Kies een optie:
1. Belfius
2. Argenta
Maak je keuze: 1
Geef een IBAN: 979931544555
Geef het startsaldo: 500
Rekening aangemaakt.
Bank: Belfius
IBAN: 979931544555 (geldig)
Saldo: 500,00 euro
Rente: 5,5%

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 1
Hoeveel wil je afhalen? 200
Afhalen gelukt.
Saldo: 300,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 1
Hoeveel wil je afhalen? 201
Afhalen mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 300,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 2
Hoeveel wil je storten? 100
Storten gelukt.
Saldo: 400,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 2
Hoeveel wil je storten? 101
Storten mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 400,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 3
Rente bijgeschreven.
Saldo: 422,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 4
Bank: Belfius
IBAN: 979931544555 (geldig)
Saldo: 422,00 euro
Rente: 5,5%

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 0
Programma afgesloten.
```

**Input:**

```
1
979931544555
500
1
200
1
201
2
100
2
101
3
4
0
```

**Expected Output:**

```
Rekening aangemaakt.
Bank: Belfius
IBAN: 979931544555 (geldig)
Saldo: 500,00 euro
Rente: 5,5%
0. Stoppen
Afhalen gelukt.
Saldo: 300,00 euro
0. Stoppen
Afhalen mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 300,00 euro
0. Stoppen
Storten gelukt.
Saldo: 400,00 euro
0. Stoppen
Storten mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 400,00 euro
0. Stoppen
Rente bijgeschreven.
Saldo: 422,00 euro
0. Stoppen
Bank: Belfius
IBAN: 979931544555 (geldig)
Saldo: 422,00 euro
Rente: 5,5%
0. Stoppen
Programma afgesloten.
```

---

### Case 14

**Complete console output:**

```
Kies een optie:
1. Belfius
2. Argenta
Maak je keuze: 1
Geef een IBAN: 979-9315445-55
Geef het startsaldo: 500
Rekening aangemaakt.
Bank: Belfius
IBAN: 979-9315445-55 (geldig)
Saldo: 500,00 euro
Rente: 5,5%

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 1
Hoeveel wil je afhalen? 200
Afhalen gelukt.
Saldo: 300,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 1
Hoeveel wil je afhalen? 201
Afhalen mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 300,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 2
Hoeveel wil je storten? 100
Storten gelukt.
Saldo: 400,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 2
Hoeveel wil je storten? 101
Storten mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 400,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 3
Rente bijgeschreven.
Saldo: 422,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 4
Bank: Belfius
IBAN: 979-9315445-55 (geldig)
Saldo: 422,00 euro
Rente: 5,5%

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 0
Programma afgesloten.
```

**Input:**

```
1
979-9315445-55
500
1
200
1
201
2
100
2
101
3
4
0
```

**Expected Output:**

```
Rekening aangemaakt.
Bank: Belfius
IBAN: 979-9315445-55 (geldig)
Saldo: 500,00 euro
Rente: 5,5%
0. Stoppen
Afhalen gelukt.
Saldo: 300,00 euro
0. Stoppen
Afhalen mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 300,00 euro
0. Stoppen
Storten gelukt.
Saldo: 400,00 euro
0. Stoppen
Storten mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 400,00 euro
0. Stoppen
Rente bijgeschreven.
Saldo: 422,00 euro
0. Stoppen
Bank: Belfius
IBAN: 979-9315445-55 (geldig)
Saldo: 422,00 euro
Rente: 5,5%
0. Stoppen
Programma afgesloten.
```

---

### Case 15

**Complete console output:**

```
Kies een optie:
1. Belfius
2. Argenta
Maak je keuze: 2
Geef een IBAN: 979931544555
Geef het startsaldo: 1000
Rekening aangemaakt.
Bank: Argenta
IBAN: 979931544555 (geldig)
Saldo: 1000,00 euro
Rente: 4,5%

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 1
Hoeveel wil je afhalen? 100
Afhalen gelukt.
Saldo: 900,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 1
Hoeveel wil je afhalen? 101
Afhalen mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 900,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 2
Hoeveel wil je storten? 200
Storten gelukt.
Saldo: 1100,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 2
Hoeveel wil je storten? 201
Storten mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 1100,00 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 3
Rente bijgeschreven.
Saldo: 1149,50 euro

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 4
Bank: Argenta
IBAN: 979931544555 (geldig)
Saldo: 1149,50 euro
Rente: 4,5%

Kies een bewerking:
1. Afhalen
2. Storten
3. Rente bijschrijven
4. Rekeninggegevens tonen
0. Stoppen
Maak je keuze: 0
Programma afgesloten.
```

**Input:**

```
2
979931544555
1000
1
100
1
101
2
200
2
201
3
4
0
```

**Expected Output:**

```
Rekening aangemaakt.
Bank: Argenta
IBAN: 979931544555 (geldig)
Saldo: 1000,00 euro
Rente: 4,5%
0. Stoppen
Afhalen gelukt.
Saldo: 900,00 euro
0. Stoppen
Afhalen mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 900,00 euro
0. Stoppen
Storten gelukt.
Saldo: 1100,00 euro
0. Stoppen
Storten mislukt: limiet voor dit rekeningtype overschreden.
Saldo: 1100,00 euro
0. Stoppen
Rente bijgeschreven.
Saldo: 1149,50 euro
0. Stoppen
Bank: Argenta
IBAN: 979931544555 (geldig)
Saldo: 1149,50 euro
Rente: 4,5%
0. Stoppen
Programma afgesloten.
```

---
