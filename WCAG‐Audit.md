## Light House Test:

Ik heb de websites van Ikea, C&A en Amazon getest en het resultaat is as volgt:

### Ikea:

![Screenshot 2023-10-16 113119](https://github.com/Abeeryu/all-human-wcag-audit/assets/144008500/11c44a02-e8ba-44b9-bf48-56cd4a0d04b7)

### C&A:

![Screenshot 2023-10-16 113438](https://github.com/Abeeryu/all-human-wcag-audit/assets/144008500/2b44692b-20b2-4256-9e3a-a68de1db4a04)

### Amazon:

![Screenshot 2023-10-16 114142](https://github.com/Abeeryu/all-human-wcag-audit/assets/144008500/f792bbc1-b24a-4946-b9ca-d3165fb2ad77)

# Wat heb ik gekozen:

Ik heb de website van C&A gekozen, omdat het het lagere test resultaat heb. Ik heb die errors gevonden:

# Errors die ik heb gevonden:

## 1. Knoppen hebben geen toegankelijke naam:

Wanneer een knop geen toegankelijke naam heeft, kondigen schermlezers deze aan als 'knop', waardoor deze onbruikbaar wordt voor gebruikers die afhankelijk zijn van schermlezers.

![Screenshot 2023-10-16 115449](https://github.com/Abeeryu/all-human-wcag-audit/assets/144008500/362beac0-3911-4c3f-8500-7139225bc06d)

### Oplossing voor dit probleem:

```
<button id="text">Name</button>
```

### 2. Images-elementen hebben geen [alt]-attributen:

Informatieve elementen moeten gericht zijn op korte, beschrijvende alternatieve tekst. Decoratieve elementen kunnen worden genegeerd met een leeg alt-attribuut.

![Screenshot 2023-10-16 115614](https://github.com/Abeeryu/all-human-wcag-audit/assets/144008500/01b71578-aea8-4ddc-af0b-55be96d180a7)

### Oplossing voor dit probleem:

Een alt-attribuut gebruiken, bijvoorbeeld:

```
<img src="photo.jpg" alt="Person">
```

### 3. <frame>- of <iframe>-elementen hebben geen titel:

Gebruikers van schermlezers vertrouwen op frametitels om de inhoud van frames te beschrijven.

![Screenshot 2023-10-16 115630](https://github.com/Abeeryu/all-human-wcag-audit/assets/144008500/43d53857-b186-41a5-9f5f-f8919afb76f8)

Je kan een titelattribuut aan een frame-element toevoegen, Bijvoorbeeld:

```
<iframe title="hello" src="#"></iframe>
```

### 4. links hebben geen herkenbare naam:

Linktekst (en alternatieve tekst voor afbeeldingen, indien gebruikt als links) die waarneembaar, uniek en focusbaar is, verbetert de navigatie-ervaring voor gebruikers van schermlezers.

![Screenshot 2023-10-16 115649](https://github.com/Abeeryu/all-human-wcag-audit/assets/144008500/cf937934-cb27-467f-bc22-35f222a14341)

### Oplossing voor dit probleem:

Je kan het fixen bij [aria-label= naam] te toevoegen aan de [a] element.

```
<a href="twitter.com" aria-label="twitter"></a>
```

### 5. Achtergrond- en voorgrondkleuren hebben onvoldoende contrastverhouding:

Low-contrast text is difficult or impossible for many users to read.

![Screenshot 2023-10-16 115703](https://github.com/Abeeryu/all-human-wcag-audit/assets/144008500/a714454d-6be5-491d-addd-738de0d24d54)

### Oplossing voor dit probleem:

Zorg voor een kleurcontrast van minimaal 4,5:1 voor kleine tekst of 3:1 voor grote tekst, zelfs als tekst deel uitmaakt van een afbeelding. Grote tekst is in de vereisten gedefinieerd als 18pt (24 CSS-pixels) of 14pt vet (19 CSS-pixels).


## Handmatige Test:

Een handmatige tests die in lighthouse worden genoemd:

![Screenshot 2023-10-19 222607](https://github.com/Abeeryu/all-human-wcag-audit/assets/144008500/996ac39a-c4c8-4000-a037-ddee953a7eb3)

### Keyboard navigatie test:

Ik heb een keyboard navigatie gedaan en het werkt goed. Als je de tabtoets alleen gebruikt wordt, woorden alleen de buttons genoemd dus niet de lijst items.

Ik heb {Tab} geklikt om door interactieve elementen op een webpagina te navigeren (links, knoppen, velden voor het invoeren van tekst, enz.).

### Screen reader test: NVDA Test:

Het werkt goed. Alles wordt op volgorde voorgelezen.

### Interactive elements test:

In de navigatie als je met de mouse aan de buttom doet, dan verschijnt een line daaronder. Hier zie je dat de hoever werkt goed bij alle buttons.

![Screenshot 2023-10-19 231716](https://github.com/Abeeryu/all-human-wcag-audit/assets/144008500/2010ab75-e12e-4ee6-ac91-dae8b85ea4f8)

Ook bij een andere buttons als je aan de button hoevert, zie je verandering in de achtergrond kleur van de button.

![Screenshot 2023-10-19 231728](https://github.com/Abeeryu/all-human-wcag-audit/assets/144008500/6a825104-c603-49df-a0e2-c53cc371bf70)


### Heading en landmarks test:

De pagina heeft een goede semantische stuctuur. Het begint met h1, h2 enzovoort.
