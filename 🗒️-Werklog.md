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

# 📅 16-05-2024 | View Transitions

Vandaag heb ik view transition toegevoegd aan de website, zodat er een fijne fade in is. Dit heb ik gedaan door de volgende regel toe te voegen in de HTML.

```html
    <meta name="view-transition" content="same-origin" />
```

Echter heb ik nog voor lange tijd moeite gehad, want het werkte niet en ik kon maar niet uitvogelen waarom niet. Na ongeveer 1,5 uur ermee te struggelen heb ik het aan Koen gevraagd en die gaf aan dat ik een instelling in mijn Chrome moest veranderen, omdat het nog een beta functie was. Toen kon ik wat gerichter googlen en heb ik de goede instelling gevonden.

# 📅 17-05-2023 | Stand up 2

### Wat heb je gedaan?
**Koen:** Ik heb ook view transitions toegevoegd. <br>
**Ryan:** Ik heb het formulier aangepast. <br>
**Eef:** Ik view transitions toegevoegd, en geprobeerd de loading state te doen op de like maar dit is (nog) niet gelukt.

### Wat ga je nog doen?
**Koen:** Ik ga verder met de andere feature issues. <br>
**Ryan:** Ik ga ook verder met de andere feature issues, en misschien nog wat verder op het formulier. <br>
**Eef:** Verder met de loading state, en misschien daarna wat werken aan form validation of de contact/over ons pagina maken.

### Loop je ergens vast?
**Koen:** Ja met mezelf, maar niet met de code. <br>
**Ryan:** Nog niet, maar dat zal vast nog komen. <br>
**Eef:** Ja, de loading state. Maar ik heb nog niet àlles geprobeerd, dus ik ga gewoon vrolijk door.

# 📅 17-05-2024 | Sprint Review eerste week

### Wat willen jullie opleveren?
Een complete website voor de Hallen, die alle pagina's heeft die op het UML diagram staan en die zo goed als helemaal werkt, voor zover dit haalbaar is.

### Hoe ver zijn jullie?
Pretty darn close, er missen nog 2 pagina's, deze staan voor komende week op de planning. Ryan en Koen werken verder aan de features die nog wat verbetering nodig hebben, zoals het formulier en de loading state.

### Wat moet er nog gedaan worden?
* De contct en over ons pagina moeten gemaakt worden
* Een placeholder voor initiatief images die niet laden
* Een loading state op de like interactie
* Werkende radio buttons op het formulier
* Algemene formulier verbteteringen

### Hoe gaat de samenwerking?
De samenwerking gaat goed, we overleggen vaak samen in de teamschat en helpen elkaar met vragen.

### Wat kan er beter?
We moeten het project board duidelijker verdelen en assignen. Ook gaan we hem beter invullen, want nog niet alles staat er in.

# 📅 20-05-2024 | Bouwen contact us page

Vandaag heb ik de contact pagina gebouwd, hierop is een formulier waar je contact op kunt nemen (dit werkt niet, is nergens aan verbonden.) Voor de styling heb ik dezelfde styling aangehouden als voor het service aanmeld formulier. Dit is het eindresultaat:

![image](https://github.com/itsValyria/pleasurable-ui/assets/76444716/fc0c24b5-7f81-4108-9c8c-582975584d8c)
![image](https://github.com/itsValyria/pleasurable-ui/assets/76444716/f01910d5-b04f-4c56-962b-c57d99a7bf38)

# 📅 21-05-2024 | Loading state like interaction

Na veel gezeur en gekrik met de loading state, is het eindelijk gelukt om deze te realiseren. Tijdens dit proces vond ik ook een bug, die ik later nog moet fixen.

De reden dat ik zo lang een probleem had met de loading state, kwam omdat er iets in server.js niet goed ging waardoor de fetch niet correct afrondde. Dit heb ik uiteindelijk op kunnen lossen, ik weet niet hoe het ontstaan is want het werkte voorheen wel. Ook vernaderde hij het hartje terug naar ```block```, terwijl dit ```flex``` moest zijn.

Hier onder zie je de uiteindelijke code voor de loading state, die dus best mee valt. Het was alles eromheen wat niet mee werkte.

```js
// Laat spinner zien, en haal het hartje weg
      heartIcon.style.display = "none";
      spinner.style.display = "block";

// ....

          console.log("Like count successfully updated");
          // Haal de spinner weg en laat het hartje zien als de like compleet is
          spinner.style.display = "none";
          heartIcon.style.display = "flex";
        })
        .catch(function (error) {
          console.error("Error updating likes count:", error);
          // Haal de spinner weg en laat het hartje zien als er een error is
          spinner.style.display = "none";
          heartIcon.style.display = "flex";
```

![image](https://github.com/itsValyria/pleasurable-ui/assets/76444716/7e79a7fa-cb30-438f-9c94-ca6a2fbeb347)

# 📅 21-05-2024 | Hotfix like-count bug

Er vond een bug plaats waarbij je bij het uitvinken van de checkbox (de like weghalen) toch een like count +1 had in de API, dit zag je pas na refresh van de pagina.

Ik heb dit opgelost door de client-side JavaScript te laten communiceren met de server-side JavaScript, op de volgende manier:

### Client
```js
      // Update de Like count in de Directus API
      fetch("/like", {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
        },
        body: JSON.stringify({ like_id: serviceId, isLike: isLike }),
      })
```

### Server
```js
    // Geef aan de server door of het een like of unlike is
    const likeIncrement = isLike ? 1 : -1;
    service.likes = (service.likes || 0) + likeIncrement;
```

# 📅 22-05-2023 | Stand up 3

### Wat heb je gedaan?
**Koen:** Ik ben begonnen met de JavaScript deeltaak, maar ik ben nog niet met de leertaak bezig geweest. <br>
**Ryan:** Ik ben nu bezig met de placeholder voor images, voor de leertaak ben ik nu daar mee bezig. <br>
**Eef:** Ik heb aan de loading state gewerkt, server.js refactored met wat bugfixes, en de contact pagina gemaakt.

### Wat ga je nog doen?
**Koen:** Ik ga me best doen om de loading states op knoppen te doen. <br>
**Ryan:** Voor de deeltaak kijk ik wat ik kan doen zodat het in de leertaak past. <br>
**Eef:** Ik ga de over ons pagina maken, werken aan de deeltaak, en dit hopelijk in de leertaak toepassen.

### Loop je ergens vast?
**Koen:** Ja, bij de pull requests, maar dit doen we vrijdag samen. <br>
**Ryan:** Nee. <br>
**Eef:** Neee!


# 📅 22-05-2024 | Pagination

Vandaag heb ik pagination toegevoegd aan de website, met progressive enhancement. Met client side code zorg ik dat er geen refresh plaatsvindt, door middel van een prevent default. Als je geen JavaScript hebt, is er een server-side fallback. Hiermee zorg ik ervoor dat deze interactie goed progressive enhanced is.

```js
event.preventDefault(); // Prevent default! WOOP!
```

### Code (server side)

```js
// GET-route voor de overzichtspagina met pagination en search
  app.get("/overzicht", function (request, response) {
    const page = parseInt(request.query.page) || 1; 
    const itemsPerPage = 6;
    const startIndex = (page - 1) * itemsPerPage;
    const endIndex = startIndex + itemsPerPage;
    const totalPages = Math.ceil(allAdvertisementsData.length / itemsPerPage);

    // Filter initiatieven op basis van de query, if provided!
    let servicesOnPage = allAdvertisementsData;
    const searchQuery = request.query.q;
    if (searchQuery) {
      servicesOnPage = allAdvertisementsData.filter(service =>
        service.title.toLowerCase().includes(searchQuery.toLowerCase())
      );
    } else {
      servicesOnPage = allAdvertisementsData.slice(startIndex, endIndex);
    }

    response.render("overzicht", {
      services: servicesOnPage,
      currentPage: page,
      totalPages: totalPages,
      searchQuery: searchQuery
    });
  });
```

### Code (client-side)

```js
  // Functie om een pagina op te halen via Fetch API
  function fetchPage(url) {
    fetch(url)
      .then(response => response.text())
      .then(html => {
        // Maak een DOM-parser aan
        const parser = new DOMParser();
        // Parse de HTML van de nieuwe pagina
        const newDocument = parser.parseFromString(html, 'text/html');
        // Selecteer de inhoud van de nieuwe pagina
        const newContent = newDocument.querySelector('.overzicht__container');
        // Selecteer de pagination van de nieuwe pagina
        const newPagination = newDocument.querySelector('.overzicht__pagination');

        // Controleer of zowel inhoud als pagination zijn gevonden, anders PROBLEMEN
        if (newContent && newPagination) {
          // Selecteer de container van de huidige pagina-inhoud
          const container = document.querySelector('.overzicht__container');
          // Vervang de inhoud van de container door de nieuwe inhoud
          container.innerHTML = newContent.innerHTML;

          // Selecteer de container van de pagination
          const paginationContainer = document.querySelector('.overzicht__pagination');
          // Vervang de inhoud van de pagination door de nieuwe pagination
          paginationContainer.innerHTML = newPagination.innerHTML;
        } else {
          console.error('Oeps! Geen inhoud of paginering gevonden in de respons.');
        }
      })
      .catch(error => {
        console.error('Fout bij het ophalen van de pagina:', error);
      });
  }
});
```

### Resultaat

![image](https://github.com/itsValyria/pleasurable-ui/assets/76444716/caf64c8f-c840-4031-954e-caf312a828e1)

# 📅 23-05-2024 | Search Bar

Vandaag heb ik een search bar toegevoegd aan de overzicht pagina, zodat je op titel kan zoeken. Het is mij nog niet gelukt om deze zonder refresh te doen (voor progressive enhancement), maar ik ben er wel mee bezig! Ook is er nog geen empty state, dit staat op de planning.

Met de code kijkt hij eigenlijk of er initiatieven zijn waarvan de titel overeenkomt met de input, en zo ja, dan laat hij alleen die zien. Helaas werkt ook de pagination nog niet in combinatie met de zoekresultaten, dat ging mij nog even de pet te boven.

### Code (server-side)

```js
  // GET-route voor de overzichtspagina met pagination en search
  app.get("/overzicht", function (request, response) {
    const page = parseInt(request.query.page) || 1; 
    const itemsPerPage = 6;
    const startIndex = (page - 1) * itemsPerPage;
    const endIndex = startIndex + itemsPerPage;
    const totalPages = Math.ceil(allAdvertisementsData.length / itemsPerPage);

    // Filter initiatieven op basis van de query, if provided!
    let servicesOnPage = allAdvertisementsData;
    const searchQuery = request.query.q;
    if (searchQuery) {
      servicesOnPage = allAdvertisementsData.filter(service =>
        service.title.toLowerCase().includes(searchQuery.toLowerCase())
      );
    } else {
      servicesOnPage = allAdvertisementsData.slice(startIndex, endIndex);
    }

    response.render("overzicht", {
      services: servicesOnPage,
      currentPage: page,
      totalPages: totalPages,
      searchQuery: searchQuery
    });
  });
```

### Resultaat

![image](https://github.com/itsValyria/pleasurable-ui/assets/76444716/8ce5502e-4f4f-41f6-8574-bf3dc86f6f79)

# 📅 26-05-2024 | Progressive Enhancement

Onderdelen uit mijn leertaak heb ik gebruikt voor de deeltaak [Progressive Enhancement](https://github.com/itsValyria/progressive-enhancement/wiki).

Zo heb ik volgends de principes van PE pagination gebouwd en is de like interactie ook grotendeels volgens PE. Mocht je meer informatie daarover willen lezen, check dan die wiki hierboven :)

# 📅 27-05-2024 | Empty State Search Bar

Vandaag heb ik gewerkt aan een empty state voor de search bar! Ik heb dit gedaan door de volgende regel toe te voegen aan de search route:

```js
    const noResultsMessage = filteredServices.length === 0 ? 'Geen resultaten gevonden.' : null;
```

Dit betekent eigenlijk van, als er geen gefilterde services zijn, dan komt dus dit message, en dat communiceert dan weer door met de EJS. Als er geen resultaat is, dan laat hij de div zien. Anders de normale content.

```ejs
  <% if (noResultsMessage) { %>
  <div class="no-results">
    <p>Oeps, geen resultaat gevonden!</p>
    <img src="/assets/notfound.svg" alt="No Results Found" class="no-results__image" />
  </div>
  <% } else { %>
    <!-- .... Content -->
  <% } %>
```

### Resultaat

![image](https://github.com/itsValyria/pleasurable-ui/assets/76444716/726c4632-5cb2-4fd4-ac01-9e2dd478fdac)

# 📅 27-05-2024 | Pagination voor de search results

Ook heb ik ervoor gezorgd dat de pagination het nu ook doet bij de zoek resultaten, zodat als je meer dan 6 resulaten hebt, ze alsnog niet allemaal onder elkaar geplaatst worden. Dit heb ik gedaan door dezelfde code van de overzicht route ook toe te voegen aan de search route.

```js
// POST-route voor zoeken services
  app.post('/search', function (request, response) {
    const searchQuery = request.body.searchQuery.toLowerCase();
    const filteredServices = allAdvertisementsData.filter((service) =>
      service.title.toLowerCase().includes(searchQuery)
    );

    // Pagination dinges logic woop
    const page = parseInt(request.query.page) || 1;
    const itemsPerPage = 6;
    const startIndex = (page - 1) * itemsPerPage;
    const endIndex = startIndex + itemsPerPage;
    const totalPages = Math.ceil(filteredServices.length / itemsPerPage);
    const servicesOnPage = filteredServices.slice(startIndex, endIndex);

    const noResultsMessage = filteredServices.length === 0 ? 'Geen resultaten gevonden.' : null;

    response.render('overzicht', {
      services: servicesOnPage,
      currentPage: page,
      totalPages: totalPages,
      searchQuery: searchQuery,
      noResultsMessage: noResultsMessage
    });
  });
```

# 📅 27-05-2024 | Bouwen over ons page

Ook heb ik vandaag de over ons pagina gebouwd, hij is niet heel complex maar was wel nodig om het project op te leveren aan de opdrachtgever.

![image](https://github.com/itsValyria/pleasurable-ui/assets/76444716/20f205e6-5aa6-4c0f-8344-a3d53d0eb80a)

# 📅 30-05-2024 | Sprint Review met de Hallen

Vandaag hebben we ons werk gepresenteerd aan de Hallen. Ik had zelf het meest gewerkt aan de over ons pagina, de contact pagina, de paginatie en een klein beetje aan de search bar samen met Ryan.

Sophie zei eigenlijk dat ik mezelf al alle feedback had gegeven die zij ook had bij mij, dit had ik namelijk meegenomen in de presentatie. Het ging om de volgende punten:

* Op laptop/desktop een horizontale lay-out voor de contact pagina\
* Overzicht pagina space-between effect fixen, er gaat iets fout met het grid bij bijvoorbeeld 2 resultaten waardoor er een lege plek in het midden is.
* Misschien wat meer hover states hier en daar door de site heen, voor die laatste finishing touch

We hebben afgesloten met het feit dat er helaas niet direct iets gedaan gaat worden met ons project, omdat het om andere reden on hold is komen te staan bij de Hallen. Toch hebben we allemaal Sophie bedankt voor dit project omdat we er wel van geleerd hebben.
