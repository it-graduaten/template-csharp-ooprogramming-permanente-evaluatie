# 09_02

*Maak gebruik van het bestand `contacten.txt`.*

## Klassen

Werk minstens volgende klassen uit. Eventueel kan je nog extra klassen toevoegen of extra properties en methodes voorzien.

### Overzicht

![Klassediagram](svg/Overview.svg)

### Email

**Methode `Equals` en `GetHashCode`**

Een email is gelijk aan een andere email als beide een van het type email zijn en dezelfde ontvanger, verzender, titel en bericht hebben.

## Console applicatie

Maak een applicatie waarmee de gebruiker een email kan versturen. Vraag eerst om voornaam, familienaam en emailadres in te lezen. Deze mogen niet leeg zijn. Daarna kan de gebruiker een ontvanger kiezen. De ontvangers worden ingelezen uit het bestand. Als laatste vraag je nog een titel en bericht. Hierna wordt de email verstuurd.

**Opgelet: twee personen zijn gelijk wanneer ze dezelfde email hebben.**

### Voorbeeld

```plaintext
Geef voornaam: John
Geef familienaam: Doe
Geef emailadres: johndoe@gmail.com
1. Ferrel Rings (frings0@state.tx.us)
2. Moyna Ewbank (mewbank1@sohu.com)
3. Melinda Wrefford (mwrefford2@globo.com)
4. Faunie Jordison (fjordison3@netscape.com)
5. Hedwig Bunker (hbunker4@storify.com)
6. Phyllys Blissett (pblissett5@microsoft.com)
7. Goldarina Houlton (ghoulton6@dyndns.org)
8. Obed Moughton (omoughton7@howstuffworks.com)
9. Sayre Tellenbroker (stellenbroker8@merriam-webster.com)
10. Angel Smalley (asmalley9@shop-pro.jp)
Kies ontvanger: 6
Geef titel: Aanwezigheid
Geef bericht: Ben je aanwezig op de vergadering?

Volgende email wordt verstuurd:
Verzender: John Doe (johndoe@gmail.com)
Ontvanger: Phyllys Blissett (pblissett5@microsoft.com)
Titel: Aanwezigheid
Bericht: Ben je aanwezig op de vergadering?
```

## Fuzz Test Cases

Below are the automatically generated input/output expectations.

---

### Case 1

**Complete console output:**

```
Geef voornaam: 
Geef voornaam: Lara Mei
Geef familienaam: 
Geef familienaam: Peeters
Geef emailadres: planning@example.org
1. Ferrel Rings (frings0@state.tx.us)
2. Moyna Ewbank (mewbank1@sohu.com)
3. Melinda Wrefford (mwrefford2@globo.com)
4. Faunie Jordison (fjordison3@netscape.com)
5. Hedwig Bunker (hbunker4@storify.com)
6. Phyllys Blissett (pblissett5@microsoft.com)
7. Goldarina Houlton (ghoulton6@dyndns.org)
8. Obed Moughton (omoughton7@howstuffworks.com)
9. Sayre Tellenbroker (stellenbroker8@merriam-webster.com)
10. Angel Smalley (asmalley9@shop-pro.jp)
Kies ontvanger: 1
Geef titel: Bevestiging
Geef bericht: 
Ik stuur het verslag morgen door. Fijne dag!
Volgende email wordt verstuurd:
Verzender: Lara Mei Peeters (planning@example.org)
Ontvanger: Ferrel Rings (frings0@state.tx.us)
Titel: Bevestiging
Bericht: Ik stuur het verslag morgen door. Fijne dag!
```

**Input:**

```

Lara Mei

Peeters
planning@example.org
1
Bevestiging
Ik stuur het verslag morgen door. Fijne dag!
```

**Expected Output:**

```
1. Ferrel Rings (frings0@state.tx.us)
2. Moyna Ewbank (mewbank1@sohu.com)
3. Melinda Wrefford (mwrefford2@globo.com)
4. Faunie Jordison (fjordison3@netscape.com)
5. Hedwig Bunker (hbunker4@storify.com)
6. Phyllys Blissett (pblissett5@microsoft.com)
7. Goldarina Houlton (ghoulton6@dyndns.org)
8. Obed Moughton (omoughton7@howstuffworks.com)
9. Sayre Tellenbroker (stellenbroker8@merriam-webster.com)
10. Angel Smalley (asmalley9@shop-pro.jp)
Volgende email wordt verstuurd:
Verzender: Lara Mei Peeters (planning@example.org)
Ontvanger: Ferrel Rings (frings0@state.tx.us)
Titel: Bevestiging
Bericht: Ik stuur het verslag morgen door. Fijne dag!
```

---

### Case 2

**Complete console output:**

```
Geef voornaam: 
Geef voornaam: Marie-Lou
Geef familienaam: Van den Broeck
Geef emailadres: 
Geef emailadres: planning@example.org
1. Ferrel Rings (frings0@state.tx.us)
2. Moyna Ewbank (mewbank1@sohu.com)
3. Melinda Wrefford (mwrefford2@globo.com)
4. Faunie Jordison (fjordison3@netscape.com)
5. Hedwig Bunker (hbunker4@storify.com)
6. Phyllys Blissett (pblissett5@microsoft.com)
7. Goldarina Houlton (ghoulton6@dyndns.org)
8. Obed Moughton (omoughton7@howstuffworks.com)
9. Sayre Tellenbroker (stellenbroker8@merriam-webster.com)
10. Angel Smalley (asmalley9@shop-pro.jp)
Kies ontvanger: 8
Geef titel: Bevestiging
Geef bericht: 
Kan je om 10.30 uur aanwezig zijn?
Volgende email wordt verstuurd:
Verzender: Marie-Lou Van den Broeck (planning@example.org)
Ontvanger: Obed Moughton (omoughton7@howstuffworks.com)
Titel: Bevestiging
Bericht: Kan je om 10.30 uur aanwezig zijn?
```

**Input:**

```

Marie-Lou
Van den Broeck

planning@example.org
8
Bevestiging
Kan je om 10.30 uur aanwezig zijn?
```

**Expected Output:**

```
1. Ferrel Rings (frings0@state.tx.us)
2. Moyna Ewbank (mewbank1@sohu.com)
3. Melinda Wrefford (mwrefford2@globo.com)
4. Faunie Jordison (fjordison3@netscape.com)
5. Hedwig Bunker (hbunker4@storify.com)
6. Phyllys Blissett (pblissett5@microsoft.com)
7. Goldarina Houlton (ghoulton6@dyndns.org)
8. Obed Moughton (omoughton7@howstuffworks.com)
9. Sayre Tellenbroker (stellenbroker8@merriam-webster.com)
10. Angel Smalley (asmalley9@shop-pro.jp)
Volgende email wordt verstuurd:
Verzender: Marie-Lou Van den Broeck (planning@example.org)
Ontvanger: Obed Moughton (omoughton7@howstuffworks.com)
Titel: Bevestiging
Bericht: Kan je om 10.30 uur aanwezig zijn?
```

---

### Case 3

**Complete console output:**

```
Geef voornaam: Lara Mei
Geef familienaam: Peeters
Geef emailadres: contact.team@example.net
1. Ferrel Rings (frings0@state.tx.us)
2. Moyna Ewbank (mewbank1@sohu.com)
3. Melinda Wrefford (mwrefford2@globo.com)
4. Faunie Jordison (fjordison3@netscape.com)
5. Hedwig Bunker (hbunker4@storify.com)
6. Phyllys Blissett (pblissett5@microsoft.com)
7. Goldarina Houlton (ghoulton6@dyndns.org)
8. Obed Moughton (omoughton7@howstuffworks.com)
9. Sayre Tellenbroker (stellenbroker8@merriam-webster.com)
10. Angel Smalley (asmalley9@shop-pro.jp)
Kies ontvanger: 6
Geef titel: Vraag over de planning?
Geef bericht: 
Kan je om 10.30 uur aanwezig zijn?
Volgende email wordt verstuurd:
Verzender: Lara Mei Peeters (contact.team@example.net)
Ontvanger: Phyllys Blissett (pblissett5@microsoft.com)
Titel: Vraag over de planning?
Bericht: Kan je om 10.30 uur aanwezig zijn?
```

**Input:**

```
Lara Mei
Peeters
contact.team@example.net
6
Vraag over de planning?
Kan je om 10.30 uur aanwezig zijn?
```

**Expected Output:**

```
1. Ferrel Rings (frings0@state.tx.us)
2. Moyna Ewbank (mewbank1@sohu.com)
3. Melinda Wrefford (mwrefford2@globo.com)
4. Faunie Jordison (fjordison3@netscape.com)
5. Hedwig Bunker (hbunker4@storify.com)
6. Phyllys Blissett (pblissett5@microsoft.com)
7. Goldarina Houlton (ghoulton6@dyndns.org)
8. Obed Moughton (omoughton7@howstuffworks.com)
9. Sayre Tellenbroker (stellenbroker8@merriam-webster.com)
10. Angel Smalley (asmalley9@shop-pro.jp)
Volgende email wordt verstuurd:
Verzender: Lara Mei Peeters (contact.team@example.net)
Ontvanger: Phyllys Blissett (pblissett5@microsoft.com)
Titel: Vraag over de planning?
Bericht: Kan je om 10.30 uur aanwezig zijn?
```

---

### Case 4

**Complete console output:**

```
Geef voornaam: Lara Mei
Geef familienaam: De Smet
Geef emailadres: afzender+test@example.com
1. Ferrel Rings (frings0@state.tx.us)
2. Moyna Ewbank (mewbank1@sohu.com)
3. Melinda Wrefford (mwrefford2@globo.com)
4. Faunie Jordison (fjordison3@netscape.com)
5. Hedwig Bunker (hbunker4@storify.com)
6. Phyllys Blissett (pblissett5@microsoft.com)
7. Goldarina Houlton (ghoulton6@dyndns.org)
8. Obed Moughton (omoughton7@howstuffworks.com)
9. Sayre Tellenbroker (stellenbroker8@merriam-webster.com)
10. Angel Smalley (asmalley9@shop-pro.jp)
Kies ontvanger: 8
Geef titel: Vraag over de planning?
Geef bericht: 
De vergadering gaat door in lokaal B12.
Volgende email wordt verstuurd:
Verzender: Lara Mei De Smet (afzender+test@example.com)
Ontvanger: Obed Moughton (omoughton7@howstuffworks.com)
Titel: Vraag over de planning?
Bericht: De vergadering gaat door in lokaal B12.
```

**Input:**

```
Lara Mei
De Smet
afzender+test@example.com
8
Vraag over de planning?
De vergadering gaat door in lokaal B12.
```

**Expected Output:**

```
1. Ferrel Rings (frings0@state.tx.us)
2. Moyna Ewbank (mewbank1@sohu.com)
3. Melinda Wrefford (mwrefford2@globo.com)
4. Faunie Jordison (fjordison3@netscape.com)
5. Hedwig Bunker (hbunker4@storify.com)
6. Phyllys Blissett (pblissett5@microsoft.com)
7. Goldarina Houlton (ghoulton6@dyndns.org)
8. Obed Moughton (omoughton7@howstuffworks.com)
9. Sayre Tellenbroker (stellenbroker8@merriam-webster.com)
10. Angel Smalley (asmalley9@shop-pro.jp)
Volgende email wordt verstuurd:
Verzender: Lara Mei De Smet (afzender+test@example.com)
Ontvanger: Obed Moughton (omoughton7@howstuffworks.com)
Titel: Vraag over de planning?
Bericht: De vergadering gaat door in lokaal B12.
```

---

### Case 5

**Complete console output:**

```
Geef voornaam: Jules
Geef familienaam: Van den Broeck
Geef emailadres: 
Geef emailadres: contact.team@example.net
1. Ferrel Rings (frings0@state.tx.us)
2. Moyna Ewbank (mewbank1@sohu.com)
3. Melinda Wrefford (mwrefford2@globo.com)
4. Faunie Jordison (fjordison3@netscape.com)
5. Hedwig Bunker (hbunker4@storify.com)
6. Phyllys Blissett (pblissett5@microsoft.com)
7. Goldarina Houlton (ghoulton6@dyndns.org)
8. Obed Moughton (omoughton7@howstuffworks.com)
9. Sayre Tellenbroker (stellenbroker8@merriam-webster.com)
10. Angel Smalley (asmalley9@shop-pro.jp)
Kies ontvanger: 3
Geef titel: Bevestiging
Geef bericht: 
Kan je om 10.30 uur aanwezig zijn?
Volgende email wordt verstuurd:
Verzender: Jules Van den Broeck (contact.team@example.net)
Ontvanger: Melinda Wrefford (mwrefford2@globo.com)
Titel: Bevestiging
Bericht: Kan je om 10.30 uur aanwezig zijn?
```

**Input:**

```
Jules
Van den Broeck

contact.team@example.net
3
Bevestiging
Kan je om 10.30 uur aanwezig zijn?
```

**Expected Output:**

```
1. Ferrel Rings (frings0@state.tx.us)
2. Moyna Ewbank (mewbank1@sohu.com)
3. Melinda Wrefford (mwrefford2@globo.com)
4. Faunie Jordison (fjordison3@netscape.com)
5. Hedwig Bunker (hbunker4@storify.com)
6. Phyllys Blissett (pblissett5@microsoft.com)
7. Goldarina Houlton (ghoulton6@dyndns.org)
8. Obed Moughton (omoughton7@howstuffworks.com)
9. Sayre Tellenbroker (stellenbroker8@merriam-webster.com)
10. Angel Smalley (asmalley9@shop-pro.jp)
Volgende email wordt verstuurd:
Verzender: Jules Van den Broeck (contact.team@example.net)
Ontvanger: Melinda Wrefford (mwrefford2@globo.com)
Titel: Bevestiging
Bericht: Kan je om 10.30 uur aanwezig zijn?
```

---

### Case 6

**Complete console output:**

```
Geef voornaam: 
Geef voornaam: 
Geef voornaam: Cato
Geef familienaam: 
Geef familienaam: Peeters
Geef emailadres: afzender+test@example.com
1. Ferrel Rings (frings0@state.tx.us)
2. Moyna Ewbank (mewbank1@sohu.com)
3. Melinda Wrefford (mwrefford2@globo.com)
4. Faunie Jordison (fjordison3@netscape.com)
5. Hedwig Bunker (hbunker4@storify.com)
6. Phyllys Blissett (pblissett5@microsoft.com)
7. Goldarina Houlton (ghoulton6@dyndns.org)
8. Obed Moughton (omoughton7@howstuffworks.com)
9. Sayre Tellenbroker (stellenbroker8@merriam-webster.com)
10. Angel Smalley (asmalley9@shop-pro.jp)
Kies ontvanger: 1
Geef titel: Afspraak op maandag
Geef bericht: 
De vergadering gaat door in lokaal B12.
Volgende email wordt verstuurd:
Verzender: Cato Peeters (afzender+test@example.com)
Ontvanger: Ferrel Rings (frings0@state.tx.us)
Titel: Afspraak op maandag
Bericht: De vergadering gaat door in lokaal B12.
```

**Input:**

```


Cato

Peeters
afzender+test@example.com
1
Afspraak op maandag
De vergadering gaat door in lokaal B12.
```

**Expected Output:**

```
1. Ferrel Rings (frings0@state.tx.us)
2. Moyna Ewbank (mewbank1@sohu.com)
3. Melinda Wrefford (mwrefford2@globo.com)
4. Faunie Jordison (fjordison3@netscape.com)
5. Hedwig Bunker (hbunker4@storify.com)
6. Phyllys Blissett (pblissett5@microsoft.com)
7. Goldarina Houlton (ghoulton6@dyndns.org)
8. Obed Moughton (omoughton7@howstuffworks.com)
9. Sayre Tellenbroker (stellenbroker8@merriam-webster.com)
10. Angel Smalley (asmalley9@shop-pro.jp)
Volgende email wordt verstuurd:
Verzender: Cato Peeters (afzender+test@example.com)
Ontvanger: Ferrel Rings (frings0@state.tx.us)
Titel: Afspraak op maandag
Bericht: De vergadering gaat door in lokaal B12.
```

---

### Case 7

**Complete console output:**

```
Geef voornaam: Jules
Geef familienaam: 
Geef familienaam: Van den Broeck
Geef emailadres: planning@example.org
1. Ferrel Rings (frings0@state.tx.us)
2. Moyna Ewbank (mewbank1@sohu.com)
3. Melinda Wrefford (mwrefford2@globo.com)
4. Faunie Jordison (fjordison3@netscape.com)
5. Hedwig Bunker (hbunker4@storify.com)
6. Phyllys Blissett (pblissett5@microsoft.com)
7. Goldarina Houlton (ghoulton6@dyndns.org)
8. Obed Moughton (omoughton7@howstuffworks.com)
9. Sayre Tellenbroker (stellenbroker8@merriam-webster.com)
10. Angel Smalley (asmalley9@shop-pro.jp)
Kies ontvanger: 3
Geef titel: Vraag over de planning?
Geef bericht: 
Ik stuur het verslag morgen door. Fijne dag!
Volgende email wordt verstuurd:
Verzender: Jules Van den Broeck (planning@example.org)
Ontvanger: Melinda Wrefford (mwrefford2@globo.com)
Titel: Vraag over de planning?
Bericht: Ik stuur het verslag morgen door. Fijne dag!
```

**Input:**

```
Jules

Van den Broeck
planning@example.org
3
Vraag over de planning?
Ik stuur het verslag morgen door. Fijne dag!
```

**Expected Output:**

```
1. Ferrel Rings (frings0@state.tx.us)
2. Moyna Ewbank (mewbank1@sohu.com)
3. Melinda Wrefford (mwrefford2@globo.com)
4. Faunie Jordison (fjordison3@netscape.com)
5. Hedwig Bunker (hbunker4@storify.com)
6. Phyllys Blissett (pblissett5@microsoft.com)
7. Goldarina Houlton (ghoulton6@dyndns.org)
8. Obed Moughton (omoughton7@howstuffworks.com)
9. Sayre Tellenbroker (stellenbroker8@merriam-webster.com)
10. Angel Smalley (asmalley9@shop-pro.jp)
Volgende email wordt verstuurd:
Verzender: Jules Van den Broeck (planning@example.org)
Ontvanger: Melinda Wrefford (mwrefford2@globo.com)
Titel: Vraag over de planning?
Bericht: Ik stuur het verslag morgen door. Fijne dag!
```

---

### Case 8

**Complete console output:**

```
Geef voornaam: 
Geef voornaam: Marie-Lou
Geef familienaam: Van den Broeck
Geef emailadres: 
Geef emailadres: contact.team@example.net
1. Ferrel Rings (frings0@state.tx.us)
2. Moyna Ewbank (mewbank1@sohu.com)
3. Melinda Wrefford (mwrefford2@globo.com)
4. Faunie Jordison (fjordison3@netscape.com)
5. Hedwig Bunker (hbunker4@storify.com)
6. Phyllys Blissett (pblissett5@microsoft.com)
7. Goldarina Houlton (ghoulton6@dyndns.org)
8. Obed Moughton (omoughton7@howstuffworks.com)
9. Sayre Tellenbroker (stellenbroker8@merriam-webster.com)
10. Angel Smalley (asmalley9@shop-pro.jp)
Kies ontvanger: 6
Geef titel: Afspraak op maandag
Geef bericht: 
De vergadering gaat door in lokaal B12.
Volgende email wordt verstuurd:
Verzender: Marie-Lou Van den Broeck (contact.team@example.net)
Ontvanger: Phyllys Blissett (pblissett5@microsoft.com)
Titel: Afspraak op maandag
Bericht: De vergadering gaat door in lokaal B12.
```

**Input:**

```

Marie-Lou
Van den Broeck

contact.team@example.net
6
Afspraak op maandag
De vergadering gaat door in lokaal B12.
```

**Expected Output:**

```
1. Ferrel Rings (frings0@state.tx.us)
2. Moyna Ewbank (mewbank1@sohu.com)
3. Melinda Wrefford (mwrefford2@globo.com)
4. Faunie Jordison (fjordison3@netscape.com)
5. Hedwig Bunker (hbunker4@storify.com)
6. Phyllys Blissett (pblissett5@microsoft.com)
7. Goldarina Houlton (ghoulton6@dyndns.org)
8. Obed Moughton (omoughton7@howstuffworks.com)
9. Sayre Tellenbroker (stellenbroker8@merriam-webster.com)
10. Angel Smalley (asmalley9@shop-pro.jp)
Volgende email wordt verstuurd:
Verzender: Marie-Lou Van den Broeck (contact.team@example.net)
Ontvanger: Phyllys Blissett (pblissett5@microsoft.com)
Titel: Afspraak op maandag
Bericht: De vergadering gaat door in lokaal B12.
```

---

### Case 9

**Complete console output:**

```
Geef voornaam: Marie-Lou
Geef familienaam: D'Haene
Geef emailadres: afzender+test@example.com
1. Ferrel Rings (frings0@state.tx.us)
2. Moyna Ewbank (mewbank1@sohu.com)
3. Melinda Wrefford (mwrefford2@globo.com)
4. Faunie Jordison (fjordison3@netscape.com)
5. Hedwig Bunker (hbunker4@storify.com)
6. Phyllys Blissett (pblissett5@microsoft.com)
7. Goldarina Houlton (ghoulton6@dyndns.org)
8. Obed Moughton (omoughton7@howstuffworks.com)
9. Sayre Tellenbroker (stellenbroker8@merriam-webster.com)
10. Angel Smalley (asmalley9@shop-pro.jp)
Kies ontvanger: 9
Geef titel: Afspraak op maandag
Geef bericht: 
Kan je om 10.30 uur aanwezig zijn?
Volgende email wordt verstuurd:
Verzender: Marie-Lou D'Haene (afzender+test@example.com)
Ontvanger: Sayre Tellenbroker (stellenbroker8@merriam-webster.com)
Titel: Afspraak op maandag
Bericht: Kan je om 10.30 uur aanwezig zijn?
```

**Input:**

```
Marie-Lou
D'Haene
afzender+test@example.com
9
Afspraak op maandag
Kan je om 10.30 uur aanwezig zijn?
```

**Expected Output:**

```
1. Ferrel Rings (frings0@state.tx.us)
2. Moyna Ewbank (mewbank1@sohu.com)
3. Melinda Wrefford (mwrefford2@globo.com)
4. Faunie Jordison (fjordison3@netscape.com)
5. Hedwig Bunker (hbunker4@storify.com)
6. Phyllys Blissett (pblissett5@microsoft.com)
7. Goldarina Houlton (ghoulton6@dyndns.org)
8. Obed Moughton (omoughton7@howstuffworks.com)
9. Sayre Tellenbroker (stellenbroker8@merriam-webster.com)
10. Angel Smalley (asmalley9@shop-pro.jp)
Volgende email wordt verstuurd:
Verzender: Marie-Lou D'Haene (afzender+test@example.com)
Ontvanger: Sayre Tellenbroker (stellenbroker8@merriam-webster.com)
Titel: Afspraak op maandag
Bericht: Kan je om 10.30 uur aanwezig zijn?
```

---

### Case 10

**Complete console output:**

```
Geef voornaam: 
Geef voornaam: Lara Mei
Geef familienaam: D'Haene
Geef emailadres: afzender+test@example.com
1. Ferrel Rings (frings0@state.tx.us)
2. Moyna Ewbank (mewbank1@sohu.com)
3. Melinda Wrefford (mwrefford2@globo.com)
4. Faunie Jordison (fjordison3@netscape.com)
5. Hedwig Bunker (hbunker4@storify.com)
6. Phyllys Blissett (pblissett5@microsoft.com)
7. Goldarina Houlton (ghoulton6@dyndns.org)
8. Obed Moughton (omoughton7@howstuffworks.com)
9. Sayre Tellenbroker (stellenbroker8@merriam-webster.com)
10. Angel Smalley (asmalley9@shop-pro.jp)
Kies ontvanger: 4
Geef titel: Bevestiging
Geef bericht: 
Kan je om 10.30 uur aanwezig zijn?
Volgende email wordt verstuurd:
Verzender: Lara Mei D'Haene (afzender+test@example.com)
Ontvanger: Faunie Jordison (fjordison3@netscape.com)
Titel: Bevestiging
Bericht: Kan je om 10.30 uur aanwezig zijn?
```

**Input:**

```

Lara Mei
D'Haene
afzender+test@example.com
4
Bevestiging
Kan je om 10.30 uur aanwezig zijn?
```

**Expected Output:**

```
1. Ferrel Rings (frings0@state.tx.us)
2. Moyna Ewbank (mewbank1@sohu.com)
3. Melinda Wrefford (mwrefford2@globo.com)
4. Faunie Jordison (fjordison3@netscape.com)
5. Hedwig Bunker (hbunker4@storify.com)
6. Phyllys Blissett (pblissett5@microsoft.com)
7. Goldarina Houlton (ghoulton6@dyndns.org)
8. Obed Moughton (omoughton7@howstuffworks.com)
9. Sayre Tellenbroker (stellenbroker8@merriam-webster.com)
10. Angel Smalley (asmalley9@shop-pro.jp)
Volgende email wordt verstuurd:
Verzender: Lara Mei D'Haene (afzender+test@example.com)
Ontvanger: Faunie Jordison (fjordison3@netscape.com)
Titel: Bevestiging
Bericht: Kan je om 10.30 uur aanwezig zijn?
```

---

### Case 11

**Complete console output:**

```
Geef voornaam: Jules
Geef familienaam: De Smet
Geef emailadres: afzender+test@example.com
1. Ferrel Rings (frings0@state.tx.us)
2. Moyna Ewbank (mewbank1@sohu.com)
3. Melinda Wrefford (mwrefford2@globo.com)
4. Faunie Jordison (fjordison3@netscape.com)
5. Hedwig Bunker (hbunker4@storify.com)
6. Phyllys Blissett (pblissett5@microsoft.com)
7. Goldarina Houlton (ghoulton6@dyndns.org)
8. Obed Moughton (omoughton7@howstuffworks.com)
9. Sayre Tellenbroker (stellenbroker8@merriam-webster.com)
10. Angel Smalley (asmalley9@shop-pro.jp)
Kies ontvanger: 3
Geef titel: Afspraak op maandag
Geef bericht: 
Ik stuur het verslag morgen door. Fijne dag!
Volgende email wordt verstuurd:
Verzender: Jules De Smet (afzender+test@example.com)
Ontvanger: Melinda Wrefford (mwrefford2@globo.com)
Titel: Afspraak op maandag
Bericht: Ik stuur het verslag morgen door. Fijne dag!
```

**Input:**

```
Jules
De Smet
afzender+test@example.com
3
Afspraak op maandag
Ik stuur het verslag morgen door. Fijne dag!
```

**Expected Output:**

```
1. Ferrel Rings (frings0@state.tx.us)
2. Moyna Ewbank (mewbank1@sohu.com)
3. Melinda Wrefford (mwrefford2@globo.com)
4. Faunie Jordison (fjordison3@netscape.com)
5. Hedwig Bunker (hbunker4@storify.com)
6. Phyllys Blissett (pblissett5@microsoft.com)
7. Goldarina Houlton (ghoulton6@dyndns.org)
8. Obed Moughton (omoughton7@howstuffworks.com)
9. Sayre Tellenbroker (stellenbroker8@merriam-webster.com)
10. Angel Smalley (asmalley9@shop-pro.jp)
Volgende email wordt verstuurd:
Verzender: Jules De Smet (afzender+test@example.com)
Ontvanger: Melinda Wrefford (mwrefford2@globo.com)
Titel: Afspraak op maandag
Bericht: Ik stuur het verslag morgen door. Fijne dag!
```

---

### Case 12

**Complete console output:**

```
Geef voornaam: Jules
Geef familienaam: Peeters
Geef emailadres: contact.team@example.net
1. Ferrel Rings (frings0@state.tx.us)
2. Moyna Ewbank (mewbank1@sohu.com)
3. Melinda Wrefford (mwrefford2@globo.com)
4. Faunie Jordison (fjordison3@netscape.com)
5. Hedwig Bunker (hbunker4@storify.com)
6. Phyllys Blissett (pblissett5@microsoft.com)
7. Goldarina Houlton (ghoulton6@dyndns.org)
8. Obed Moughton (omoughton7@howstuffworks.com)
9. Sayre Tellenbroker (stellenbroker8@merriam-webster.com)
10. Angel Smalley (asmalley9@shop-pro.jp)
Kies ontvanger: 3
Geef titel: Bevestiging
Geef bericht: 
De vergadering gaat door in lokaal B12.
Volgende email wordt verstuurd:
Verzender: Jules Peeters (contact.team@example.net)
Ontvanger: Melinda Wrefford (mwrefford2@globo.com)
Titel: Bevestiging
Bericht: De vergadering gaat door in lokaal B12.
```

**Input:**

```
Jules
Peeters
contact.team@example.net
3
Bevestiging
De vergadering gaat door in lokaal B12.
```

**Expected Output:**

```
1. Ferrel Rings (frings0@state.tx.us)
2. Moyna Ewbank (mewbank1@sohu.com)
3. Melinda Wrefford (mwrefford2@globo.com)
4. Faunie Jordison (fjordison3@netscape.com)
5. Hedwig Bunker (hbunker4@storify.com)
6. Phyllys Blissett (pblissett5@microsoft.com)
7. Goldarina Houlton (ghoulton6@dyndns.org)
8. Obed Moughton (omoughton7@howstuffworks.com)
9. Sayre Tellenbroker (stellenbroker8@merriam-webster.com)
10. Angel Smalley (asmalley9@shop-pro.jp)
Volgende email wordt verstuurd:
Verzender: Jules Peeters (contact.team@example.net)
Ontvanger: Melinda Wrefford (mwrefford2@globo.com)
Titel: Bevestiging
Bericht: De vergadering gaat door in lokaal B12.
```

---

### Case 13

**Complete console output:**

```
Geef voornaam: 
Geef voornaam: 
Geef voornaam: Lara Mei
Geef familienaam: 
Geef familienaam: D'Haene
Geef emailadres: contact.team@example.net
1. Ferrel Rings (frings0@state.tx.us)
2. Moyna Ewbank (mewbank1@sohu.com)
3. Melinda Wrefford (mwrefford2@globo.com)
4. Faunie Jordison (fjordison3@netscape.com)
5. Hedwig Bunker (hbunker4@storify.com)
6. Phyllys Blissett (pblissett5@microsoft.com)
7. Goldarina Houlton (ghoulton6@dyndns.org)
8. Obed Moughton (omoughton7@howstuffworks.com)
9. Sayre Tellenbroker (stellenbroker8@merriam-webster.com)
10. Angel Smalley (asmalley9@shop-pro.jp)
Kies ontvanger: 7
Geef titel: Vraag over de planning?
Geef bericht: 
De vergadering gaat door in lokaal B12.
Volgende email wordt verstuurd:
Verzender: Lara Mei D'Haene (contact.team@example.net)
Ontvanger: Goldarina Houlton (ghoulton6@dyndns.org)
Titel: Vraag over de planning?
Bericht: De vergadering gaat door in lokaal B12.
```

**Input:**

```


Lara Mei

D'Haene
contact.team@example.net
7
Vraag over de planning?
De vergadering gaat door in lokaal B12.
```

**Expected Output:**

```
1. Ferrel Rings (frings0@state.tx.us)
2. Moyna Ewbank (mewbank1@sohu.com)
3. Melinda Wrefford (mwrefford2@globo.com)
4. Faunie Jordison (fjordison3@netscape.com)
5. Hedwig Bunker (hbunker4@storify.com)
6. Phyllys Blissett (pblissett5@microsoft.com)
7. Goldarina Houlton (ghoulton6@dyndns.org)
8. Obed Moughton (omoughton7@howstuffworks.com)
9. Sayre Tellenbroker (stellenbroker8@merriam-webster.com)
10. Angel Smalley (asmalley9@shop-pro.jp)
Volgende email wordt verstuurd:
Verzender: Lara Mei D'Haene (contact.team@example.net)
Ontvanger: Goldarina Houlton (ghoulton6@dyndns.org)
Titel: Vraag over de planning?
Bericht: De vergadering gaat door in lokaal B12.
```

---

### Case 14

**Complete console output:**

```
Geef voornaam: Marie-Lou
Geef familienaam: Van den Broeck
Geef emailadres: 
Geef emailadres: planning@example.org
1. Ferrel Rings (frings0@state.tx.us)
2. Moyna Ewbank (mewbank1@sohu.com)
3. Melinda Wrefford (mwrefford2@globo.com)
4. Faunie Jordison (fjordison3@netscape.com)
5. Hedwig Bunker (hbunker4@storify.com)
6. Phyllys Blissett (pblissett5@microsoft.com)
7. Goldarina Houlton (ghoulton6@dyndns.org)
8. Obed Moughton (omoughton7@howstuffworks.com)
9. Sayre Tellenbroker (stellenbroker8@merriam-webster.com)
10. Angel Smalley (asmalley9@shop-pro.jp)
Kies ontvanger: 10
Geef titel: Bevestiging
Geef bericht: 
Kan je om 10.30 uur aanwezig zijn?
Volgende email wordt verstuurd:
Verzender: Marie-Lou Van den Broeck (planning@example.org)
Ontvanger: Angel Smalley (asmalley9@shop-pro.jp)
Titel: Bevestiging
Bericht: Kan je om 10.30 uur aanwezig zijn?
```

**Input:**

```
Marie-Lou
Van den Broeck

planning@example.org
10
Bevestiging
Kan je om 10.30 uur aanwezig zijn?
```

**Expected Output:**

```
1. Ferrel Rings (frings0@state.tx.us)
2. Moyna Ewbank (mewbank1@sohu.com)
3. Melinda Wrefford (mwrefford2@globo.com)
4. Faunie Jordison (fjordison3@netscape.com)
5. Hedwig Bunker (hbunker4@storify.com)
6. Phyllys Blissett (pblissett5@microsoft.com)
7. Goldarina Houlton (ghoulton6@dyndns.org)
8. Obed Moughton (omoughton7@howstuffworks.com)
9. Sayre Tellenbroker (stellenbroker8@merriam-webster.com)
10. Angel Smalley (asmalley9@shop-pro.jp)
Volgende email wordt verstuurd:
Verzender: Marie-Lou Van den Broeck (planning@example.org)
Ontvanger: Angel Smalley (asmalley9@shop-pro.jp)
Titel: Bevestiging
Bericht: Kan je om 10.30 uur aanwezig zijn?
```

---

### Case 15

**Complete console output:**

```
Geef voornaam: Lara Mei
Geef familienaam: De Smet
Geef emailadres: afzender+test@example.com
1. Ferrel Rings (frings0@state.tx.us)
2. Moyna Ewbank (mewbank1@sohu.com)
3. Melinda Wrefford (mwrefford2@globo.com)
4. Faunie Jordison (fjordison3@netscape.com)
5. Hedwig Bunker (hbunker4@storify.com)
6. Phyllys Blissett (pblissett5@microsoft.com)
7. Goldarina Houlton (ghoulton6@dyndns.org)
8. Obed Moughton (omoughton7@howstuffworks.com)
9. Sayre Tellenbroker (stellenbroker8@merriam-webster.com)
10. Angel Smalley (asmalley9@shop-pro.jp)
Kies ontvanger: 1
Geef titel: Afspraak op maandag
Geef bericht: 
Ik stuur het verslag morgen door. Fijne dag!
Volgende email wordt verstuurd:
Verzender: Lara Mei De Smet (afzender+test@example.com)
Ontvanger: Ferrel Rings (frings0@state.tx.us)
Titel: Afspraak op maandag
Bericht: Ik stuur het verslag morgen door. Fijne dag!
```

**Input:**

```
Lara Mei
De Smet
afzender+test@example.com
1
Afspraak op maandag
Ik stuur het verslag morgen door. Fijne dag!
```

**Expected Output:**

```
1. Ferrel Rings (frings0@state.tx.us)
2. Moyna Ewbank (mewbank1@sohu.com)
3. Melinda Wrefford (mwrefford2@globo.com)
4. Faunie Jordison (fjordison3@netscape.com)
5. Hedwig Bunker (hbunker4@storify.com)
6. Phyllys Blissett (pblissett5@microsoft.com)
7. Goldarina Houlton (ghoulton6@dyndns.org)
8. Obed Moughton (omoughton7@howstuffworks.com)
9. Sayre Tellenbroker (stellenbroker8@merriam-webster.com)
10. Angel Smalley (asmalley9@shop-pro.jp)
Volgende email wordt verstuurd:
Verzender: Lara Mei De Smet (afzender+test@example.com)
Ontvanger: Ferrel Rings (frings0@state.tx.us)
Titel: Afspraak op maandag
Bericht: Ik stuur het verslag morgen door. Fijne dag!
```

---
