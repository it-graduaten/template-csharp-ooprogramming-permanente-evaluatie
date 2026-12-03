# 07_02

## Voorbeeld: abstracte klasse `Voertuig`

Deze oefenmap bevatte geen verdere opdrachtomschrijving. Dit voorbeeld gebruikt abstracte klassen zoals in de vorige oefeningen: `Voertuig` bevat gedeelde gegevens en gedrag, terwijl de concrete voertuigklassen zelf bepalen hoe `Start()` werkt.

`Voertuig` bewaart de modelnaam. De abstracte methode `Start()` wordt overschreven door `ElektrischeWagen` en `BenzineWagen`. De gewone methode `Stop()` is voor beide voertuigen hetzelfde.

## Voorbeeldcode

De consoleapplicatie bewaart beide objecten in een lijst van het basistype `Voertuig`. De lus roept dezelfde methodes aan voor elk object:

```csharp
List<Voertuig> voertuigen = new List<Voertuig>
{
    new ElektrischeWagen("Tesla Model 3"),
    new BenzineWagen("Toyota Corolla")
};

foreach (Voertuig voertuig in voertuigen)
{
    Console.WriteLine(voertuig.Start());
    Console.WriteLine(voertuig.Stop());
    Console.WriteLine();
}
```

## Voorbeelduitvoer

De eerste regel verschilt per voertuig, omdat elke subklasse `Start()` op haar eigen manier uitvoert. De stopmelding komt uit de gedeelde methode in `Voertuig`.

```text
Tesla Model 3 start met de elektromotor.
Tesla Model 3 is gestopt.

Toyota Corolla start met de benzinemotor.
Toyota Corolla is gestopt.
```

## Fuzz Test Cases

Below are the automatically generated input/output expectations.

---

### Case 1

**Complete console output:**

```
Tesla Model 3 start met de elektromotor.
Tesla Model 3 is gestopt.

Toyota Corolla start met de benzinemotor.
Toyota Corolla is gestopt.
```

**Input:**

```
```

**Expected Output:**

```
Tesla Model 3 start met de elektromotor.
Tesla Model 3 is gestopt.
Toyota Corolla start met de benzinemotor.
Toyota Corolla is gestopt.
```

---
