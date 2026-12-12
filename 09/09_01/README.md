# 09_01

## Klassen

![Klassendiagram](svg/Overview.svg)

### Verwarming

![Klassendiagram](svg/Verwarming.svg)

**Constructor**

De standaardwaarde is 0 graden en uitgeschakeld.

### Licht

![Klassendiagram](svg/Licht.svg)

**Constructor**

De standaardwaarde is uitgeschakeld.

### Plc

![Klassendiagram](svg/Plc.svg)

**Property `Keukenlicht`**

Deze property bevat een instantie van de klasse `Licht` die de verlichting in de keuken regelt.

**Property `Woonkamerlicht`**

Deze property bevat een instantie van de klasse `Licht` die de verlichting in de woonkamer regelt.

**Property `Verwarming`**

Deze property bevat een instantie van de klasse `Verwarming` die de verwarming in de woonkamer regelt.

**Methodes `DoeXXXXLichtAan` en `DoeXXXXLichtUit`**

Deze methodes zetten het licht in de keuken of woonkamer aan of uit. Waarbij XXXX staat voor `Keuken` of `Woonkamer`.

**Methode `ZetVerwarmingAan` en `ZetVerwarmingUit`**

Deze methodes zetten de verwarming in de woonkamer aan of uit.

**Methode `PasTemperatuurAan`**

Deze methode past de temperatuur van de verwarming aan naar de opgegeven waarde.

**Methode `ToString`**

Deze methode geeft een tekstuele weergave van de klasse `Plc`:

```plaintext
Keukenlicht: <Aan/Uit>
Woonkamerlicht: <Aan/Uit>
Verwarming: <Aan/Uit>
Temperatuur: <Temperatuur>
```

## Console applicatie

Bij het opstarten van de applicatie krijgt de gebruiker een menu met de volgende opties:

0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten

Wanneer optie `Afsluiten` wordt gekozen, wordt de applicatie afgesloten.

Wanneer optie `Keukenlicht` of `Woonkamerlicht` wordt gekozen, krijgt de gebruiker de volgende opties:

0. Aan
1. Uit

Wanneer optie `Verwarming` wordt gekozen, krijgt de gebruiker de volgende opties:

0. Aan
1. Uit
2. Temperatuur aanpassen

Wanneer de optie `Aan` of `Uit` gekozen wordt, wordt de status van het licht of de verwarming aangepast. Wanneer de optie `Temperatuur aanpassen` wordt gekozen, wordt de gebruiker gevraagd om een temperatuur in te geven. Deze temperatuur wordt dan ingesteld.

Na elke keuze wordt de status van de `Plc` getoond. Blijf dit herhalen tot de gebruiker kiest om de applicatie af te sluiten.

## Fuzz Test Cases

Below are the automatically generated input/output expectations.

---

### Case 1

**Complete console output:**

```
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
0
Kies een optie: 
0. Aan
1. Uit
0
Huidige staat: 
Keukenlicht: Aan
Woonkamerlicht: Uit
Verwarming: Uit
Temperatuur: 0
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
1
Kies een optie: 
0. Aan
1. Uit
0
Huidige staat: 
Keukenlicht: Aan
Woonkamerlicht: Aan
Verwarming: Uit
Temperatuur: 0
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
0
Kies een optie: 
0. Aan
1. Uit
0
Huidige staat: 
Keukenlicht: Aan
Woonkamerlicht: Aan
Verwarming: Uit
Temperatuur: 0
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
0
Kies een optie: 
0. Aan
1. Uit
1
Huidige staat: 
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Uit
Temperatuur: 0
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
2
Kies een optie: 
0. Aan
1. Uit
2. Temperatuur aanpassen
2
Geef de gewenste temperatuur op: 
-6
Huidige staat: 
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Uit
Temperatuur: -6
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
2
Kies een optie: 
0. Aan
1. Uit
2. Temperatuur aanpassen
0
Huidige staat: 
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Aan
Temperatuur: -6
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
2
Kies een optie: 
0. Aan
1. Uit
2. Temperatuur aanpassen
0
Huidige staat: 
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Aan
Temperatuur: -6
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
2
Kies een optie: 
0. Aan
1. Uit
2. Temperatuur aanpassen
2
Geef de gewenste temperatuur op: 
22
Huidige staat: 
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Aan
Temperatuur: 22
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
1
Kies een optie: 
0. Aan
1. Uit
1
Huidige staat: 
Keukenlicht: Uit
Woonkamerlicht: Uit
Verwarming: Aan
Temperatuur: 22
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
2
Kies een optie: 
0. Aan
1. Uit
2. Temperatuur aanpassen
1
Huidige staat: 
Keukenlicht: Uit
Woonkamerlicht: Uit
Verwarming: Uit
Temperatuur: 22
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
2
Kies een optie: 
0. Aan
1. Uit
2. Temperatuur aanpassen
2
Geef de gewenste temperatuur op: 
0
Huidige staat: 
Keukenlicht: Uit
Woonkamerlicht: Uit
Verwarming: Uit
Temperatuur: 0
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
3
```

**Input:**

```
0
0
1
0
0
0
0
1
2
2
-6
2
0
2
0
2
2
22
1
1
2
1
2
2
0
3
```

**Expected Output:**

```
Huidige staat:
Keukenlicht: Aan
Woonkamerlicht: Uit
Verwarming: Uit
Temperatuur: 0
Huidige staat:
Keukenlicht: Aan
Woonkamerlicht: Aan
Verwarming: Uit
Temperatuur: 0
Huidige staat:
Keukenlicht: Aan
Woonkamerlicht: Aan
Verwarming: Uit
Temperatuur: 0
Huidige staat:
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Uit
Temperatuur: 0
Huidige staat:
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Uit
Temperatuur: -6
Huidige staat:
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Aan
Temperatuur: -6
Huidige staat:
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Aan
Temperatuur: -6
Huidige staat:
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Aan
Temperatuur: 22
Huidige staat:
Keukenlicht: Uit
Woonkamerlicht: Uit
Verwarming: Aan
Temperatuur: 22
Huidige staat:
Keukenlicht: Uit
Woonkamerlicht: Uit
Verwarming: Uit
Temperatuur: 22
Huidige staat:
Keukenlicht: Uit
Woonkamerlicht: Uit
Verwarming: Uit
Temperatuur: 0
```

---

### Case 2

**Complete console output:**

```
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
0
Kies een optie: 
0. Aan
1. Uit
0
Huidige staat: 
Keukenlicht: Aan
Woonkamerlicht: Uit
Verwarming: Uit
Temperatuur: 0
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
1
Kies een optie: 
0. Aan
1. Uit
0
Huidige staat: 
Keukenlicht: Aan
Woonkamerlicht: Aan
Verwarming: Uit
Temperatuur: 0
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
1
Kies een optie: 
0. Aan
1. Uit
0
Huidige staat: 
Keukenlicht: Aan
Woonkamerlicht: Aan
Verwarming: Uit
Temperatuur: 0
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
0
Kies een optie: 
0. Aan
1. Uit
1
Huidige staat: 
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Uit
Temperatuur: 0
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
2
Kies een optie: 
0. Aan
1. Uit
2. Temperatuur aanpassen
2
Geef de gewenste temperatuur op: 
-13
Huidige staat: 
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Uit
Temperatuur: -13
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
2
Kies een optie: 
0. Aan
1. Uit
2. Temperatuur aanpassen
0
Huidige staat: 
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Aan
Temperatuur: -13
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
2
Kies een optie: 
0. Aan
1. Uit
2. Temperatuur aanpassen
0
Huidige staat: 
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Aan
Temperatuur: -13
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
2
Kies een optie: 
0. Aan
1. Uit
2. Temperatuur aanpassen
2
Geef de gewenste temperatuur op: 
25
Huidige staat: 
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Aan
Temperatuur: 25
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
1
Kies een optie: 
0. Aan
1. Uit
1
Huidige staat: 
Keukenlicht: Uit
Woonkamerlicht: Uit
Verwarming: Aan
Temperatuur: 25
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
2
Kies een optie: 
0. Aan
1. Uit
2. Temperatuur aanpassen
1
Huidige staat: 
Keukenlicht: Uit
Woonkamerlicht: Uit
Verwarming: Uit
Temperatuur: 25
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
2
Kies een optie: 
0. Aan
1. Uit
2. Temperatuur aanpassen
2
Geef de gewenste temperatuur op: 
0
Huidige staat: 
Keukenlicht: Uit
Woonkamerlicht: Uit
Verwarming: Uit
Temperatuur: 0
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
3
```

**Input:**

```
0
0
1
0
1
0
0
1
2
2
-13
2
0
2
0
2
2
25
1
1
2
1
2
2
0
3
```

**Expected Output:**

```
Huidige staat:
Keukenlicht: Aan
Woonkamerlicht: Uit
Verwarming: Uit
Temperatuur: 0
Huidige staat:
Keukenlicht: Aan
Woonkamerlicht: Aan
Verwarming: Uit
Temperatuur: 0
Huidige staat:
Keukenlicht: Aan
Woonkamerlicht: Aan
Verwarming: Uit
Temperatuur: 0
Huidige staat:
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Uit
Temperatuur: 0
Huidige staat:
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Uit
Temperatuur: -13
Huidige staat:
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Aan
Temperatuur: -13
Huidige staat:
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Aan
Temperatuur: -13
Huidige staat:
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Aan
Temperatuur: 25
Huidige staat:
Keukenlicht: Uit
Woonkamerlicht: Uit
Verwarming: Aan
Temperatuur: 25
Huidige staat:
Keukenlicht: Uit
Woonkamerlicht: Uit
Verwarming: Uit
Temperatuur: 25
Huidige staat:
Keukenlicht: Uit
Woonkamerlicht: Uit
Verwarming: Uit
Temperatuur: 0
```

---

### Case 3

**Complete console output:**

```
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
0
Kies een optie: 
0. Aan
1. Uit
0
Huidige staat: 
Keukenlicht: Aan
Woonkamerlicht: Uit
Verwarming: Uit
Temperatuur: 0
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
1
Kies een optie: 
0. Aan
1. Uit
0
Huidige staat: 
Keukenlicht: Aan
Woonkamerlicht: Aan
Verwarming: Uit
Temperatuur: 0
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
0
Kies een optie: 
0. Aan
1. Uit
0
Huidige staat: 
Keukenlicht: Aan
Woonkamerlicht: Aan
Verwarming: Uit
Temperatuur: 0
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
0
Kies een optie: 
0. Aan
1. Uit
1
Huidige staat: 
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Uit
Temperatuur: 0
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
2
Kies een optie: 
0. Aan
1. Uit
2. Temperatuur aanpassen
2
Geef de gewenste temperatuur op: 
-3
Huidige staat: 
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Uit
Temperatuur: -3
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
2
Kies een optie: 
0. Aan
1. Uit
2. Temperatuur aanpassen
0
Huidige staat: 
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Aan
Temperatuur: -3
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
2
Kies een optie: 
0. Aan
1. Uit
2. Temperatuur aanpassen
0
Huidige staat: 
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Aan
Temperatuur: -3
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
2
Kies een optie: 
0. Aan
1. Uit
2. Temperatuur aanpassen
2
Geef de gewenste temperatuur op: 
18
Huidige staat: 
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Aan
Temperatuur: 18
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
1
Kies een optie: 
0. Aan
1. Uit
1
Huidige staat: 
Keukenlicht: Uit
Woonkamerlicht: Uit
Verwarming: Aan
Temperatuur: 18
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
2
Kies een optie: 
0. Aan
1. Uit
2. Temperatuur aanpassen
1
Huidige staat: 
Keukenlicht: Uit
Woonkamerlicht: Uit
Verwarming: Uit
Temperatuur: 18
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
2
Kies een optie: 
0. Aan
1. Uit
2. Temperatuur aanpassen
2
Geef de gewenste temperatuur op: 
0
Huidige staat: 
Keukenlicht: Uit
Woonkamerlicht: Uit
Verwarming: Uit
Temperatuur: 0
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
3
```

**Input:**

```
0
0
1
0
0
0
0
1
2
2
-3
2
0
2
0
2
2
18
1
1
2
1
2
2
0
3
```

**Expected Output:**

```
Huidige staat:
Keukenlicht: Aan
Woonkamerlicht: Uit
Verwarming: Uit
Temperatuur: 0
Huidige staat:
Keukenlicht: Aan
Woonkamerlicht: Aan
Verwarming: Uit
Temperatuur: 0
Huidige staat:
Keukenlicht: Aan
Woonkamerlicht: Aan
Verwarming: Uit
Temperatuur: 0
Huidige staat:
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Uit
Temperatuur: 0
Huidige staat:
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Uit
Temperatuur: -3
Huidige staat:
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Aan
Temperatuur: -3
Huidige staat:
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Aan
Temperatuur: -3
Huidige staat:
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Aan
Temperatuur: 18
Huidige staat:
Keukenlicht: Uit
Woonkamerlicht: Uit
Verwarming: Aan
Temperatuur: 18
Huidige staat:
Keukenlicht: Uit
Woonkamerlicht: Uit
Verwarming: Uit
Temperatuur: 18
Huidige staat:
Keukenlicht: Uit
Woonkamerlicht: Uit
Verwarming: Uit
Temperatuur: 0
```

---

### Case 4

**Complete console output:**

```
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
0
Kies een optie: 
0. Aan
1. Uit
0
Huidige staat: 
Keukenlicht: Aan
Woonkamerlicht: Uit
Verwarming: Uit
Temperatuur: 0
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
1
Kies een optie: 
0. Aan
1. Uit
0
Huidige staat: 
Keukenlicht: Aan
Woonkamerlicht: Aan
Verwarming: Uit
Temperatuur: 0
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
1
Kies een optie: 
0. Aan
1. Uit
0
Huidige staat: 
Keukenlicht: Aan
Woonkamerlicht: Aan
Verwarming: Uit
Temperatuur: 0
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
0
Kies een optie: 
0. Aan
1. Uit
1
Huidige staat: 
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Uit
Temperatuur: 0
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
2
Kies een optie: 
0. Aan
1. Uit
2. Temperatuur aanpassen
2
Geef de gewenste temperatuur op: 
-12
Huidige staat: 
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Uit
Temperatuur: -12
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
2
Kies een optie: 
0. Aan
1. Uit
2. Temperatuur aanpassen
0
Huidige staat: 
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Aan
Temperatuur: -12
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
2
Kies een optie: 
0. Aan
1. Uit
2. Temperatuur aanpassen
0
Huidige staat: 
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Aan
Temperatuur: -12
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
2
Kies een optie: 
0. Aan
1. Uit
2. Temperatuur aanpassen
2
Geef de gewenste temperatuur op: 
24
Huidige staat: 
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Aan
Temperatuur: 24
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
1
Kies een optie: 
0. Aan
1. Uit
1
Huidige staat: 
Keukenlicht: Uit
Woonkamerlicht: Uit
Verwarming: Aan
Temperatuur: 24
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
2
Kies een optie: 
0. Aan
1. Uit
2. Temperatuur aanpassen
1
Huidige staat: 
Keukenlicht: Uit
Woonkamerlicht: Uit
Verwarming: Uit
Temperatuur: 24
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
2
Kies een optie: 
0. Aan
1. Uit
2. Temperatuur aanpassen
2
Geef de gewenste temperatuur op: 
0
Huidige staat: 
Keukenlicht: Uit
Woonkamerlicht: Uit
Verwarming: Uit
Temperatuur: 0
Kies een optie: 
0. Keukenlicht
1. Woonkamerlicht
2. Verwarming
3. Afsluiten
3
```

**Input:**

```
0
0
1
0
1
0
0
1
2
2
-12
2
0
2
0
2
2
24
1
1
2
1
2
2
0
3
```

**Expected Output:**

```
Huidige staat:
Keukenlicht: Aan
Woonkamerlicht: Uit
Verwarming: Uit
Temperatuur: 0
Huidige staat:
Keukenlicht: Aan
Woonkamerlicht: Aan
Verwarming: Uit
Temperatuur: 0
Huidige staat:
Keukenlicht: Aan
Woonkamerlicht: Aan
Verwarming: Uit
Temperatuur: 0
Huidige staat:
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Uit
Temperatuur: 0
Huidige staat:
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Uit
Temperatuur: -12
Huidige staat:
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Aan
Temperatuur: -12
Huidige staat:
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Aan
Temperatuur: -12
Huidige staat:
Keukenlicht: Uit
Woonkamerlicht: Aan
Verwarming: Aan
Temperatuur: 24
Huidige staat:
Keukenlicht: Uit
Woonkamerlicht: Uit
Verwarming: Aan
Temperatuur: 24
Huidige staat:
Keukenlicht: Uit
Woonkamerlicht: Uit
Verwarming: Uit
Temperatuur: 24
Huidige staat:
Keukenlicht: Uit
Woonkamerlicht: Uit
Verwarming: Uit
Temperatuur: 0
```

---
