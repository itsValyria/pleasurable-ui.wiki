# 📅 13-05-2024 | Sprintplanning

Vandaag begint sprint 11! Ik kon er helaas niet bij zijn, omdat ik in 
bed lag met ernstige migraine. Zodra het een beetje ging ben ik dus toch maar aan de slag gegaan!

Deze week gaan we met ons team een interactieve website ontwerpen en maken. We gaan ook werken in branches. Het doel is om een pleasurable website neer te zetten aan het einde van deze sprint.

## 1️⃣ | Week 1

### Taken

1. Leertaak Pleasurable UI
2. Deeltaak Progressive Enhancement
3. Deeltaak JS Fundamentals

### Checkpoints
* 17-05 - 2.4.3 - Code/Design Review

## 2️⃣ | Week 2

### Checkpoints
* 24-05 - 2.4.3 - Code/Design Review

### Other
* 24-05 - We <3 Web met Sanne van Spotify

## 3️⃣ | Week 3

### Checkpoints
* 31-05 - 2.1.2 - Retrospect

### Peer feedback
* 30-05 - 2.3.2 - Sprint Review
* 31-05 - 2.2.1 - Retrospect
* 31-05 - 2.2.2 - Retrospect
* 31-05 - 2.5.2 - Retrospect

# 📅 13-05-2024 | Team bespreking

Maandag is het team bijeen gekomen om deze sprint te bespreken. Ik was hier zelf niet bij, dus zal woensdag nog even moeten vragen of ik iets gemist heb. Van de foto zie ik in ieder geval dat de sitemap zo goed als ondervanderd is, wat goed is. Ook zijn er wat andere opties bij verzonnen voor het maken van een like, zoals een duimpje of upvote/downvote.... just like reddit! :p

![image](https://github.com/itsValyria/pleasurable-ui/assets/76444716/1672f071-1b6a-474c-b40f-6eb27050c899)

# 📅 13-05-2024 | Opzetten team project

Wij gaan werken op de repo van Koen. Ik heb zelf de repo ook geforked zodat ik een eigen wiki bij kan houden, dit vind ik zelf fijn werken. Koen heeft mij uitgenodigd als collaborator, en daardoor kan ik nu mee werken aan zijn repo. Woensdag krijgen we uitleg over werken met branches.

![image](https://github.com/itsValyria/pleasurable-ui/assets/76444716/6b024dd3-60cb-4fee-86ce-935d3554c40b)

# 📅 14-05-2024 | Sitemap & UML-diagram

Dit is de sitemap/UML diagram van ons huidig project!

![image](https://github.com/itsValyria/pleasurable-ui/assets/76444716/4ac41e31-4597-41ff-acdb-0d701aae253c)

# 📅 14-05-2024 | Wireflow

Ook is er een Wireflow voor de like interactie, we willen eigenlijk nog een loading state toevoegen.

![image](https://github.com/itsValyria/pleasurable-ui/assets/76444716/5a0e46e4-a1d5-4cee-8b84-a8aa0e3a28aa)

# 📅 15-05-2024 | Werken met branches

Vandaag kregen we uitleg over het werken met branches, wij hebben nu ook allemaal een eigen branch aangemaakt.

![image](https://github.com/itsValyria/pleasurable-ui/assets/76444716/72808f81-44b8-4dc2-a8f5-c53e1aab47b4)

# 📅 15-05-2024 | Code afspraken

Ook hebben we wat algemene code afspraken gemaakt, zodat de code in de basis mooi en logisch blijft.

### Goed gebruik van spaties en witte regels voor overzicht

```css
// Zoals het moet
.main__index--overlay h2 {
  margin: 0.2em 0;
}

.main__index--overlay p {
  font-size: 1em;
}

// Zoals het niet moet
.main__index--overlay h2{
  margin: 0.2em 0;
}
.main__index--overlay p{
  font-size: 1em;
}
```

### Bij JavaScript code moet altijd een comment met uitleg

```js
// Zoals het moet
// Laat het laad element zien als JavaScript het doet
  loadingElements.forEach(function (loadingElement) {
    loadingElement.style.display = "block";
  });

  // Haal het laad element weg wanneer de DOM content geladen is
  loadingElements.forEach(function (loadingElement) {
    loadingElement.style.display = "none";
  });

// Zoals het niet moet
  loadingElements.forEach(function (loadingElement) {
    loadingElement.style.display = "block";
  });

  loadingElements.forEach(function (loadingElement) {
    loadingElement.style.display = "none";
  });
```

### Code formatting door middel van 2 space indents

```html
// Zoals het moet
      <nav class="navigation__pc">
        <ul class="navigation__pc--list">
          <li><a class="menu__item" href="#">Over ons</a></li>
          <li><a class="menu__item" href="/overzicht">Overzicht</a></li>
          <li><a class="menu__item" href="/faq">FAQ</a></li>
          <li><a class="menu__item" href="#">Contact</a></li>
        </ul>
      </nav>

// Zoals het niet moet
      <nav class="navigation__pc">
      <ul class="navigation__pc--list">
            <li><a class="menu__item" href="#">Over ons</a></li>
            <li><a class="menu__item" href="/overzicht">Overzicht</a></li>
            <li><a class="menu__item" href="/faq">FAQ</a></li>
            <li><a class="menu__item" href="#">Contact</a></li>
      </ul>
      </nav>
```

### Class naming

```css
// Zoals het moet
.block__element--modifier

// Bijvoorbeeld
.service__info
.service__info--active
// etc.

// Zoals het niet moet
.random-naam

// Bijvoorbeeld
.item
.item-ding
// etc.
```

# 📅 XX-05-2024 | View Transitions

Vandaag heb ik view transition toegevoegd aan de website, zodat er een fijne fade in is. Dit heb ik gedaan door de volgende regel toe te voegen in de HTML.

```html
    <meta name="view-transition" content="same-origin" />
```

Echter heb ik nog voor lange tijd moeite gehad, want het werkte niet en ik kon maar niet uitvogelen waarom niet. Na ongeveer 1,5 uur ermee te struggelen heb ik het aan Koen gevraagd en die gaf aan dat ik een instelling in mijn Chrome moest veranderen, omdat het nog een beta functie was. Toen kon ik wat gerichter googlen en heb ik de goede instelling gevonden.

# 📅 XX-05-2024 | Loading state like interaction

# 📅 XX-05-2024 | Form validation

# 📅 XX-05-2024 | Mobile First

# 📅 XX-05-2024 | Progressive Enhancement

# 📅 XX-05-2024 | Integreren

# 📅 XX-05-2024 | Testen

# 📅 XX-05-2024 | Sprint Review
