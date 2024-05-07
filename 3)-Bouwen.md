# Refactor

Ik heb aan het begin van deze sprint een refactor gedaan van de code die ik uit de vorige sprint meegenomen heb. Hierbij heb ik vooral gekeken naar de structuur van mijn code, en heb ik ook een paar styling aanpassingen gemaakt.

De grootste verschillen tegenover de code die ik uit de vorige sprint meegenomen heb is dat ik bijvoorbeeld de volgorde van mijn code anders heb ingericht: mijn routes in server.js staan gegroepeerd, en de selectors in mijn CSS code staan ook gegroepeerd op basis van specificiteit, en de locatie van de DOM elementen op de pagina.

Naast de inrichting van mijn code heb ik ook comments toegevoegd in mijn server.js code, en mijn CSS. Ook ben ik van plan om meer comments toe te voegen in mijn client side Javascript code, maar op dit moment heb ik daar alleen comments staan waar ik dacht dat dit echt nodig was.

Ten slotte heb ik ook een aantal dingen veranderd in mijn code zelf, zo heb ik bijvoorbeeld mijn CSS code deels opnieuw geschreven om nu Mobile First te zijn, en heb ik nieuwe breakpoints toegevoegd voor betere responsiveness. Ook heb ik mijn cards display op de pagina omgezet van een flexbox naar een grid container.

# Ratings

![image](https://github.com/Robin1224/user-experience-enhanced-website/assets/81151231/3c923524-ed7d-4db4-a172-09980b903d8b)

Ieder card element op de pagina heeft een rating component. Hiermee kan de gebruiker een beoordeling geven op een huis, en wordt deze beoordeling opgeslagen in de Directus backend. 

Op dit moment staat er nog een Submit knop bij de ratings. Uiteindelijk wil ik deze verbergen, en een eventListener op de radio elementen zetten die de form submit, maar hiermee liep ik telkens tegen problemen aan. Verder werkt het rating element wel; een gebruiker kan een rating geven met de sterren, en wanneer zij op submit drukken wordt deze beoordeling naar Directus verstuurd met een POST request.

## Hover & Active State

De sterren hebben een hover en een active state, waarbij alle sterren tot aan de gehoverde/active ster ingekleurd worden. Hiervoor heb ik een aantal CSS selectors gebruikt:

```css
.rating-form input[type="radio"]:hover,
.rating-form input[type="radio"]:has(~ input[type="radio"]:hover) {
  background-image: var(--active-star);
}

.rating-form input[type="radio"]:hover ~ input[type="radio"] {
  background-image: var(--default-star) !important;
}

.rating-form input[type="radio"]:checked,
.rating-form input[type="radio"]:has(~ input[type="radio"]:checked) {
  background-image: var(--active-star);
}
```

Met alleen deze selectors heb ik een werkende active en een werkende hover state voor mijn radio elementen.

## Client Side JS

Ik heb tijdens deze sprint ook gewerkt met client side Javascript om mijn rating systeem te verbeteren. Zo heb ik ervoor gezorgd dat de POST request vanuit de client gemaakt wordt, en dat de pagina daarmee ook niet ververst wordt. Dit zorgt voor een soepelere gebruikservaring als Javascript uitgeschakeld is.

De client side Javascript die ik hiervoor gebruikt heb ziet er zo uit:

```js
// Clientside POST ratings
document.querySelectorAll(".rating-form").forEach((form) => {
  const successElement = form.querySelector(".rating-success .tick");

  successElement.addEventListener("animationend", () => {
    successElement.classList.remove("draw");
  });

  form.addEventListener("submit", (event) => {
    const id = form.dataset.id;
    const rating = form.querySelector("input[name=rating]:checked").value;

    const loader = form.querySelector(".loader");

    if (loader.classList.contains("hidden")) {
      loader.classList.remove("hidden");
    }

    // Log the request on the clientside console
    console.log(`Sent POST request 
    houseID: ${id} 
    rating: ${rating}`);

    try {
      fetch(`/rate/${id}/${rating}`, {
        method: "POST",
      })
        .then((response) => response.json())
        .then((data) => {
          console.log(data);
          loader.classList.add("hidden");
          successElement.classList.add("draw");
        });
    } catch (error) {
      console.error(error);
      loader.classList.add("hidden");
    }

    event.preventDefault();
  });
});
```

Deze code zorgt ervoor dat het rating form een loading state, een success state en een client side POST request heeft.

In mijn rating form element zijn twee verborgen elementen die getoond worden bij bepaalde states: een loader, en een geanimeerde checkmark als success state. Het eerste wat er in de Javascript code dan ook gebeurt is dat er een eventListener op de geanimeerde checkmark wordt gezet die ervoor zorgt dat deze weer verborgen wordt wanneer de animatie voltooid is.

Vervolgens voeg ik op alle forms een eventListener toe die de code uitvoert wanneer de form gesubmit wordt. Zodra deze code uitvoert wordt dan ook de loader getoond, zodat het duidelijk is voor de gebruiker dat er code uitgevoerd wordt.

Dan wordt er een POST request gestuurd naar een route die in server.js geschreven is. Hierbij worden het ID van het huis, en de score van de beoordeling meegegeven in de URL zelf.

Wanneer dit request gemaakt is, wordt de loader weer verborgen. Als er geen error was, dan wordt de success state getoond, en krijgt de gebruiker een geanimeerd checkmark te zien. Was er wel een error, dan wordt deze niet getoond. Hier wil ik nog een error state toevoegen, maar hier was ik nog niet aan toe gekomen in deze sprint.

## Loader & Success state

De loader en de success animatie zijn volledig in CSS geschreven, en zien er als volgt uit in mijn CSS code:

```css
/* Rating states */

.loader, .rating-success {
  color: var(--gray);
  position: absolute;
  display: inline-block;
  width: 1.5rem;
  height: 1.5rem;
  left: 0;
  top: auto;
}

.loader:after {
  content: " ";
  display: block;
  width: 1rem;
  height: 1rem;
  margin: 0.2rem;
  border-radius: 50%;
  border: 0.2rem solid currentColor;
  border-color: currentColor transparent currentColor transparent;
  animation: spin 1.2s linear infinite;
}

.rating-success .tick {
  stroke-dasharray: 18;
  stroke-dashoffset: 18;
}

.rating-success .draw {
  animation: draw 3s forwards;
}

...

/* ---- Keyframes ---- */

@keyframes spin {
  0% {
    transform: rotate(0deg);
  }
  100% {
    transform: rotate(360deg);
  }
}

@keyframes draw {
  0% {
    stroke-dashoffset: 18;
  }
  20% {
    stroke-dashoffset: 0;
  }
  80% {
    stroke-dashoffset: 0;
  }
  100% {
    stroke-dashoffset: -18;
  }
}
```

## De POST route in server.js

In server.js ziet de POST route er als volgt uit:

```js
app.post("/rate/:id/:rating", function (request, response) {
  const id = request.params.id;
  const rating = request.params.rating;

  fetch("https://fdnd-agency.directus.app/items/f_feedback", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      "house": id,
      "list": 6,
      "user": 6,
      "rating": { general: rating },
    }),
  }).then((data) => {
    response.json(data);
  });
});
```

Wanneer er een POST request gemaakt wordt naar deze route, leest het de parameters uit de URL en gebruikt het deze om een POST request te maken naar de Directus database, waarbij het een object meegeeft die deze data meegeeft. 

De list ID en user ID zijn op dit moment nog hardcoded, omdat er op mijn pagina op dit moment nog geen verschillende users en lists gebruikt kunnen worden. Uiteindelijk wordt ook dit dynamisch.

Ten slotte is het dan de bedoeling dat het de response uit Directus mee teruggeeft als response van deze route, maar dit heb ik nog niet werkend gekregen.

# Images

Op mijn pagina gebruik ik in mijn card elementen bij ieder huis een foto van het huis zelf. Om ervoor te zorgen dat deze foto's goed geoptimaliseerd zijn heb ik in mijn HTML code een `<picture>` element gebruikt. Hiermee heb ik ervoor gezorgd dat alle foto's in AVIF formaat geladen worden als dit ondersteund wordt door de browser, anders in WebP en als fallback in een standaard JPG formaat als deze beiden niet ondersteund worden. Daarnaast heb ik iedere foto (waaronder ook de iconen in mijn navigatie bijvoorbeeld) een width en height attribuut meegegeven, om zo de Layout Shift op mijn pagina te verminderen.

De code die ik hiervoor gebruikt heb ziet er zo uit:

```html
<picture>
  <source
    srcset="https://fdnd-agency.directus.app/assets/<%= house.poster_image.id %>?format=avif"
    type="image/avif"
  />
  <source
    srcset="https://fdnd-agency.directus.app/assets/<%= house.poster_image.id %>?format=webp"
    type="image/webp"
  />
  <img
    src="https://fdnd-agency.directus.app/assets/<%= house.poster_image.id %>"
    alt="<%= house.title %>"
    height="<%= house.poster_image.height %>"
    width="<%= house.poster_image.width %>"
  />
</picture>
```

Hierover is meer te lezen op de `Testen` pagina van mijn wiki