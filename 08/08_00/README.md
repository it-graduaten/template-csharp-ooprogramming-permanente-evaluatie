# 08_00

## Klassen

![Klassendiagram](svg/Overview.svg)

### Balk

- Methode `BepaalKleur()` geeft 'groen' als tekstuele returnwaarde
- Methode `BerekenOppervlakte()` geeft de oppervlakte van de balk terug Formule: Breedte x Hoogte

### Driehoek

- Methode `BepaalKleur()` geeft 'rood' als tekstuele returnwaarde
- Methode `BerekenOppervlakte()` geeft de oppervlakte van de driehoek terug Formule: (Breedte x Hoogte) / 2

## Voorbeeld consoleapplicatie

Een `Balk` en een `Driehoek` implementeren allebei de interfaces `IVeelhoek` en `IKleur`. De methode `ToonVorm` ontvangt hetzelfde object via beide interfaces en toont de kleur, afmetingen en oppervlakte.

```csharp
Balk balk = new Balk(4, 3);
Driehoek driehoek = new Driehoek(4, 3);

ToonVorm(balk, balk);
ToonVorm(driehoek, driehoek);

void ToonVorm(IVeelhoek veelhoek, IKleur kleur)
{
    Console.WriteLine($"Vorm: {veelhoek.GetType().Name}");
    Console.WriteLine($"Kleur: {kleur.BepaalKleur()}");
    Console.WriteLine($"Breedte: {veelhoek.Breedte}");
    Console.WriteLine($"Hoogte: {veelhoek.Hoogte}");
    Console.WriteLine($"Oppervlakte: {veelhoek.BerekenOppervlakte()}");
    Console.WriteLine();
}
```

### Voorbeeld 1: balk

Bij een breedte van `4` en een hoogte van `3` is de oppervlakte `4 x 3 = 12`.

```text
Vorm: Balk
Kleur: groen
Breedte: 4
Hoogte: 3
Oppervlakte: 12
```

### Voorbeeld 2: driehoek

Bij dezelfde afmetingen is de oppervlakte van de driehoek `(4 x 3) / 2 = 6`.

```text
Vorm: Driehoek
Kleur: rood
Breedte: 4
Hoogte: 3
Oppervlakte: 6
```

## Fuzz Test Cases

Below are the automatically generated input/output expectations.

---

### Case 1

**Complete console output:**

```
Vorm: Balk
Kleur: groen
Breedte: 4
Hoogte: 3
Oppervlakte: 12

Vorm: Driehoek
Kleur: rood
Breedte: 4
Hoogte: 3
Oppervlakte: 6
```

**Input:**

```
```

**Expected Output:**

```
Vorm: Balk
Kleur: groen
Breedte: 4
Hoogte: 3
Oppervlakte: 12
Vorm: Driehoek
Kleur: rood
Breedte: 4
Hoogte: 3
Oppervlakte: 6
```

---
