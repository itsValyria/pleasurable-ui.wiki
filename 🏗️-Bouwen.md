# 📅 16-05-2024 | View Transitions

Vandaag heb ik view transition toegevoegd aan de website, zodat er een fijne fade in is. Dit heb ik gedaan door de volgende regel toe te voegen in de HTML.

```html
    <meta name="view-transition" content="same-origin" />
```

Echter heb ik nog voor lange tijd moeite gehad, want het werkte niet en ik kon maar niet uitvogelen waarom niet. Na ongeveer 1,5 uur ermee te struggelen heb ik het aan Koen gevraagd en die gaf aan dat ik een instelling in mijn Chrome moest veranderen, omdat het nog een beta functie was. Toen kon ik wat gerichter googlen en heb ik de goede instelling gevonden.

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