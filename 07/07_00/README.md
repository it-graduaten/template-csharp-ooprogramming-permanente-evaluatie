# 07_00

## Klassen

![Klassendiagram](svg/Overview.svg)

### Dier

- Abstracte property `IsZoogdier` is een read-only property
- Abstracte methode `Voeren()` geeft een tekstuele returnwaarde
- Abstracte methode `MaakGeluid()` geeft een tekstuele returnwaarde
- Niet-abstracte methode `Slaap()` geeft 'Zzz' als tekstuele returnwaarde

### Beer

- Property `IsZoogdier` geeft een positieve returnwaarde
- Methode `Voeren()` geeft 'RAWR!' als tekstuele returnwaarde
- Methode `MaakGeluid()` geeft 'GROM!' als tekstuele returnwaarde

### Kikker

- Property `IsZoogdier` geeft een negatieve returnwaarde
- Methode `Voeren()` geeft 'Ribbit!' als tekstuele returnwaarde
- Methode `MaakGeluid()` geeft 'Kwaak!' als tekstuele returnwaarde

## Voorbeelden

De consoleapplicatie maakt een lijst met een beer en een kikker. Beide objecten worden als `Dier` behandeld. De lus roept dezelfde methodes aan; door de overrides geeft elk dier zijn eigen waarden terug.

```csharp
List<Dier> dieren = new List<Dier>
{
    new Beer(),
    new Kikker()
};

foreach (Dier dier in dieren)
{
    string isZoogdier = dier.IsZoogdier ? "Ja" : "Nee";

    Console.WriteLine($"Dier: {dier.GetType().Name}");
    Console.WriteLine($"Zoogdier: {isZoogdier}");
    Console.WriteLine($"Voeren: {dier.Voeren()}");
    Console.WriteLine($"Geluid: {dier.MaakGeluid()}");
    Console.WriteLine($"Slaap: {dier.Slaap()}");
    Console.WriteLine();
}
```

De uitvoer bevat voor beide dieren de resultaten van de abstracte methodes en de gedeelde `Slaap()`-methode:

```text
Dier: Beer
Zoogdier: Ja
Voeren: RAWR!
Geluid: GROM!
Slaap: Zzz

Dier: Kikker
Zoogdier: Nee
Voeren: Ribbit!
Geluid: Kwaak!
Slaap: Zzz
```

## Fuzz Test Cases

Below are the automatically generated input/output expectations.

---

### Case 1

**Complete console output:**

```
Dier: Beer
Zoogdier: Ja
Voeren: RAWR!
Geluid: GROM!
Slaap: Zzz

Dier: Kikker
Zoogdier: Nee
Voeren: Ribbit!
Geluid: Kwaak!
Slaap: Zzz
```

**Input:**

```
```

**Expected Output:**

```
Dier: Beer
Zoogdier: Ja
Voeren: RAWR!
Geluid: GROM!
Slaap: Zzz
Dier: Kikker
Zoogdier: Nee
Voeren: Ribbit!
Geluid: Kwaak!
Slaap: Zzz
```

---
