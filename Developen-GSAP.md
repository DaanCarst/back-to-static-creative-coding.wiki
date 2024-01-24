## GSAP page transition

Voor mijn tweede spike ben ik bezig geweest om een page transition te maken, eerst was ik van plan om deze te doen met de page transition Api omdat ik hier eerder mee heb gewerkt en al wist hoe dit precies moest. Uiteindelijk heb ik toch gekozen om meer onderzoek te doen hoe dit zou kunnen met GSAP omdat ik dit nog nooit eerder heb gebruikt en mij intressant leek om een keer mee te werken.

### javascript
```js
          gsap.set(".transition", { display: "flex" });
          gsap.fromTo(
            ".transition img",
            {
              opacity: 0,
              scale: 0,
            },
            {
              opacity: 1,
              duration: 1,
              rotation: 360,
              scale: 1,
              onComplete: () => {
                window.location = destination;
              },
            }
          );
          gsap.fromTo(
            ".transition .back",
            {
              opacity: 0,
            },
            {
              opacity: 1,
              duration: 0.4,
            }
          );

```
Hier boven staat de code die ik heb gebruikt voor mijn animation. Wat hier staat is dat hij standaar de image een opacity van 0 geeft zodat deze niet zichtbaar is. Als er vervolgens naar een andere pagina gelinked word komt de bovenstaande animatie waarin de images zichtbaar worden en het skelet een rondje draait.

### HTML
```HTML
<div class="transition">
   <img class="skeleton-jack" src={Jack} alt="" />
   <div class="back" />
</div>
```
De HTML code is erg simpel, het enige wat hier eigenlijk word aangemaakt is een div met een image en een achtergrond.

### CSS
```css
div {
      display: flex;
      justify-content: center;
      align-items: center;
      position: fixed;
      width: 100%;
      height: 100%;
    }
    .back {
      width: 100%;
      height: 100%;
      background-image: url($lib/assets/backgroundblack.avif);
      background-size: cover;
      background-position: center;
    }
    .skeleton-jack {
      width: 20rem;
      z-index: 2;
    }
```
In de CSS die ik heb gebruikt word eigenlijk de achtergrond aangegeven en gestyled zodat deze goed in het scherm staat & geef ik styling aan het skelet zodat deze goed in de pagina staat.