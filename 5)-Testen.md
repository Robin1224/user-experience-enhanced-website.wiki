## Performance
Ik heb in deze sprint vooral getest op performance, door middel van bijvoorbeeld een Lighthouse test.

### Lighthouse - Images

Ik heb een lighthouse test uitgevoerd om de performance van mijn website te meten. Deze test heb ik vooral uitgevoerd om te zien in hoeverre ik mijn performance kon verbeteren met het optimaliseren van de images op mijn pagina. Bij deze lighthouse test kreeg ik de volgende resultaten:

![image](https://github.com/Robin1224/user-experience-enhanced-website/assets/81151231/ba9292a1-ace7-448a-8534-20b72c707681)

In de Diagnostics kreeg ik dan ook een tip die ik vantevoren al verwachtte: "Serve images in next-gen formats". Dit heb ik opgelost door een `<picture>` tag te gebruiken, met hierin een aantal `<source>` tags.

Ik gebruik op dit moment maar op 1 plek op mijn pagina images (die niet een SVG formaat zijn), en dat is in de house-card component. In `house-card.ejs` heb ik dus de code aangepast, en ziet het er nu als volgt uit:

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

Door een `?format` parameter toe te voegen aan mijn query naar Directus, geef ik aan dat ik de foto van Directus in een ander formaat wil krijgen, in dit geval avif of webp. Doordat ik `<picture>` met `<source>` tags gebruik, wordt deze image src alleen gebruikt als de browser avif of webp (en de picture/source tags uberhaupt) ondersteunt. Zo niet, dan worden de optimalisaties genegeerd en rendert de browser de standaard `<img>` tag op zich, wat uiteindelijk betekent dat de foto in .jpg formaat gerenderd wordt.

Ten slotte heb ik opnieuw een lighthouse test uitgevoerd