# WCAG-audit

## 1. Inleiding

Voor deze audit heb ik de toegankelijkheid van [TH Sporten Fitness de website van mijn sportschool](https://thsportenfitness.nl/) onderzocht. Hiervoor heb ik Lighthouse gebruikt in Chrome.

Met deze audit wil ik kijken welke onderdelen van de website goed werken en welke onderdelen nog verbeterd kunnen worden op het gebied van toegankelijkheid.

## 2. Lighthouse-test

### 2.1 Resultaten

Ik heb de Lighthouse-test uitgevoerd op desktop met de categorie Accessibility.

| Onderdeel | Resultaat |
| --- | ---: |
| Accessibility-score | 88/100 |
| Geslaagde controles | 21 |
| Handmatig te controleren onderdelen | 10 |
| Niet van toepassing | 36 |

Lighthouse heeft vijf problemen gevonden, hieronder heb ik er 3 neergezet. Daarnaast zijn er tien onderdelen die ik zelf nog moet controleren.

### 2.2 Gevonden problemen

#### 1. Onvoldoende kleurcontrast

**Probleem**

Sommige teksten hebben te weinig contrast met de achtergrond. Hierdoor kunnen ze moeilijker te lezen zijn voor mensen met een visuele beperking.

**Mogelijke oplossing**

De tekstkleur of achtergrondkleur kan aangepast worden.

#### 2. Links hebben geen duidelijke naam

**Probleem**

Sommige links hebben geen duidelijke naam. Hierdoor is het niet altijd duidelijk waar de link naartoe leidt. Dit kan vooral lastig zijn voor mensen die een schermlezer gebruiken.

**Mogelijke oplossing**

Je kan ervoor zorgen dat links een duidelijke tekst of naam hebben. Als een link alleen een afbeelding bevat, kan een passende `alt`-tekst.

#### 3. De pagina heeft geen `<main>`-element

**Probleem**

De pagina heeft geen duidelijk aangegeven hoofdinhoud. Hierdoor kan het voor mensen die een schermlezer gebruiken lastiger zijn om de belangrijkste inhoud te vinden.

**Mogelijke oplossing**

Het toevoegen van een HTML-element `<main>` om de hoofdinhoud van de pagina aan te geven.

### 2.3 Geslaagde controles

Lighthouse heeft 21 controles als geslaagd beoordeeld. Hieronder staat wat deze controles betekenen.

| Controle | Wat betekent dit? |
| --- | --- |
| ARIA-attributen passen bij hun rollen | De ARIA-attributen worden op de juiste manier gebruikt. |
| `aria-hidden="true"` staat niet op het `body`-element | De hele pagina wordt niet met dit attribuut verborgen voor hulptechnologie. |
| Rollen hebben de vereiste ARIA-attributen | Elementen met bepaalde rollen hebben de benodigde attributen. |
| ARIA-elementen bevatten de vereiste kinderen | Elementen hebben de onderliggende elementen die bij hun rol horen. |
| Rollen staan binnen de juiste bovenliggende elementen | Elementen met ARIA-rollen staan op de juiste plek in de structuur. |
| ARIA-rollen zijn geldig | De gebruikte ARIA-rollen zijn toegestaan. |
| ARIA-attributen hebben geldige waarden | De waarden van de ARIA-attributen zijn geldig. |
| ARIA-attributen zijn correct gespeld | Er zijn geen verkeerd gespelde ARIA-attributen gevonden. |
| Afbeeldingen hebben een `alt`-attribuut | Afbeeldingen hebben een attribuut voor alternatieve tekst. Dit betekent niet automatisch dat de tekst ook goed is. |
| De viewport blokkeert inzoomen niet | Bezoekers kunnen de pagina inzoomen. |
| Knoppen, links en menu-items hebben toegankelijke namen | Deze elementen hebben een naam die door hulptechnologie kan worden herkend. |
| ARIA-attributen worden volgens de rol gebruikt | De attributen passen bij de rol van het element. |
| Verborgen elementen bevatten geen focusbare elementen | Verborgen elementen bevatten geen elementen die nog met het toetsenbord te bereiken zijn. |
| Elementen gebruiken alleen toegestane ARIA-attributen | De gebruikte ARIA-attributen zijn toegestaan voor de betreffende elementen. |
| De pagina heeft een `<title>`-element | De pagina heeft een titel die in de browsertab wordt weergegeven. |
| Het `<html>`-element heeft een `lang`-attribuut | De taal van de pagina is aangegeven. |
| Het `lang`-attribuut heeft een geldige waarde | De opgegeven taalcode is geldig. |
| Geen element heeft een `tabindex` hoger dan 0 | Er worden geen positieve `tabindex`-waarden gebruikt die de normale tabvolgorde kunnen verstoren. |
| Aanraakdoelen hebben voldoende grootte en afstand | De gecontroleerde aanraakdoelen voldoen aan de eisen voor grootte en afstand. |
| Verouderde ARIA-rollen worden niet gebruikt | Er zijn geen verouderde ARIA-rollen gevonden. |
| Elementen met `role="none"` of `role="presentation"` hebben geen conflicten | Deze rollen worden niet gebruikt op een manier die conflicten veroorzaakt. |

## 3. Conclusie

De website heeft een accessibility-score van 88/100 gekregen. Lighthouse heeft vijf problemen gevonden die verbeterd kunnen worden:

- Onvoldoende kleurcontrast.
- Links zonder duidelijke naam.
- Skiplinks die niet focusbaar zijn.
- Koppen die niet in de juiste volgorde staan.
- Het ontbreken van een `<main>`-element.

Daarnaast zijn er 21 controles geslaagd. Dit geeft een eerste beeld van de toegankelijkheid van de website.