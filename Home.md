Welcome to the break-the-web wiki!

Voor deze deeltaak heb ik met een groepje een aantal features onderzocht om te kijken wat voor impact dit heeft op een website en de gebruiker en waarmee we dus rekening kunnen houden tijdens het bouwen van een website.

# analyse van de features

## performance test & internetsnelheid

Een performance test zoals Lighthouse of PageSpeed Insights is eigenlijk zoals een snelheidsmeter voor websites. Het kijkt naar dingen zoals hoe snel je site laadt en hoe soepel het werkt. Het helpt developers om te testen of hun site snel genoeg is en of er dingen zijn die ze kunnen verbeteren voor een betere User Experience!
 
### metrics
Een performance test zoals bijvoorbeeld Lighthouse kijkt naar de volgende metrics:
*  **10% First Contentful Paint (FCP):** Geeft aan hoe snel gebruikers inhoud zien na het openen van de pagina.
* **10% Speed Index (SI):** Meet hoe snel de inhoud van een pagina zichtbaar wordt.
* **25% Largest Contentful Paint (LCP):** Meet de laadtijd van het grootste contentelement.
* **25% Cumulative Layout Shift (CLS):** Evalueert de visuele stabiliteit van een pagina door onverwachte layoutverschuivingen te meten.
* **30% Total Blocking Time (TBT):** Meet de totale tijd dat de hoofdthread van de pagina geblokkeerd is voor input.
 
### hoe kan je elke metric verbeteren?
 
* **First Contentful Paint (FCP):** Zorg ervoor dat de belangrijkste delen van je pagina snel zichtbaar worden, zoals belangrijke tekst of afbeeldingen. Vermijd grote elementen die het laden vertragen.
* **Speed Index (SI):** Maak je pagina's lichter door afbeeldingen te optimaliseren (compressen) en onnodige scripts/code te verwijderen. Hoe sneller de pagina opbouwt, hoe beter! 
* **Largest Contentful Paint (LCP):** Optimaliseer de laadtijd van grote content, zoals afbeeldingen of video's. Comprimeer foto's!!
* **Cumulative Layout Shift (CLS):** Houd je layout stable terwijl de pagina laadt. Voorkom dat elementen verschuiven terwijl de gebruiker ermee bezig is, zodat ze niet per ongeluk op de verkeerde knop drukken. Zo frustrerend!
* **Total Blocking Time (TBT):** Voorkom dat je pagina vastloopt door zware functies. Optimaliseer je code!
 
### Bronnen
- [Lighthouse Performance Score Metrics](https://developer.chrome.com/docs/lighthouse/performance/performance-scoring#metric-scores)


## afbeeldingen

### Wat gebeurt er als afbeeldingen niet kunnen worden getoond?
 
Als een afbeelding niet kan worden getoond, komt dat vaak doordat er een fout is in het path van de image. Dan komt er vaak een klein icoontje van een image file te staan, zoals hieronder.
 
Als je de image een width en height heb gegeven, neemt het nog steeds die ruimte in, en heeft het ook dezelfde andere styling elementen, zoals de border enz. Ook voorkomt een vaste width en height een layout shift, wat ook weer voor problemen en verwarring kan zorgen.
 
Als de image een alt heeft, dan komt die er te staan.
 
Dit toont ook weer aan dat de alt van een img erg belangrijk is, en dat het belangrijk is dat er ook echt staat wat de image is.
 
## Werkt de site verder nog?
 
Ja, het kan alleen voor verwarring zorgen. Het werkt het beste wanneer een image en vaste height en width heeft om layout shifts te voorkomen, en een alt heeft zodat iemand nog steeds wat er zou moeten staan.
 
## Hoe kan je dit testen?
 
Dit kan je testen door een onjuist path voor een image in te voeren, en het effect te zien. Ik heb hier geen online tools voor kunnen vinden.

## custom fonts/ icon fonts

### wat als **custom fonts** niet werken?

Als custom fonts niet werken, wordt automatisch Times gebruikt, het default font van de meeste browsers. Dit is een serif font, wat niet super fijn is om veel tekst te lezen op een scherm. Hiervoor kun je een fallback meegeven in css, vaak word hier arial, helvetica, sans-serif gebruikt. Dit is ook een font die automatisch in browsers zit ingebouwd, en kan dus altijd geladen worden.

### werkt de website verder nog?

Dit is een serif font, wat niet super fijn is om veel tekst te lezen op een scherm. Hiervoor kun je een fallback meegeven in css, vaak word hier arial, helvetica, sans-serif gebruikt. Dit is ook een font die automatisch in browsers zit ingebouwd, en kan dus altijd geladen worden.

### hoe kan je je website testen op deze feature?

Je kan de link naar het stylesheet of document van het font verwijderen/aanpassen zodat het niet meer klopt, en zelf hier de impact van zien. Ik heb hier geen online tools voor kunnen vinden.

### wat als **icon fonts** niet werken?

Icon fonts worden door browsers gezien als tekst. Dit word opeghaald met een HTTP request, en wanneer dit niet lukt of erg traag gaat, resulteert dit in FOUC, flash of unstyled content. Hierdoor kunnen de icons geladen worden als een simpel vierkant, of soms als andere soorten tekens of symbolen. Het kan ook dat geladen word als een leeg vlak. Dit is verwarrend voor de gebruiker.
Ook worden Icon Fonts over het algemeen als tekst gezien door browsers, waardoor het niet direct accessible is. Zo kan het zijn dat screen readers het icoon overslaan, of unpronouncable zeggen.
Een beter alternatief zijn SVG icons, omdat svgs semantisch gezien wel afbeeldingen zijn.

### werkt de website verder nog?

Ik heb voor de icon fonts een[ project van semester 1 ](https://lisagjh.github.io/the-client-website/)gebruikt waar ik veel icon fonts heb gebruikt, en dit goed kon onderzoeken.
Ja, maar nee. De site heeft nog zijn functionaliteit, maar het kan dingen erg onduidelijk maken. Zo is er op bovenstaande site een pijltje te zien wat aanduid dat de navigatie uit en in te klappen is. zonder die pijl, is dit niet te zien, en kan dit zorgen voor verwarring.

### hoe kan je je website testen op deze feature?

Je kan de link naar het stylesheet of document van het font verwijderen/aanpassen zodat het niet meer klopt, en zelf hier de impact van zien. Ik heb hier geen online tools voor kunnen vinden.

### bronnen
[van alles over icon fonts en alternatieven](https://www.irigoyen.dev/blog/2021/02/17/stop-using-icon-fonts/#flash-of-unstyled-content-(fouc))

## kleur en kleurenblindheid

Kleurenblindheid is het niet kunnen waarnemen van kleuren zoals ze in werkelijkheid zijn. Er zijn verschillende vormen van kleurenblindheid.

* volledige kleurenblindheid: zwart, wit en grijs waarneming
* rood-groenkleurenzienstoornis: meest voorkomend, moeite hebben met het onderscheiden van de kleuren rood en groen (door deuteranomalie of deuteranopie)

* kleurcontrast: het verschil in de ene kleur met de ander

### mogelijke problemen & oplossingen

Bij onvoldoende contrast in kleur van een tekst en zijn achtergrond, kunnen zich de volgende problemen voordoen:

* De tekst is door de gebruiker moeilijk te lezen
* Items binnen een website die naast elkaar staan zijn niet goed te onderscheiden van elkaar
* rode of groene warning messages kunnen door kleurenblinden niet goed begrepen worden
* text overlays op images of videos kunnen moeilijk leesbaar zijn
* links niet kunnen detecteren binnen een lap tekst door onvoldoende contrast

Je kan voor een betere toegankelijkheid zorgen door rekening te houden met het volgende:
 
* kleuren met een betere kleurcontrast gebruiken
* labels en symbolen gebruiken voor een betere toegankelijkheid
* patronen en textures gebruiken in grafieken voor een duidelijke onderscheiding
* bepaalde kleuren combinaties vermijden
* de opaciteit van de achtergrond verminderen bij een text overlay
* links een aparte styling geven

### hoe kun je je website laten testen op deze feature?

* WCAG: the web content accessibility guideline volgens als referentie voor een betere toegankelijkheid. Het WCAG heeft 3 niveaus van toegankelijkheid A, AA en AAA, probeer zoveel mogelijk te streven naar level AA.

* Lighthouse accessibility test: een algemene test op toegankelijkheid op een website, waarmee dus o.a. ook op kleurcontrast wordt getest.

* color contrast accessibility validator: een tool waarmee je kunt testen of het kleurcontrast binnen je website voldoende is volgens de WCAG guideline.

* Colorblindly Chrome extension: een extensie voor het nabootsen van een website dat wordt waargenomen door een kleurenblinde. 

### bronnen

[understanding colorblindness](https://www.a11yproject.com/posts/understanding-colourblindness/)

[what is color contrast?](https://www.a11yproject.com/posts/what-is-color-contrast/)

[WCAG contrast](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)


## muis/trackpad

De gemiddelde gebruiker gebruikt een muis of een trackpad tijdens het surfen op de browser. Maar wat als je vanwege omstandigheden, bijv. een motorische beperking geen fijne motoriek hebt en dus geen muis of trackpad kunt bedienen? Hier is een oplossing voor: het gebruik van een keyboard. Meestal wordt de tab-toets gebruikt voor het navigeren door interactieve elementen binnen een website.

### mogelijke problemen

Gebruikers met een keyboard-only kunnen vaak niet goed door een website navigeren omdat ze de volgende problemen tegen komen:

* geen duidelijke focus op interactieve elementen
* verwarring door focus op elementen die niet interactief zijn
* onlogische volgorde tijdens het tabben
* keyboard focus dat ergens vast blijft hangen in de content, eg. de menu.

### hoe kun je je website laten testen op deze feature?

* de handmatige keyboard test: zelf met de tab-toets door je website heen tabben om te kijken of deze goed te navigeren is. Hierbij kun je letten op de DOM-order en keyboard focus op interactieve elementen
* het begint eigenlijk al met je HTML, namelijk de juiste html semantiek gebruiken voor interactieve elementen. Met CSS interactieve elementen een andere styling geven.

### bronnen
[keyboard techniques](https://webaim.org/techniques/keyboard/)

[keyboard accessibility fundamentals](https://www.w3.org/WAI/fundamentals/accessibility-principles/#keyboard)

## javascript

### wat als Javascript niet werkt?
 
* Interactieve elementen zoals knoppen en formulieren werken niet meer, dus je kunt niet klikken of iets invullen.
* Dynamische inhoud zoals pop-ups en carrousels worden niet geladen, dus je mist mogelijk belangrijke informatie.
* Formulieren worden niet gevalideerd, dus je kunt per ongeluk onjuiste gegevens verzenden.
* Geen coole visuele effecten zoals animaties of hover-effecten, dus de site ziet er misschien een beetje saai uit.
* Moderne webapplicaties met geavanceerde functies zoals kaarten of online betalingen werken mogelijk helemaal niet.
 
### hoe kun je je website zo goed mogelijk laten werken zonder JavaScript?
 
Als je je website wilt laten werken zonder JavaScript, moet je teruggaan naar de basis. Zorg ervoor dat alle links, knoppen en formulieren enz werken zonder dat er JavaScript nodig is. Houd het simpel en vermijd fancy dynamische effecten. Focus op een goede structuur en duidelijke navigatie/ui, zodat gebruikers gemakkelijk kunnen vinden wat ze zoeken. En vergeet niet om te testen!!! Om dit te bereiken kun je gebruik maken van Progressive Enhancement:
 
**HTML (Laag 1 - Basisfunctionaliteit):**
Zorg ervoor dat de HTML-structuur van je website solide is en alle essentiële inhoud bevat.
Gebruik semantische HTML-elementen voor navigatie, inhoud en formulieren, zodat de website toegankelijk is en goed werkt zonder opmaak.
 
**CSS (Laag 2 - Visueel):**
* Verbeter de visuele presentatie van je website met CSS, maar zorg ervoor dat de inhoud nog steeds begrijpelijk en toegankelijk is zonder opmaak.
* Maak gebruik van CSS voor het stylen van tekst, lay-out, kleuren, en dingen als hovers etc.
 
**JavaScript (Laag 3 - Optionele enhancements - The fun stuff):**
* Voeg optioneel JavaScript toe om de gebruikerservaring te verbeteren en interactieve functies toe bouwen.
* Gebruik JavaScript voor het implementeren van dynamische elementen zoals modale vensters, dropdown-menu's en carrousels, maar zorg ervoor dat de basisfunctionaliteit van de website nog steeds werkt zonder JavaScript.
 
### Bronnen 
[Wat is progressive enhancement?](https://accessify.cloud/nl/resources/blog/20230324-wat-is-progressive-enhancement-en-is-deze-theorie-nog-van-belang-in-2023/)


## content/ad blockers

Adblockers kun je gebruiken om advertenties en tracking cookies in de webbrowser te blokkeren. 
De populariteit van ad-blockers is de afgelopen drie jaar snel gestegen. Volgens GlobalWebIndex gebruikt momenteel al 47% van alle internetgebruikers wereldwijd ad-blockers.

### mogelijke problemen

* Een bijeffect van ad-blockers is dat ze niet alleen advertenties, maar ook Google Analytics blokkeren. Dit kan een probleem worden als je afhankelijk bent van Google Analytics. Als je 10 tot 30 procent van je data mist kan dit invloed hebben op het optimaliseren van je online advertenties en waar je budgetten voor gebruikt.
* Door adblockers hebben websites minder advertentie-inkomsten.
* Soms kom je met een adblocker simpelweg niet op een website. Je moet hem eerst uitzetten voordat je de website kan bezoeken.
* Soms blokkeert een adblocker bepaalde delen van een website, zoals tekst, afbeeldingen of video's, waardoor ze niet correct worden weergegeven in je browser. Om deze website toch te kunnen bekijken zoals bedoeld, kun je deze toevoegen aan de uitzonderingslijst van je adblocker.
* Sommige ad- en content blockers kunnen scripts en trackingcodes blokkeren die worden gebruikt voor het laden en bijhouden van de website. Dit kan de laadtijd van de website vertragen.
* Als bepaalde scripts of trackingcodes worden geblokkeerd, kan dit leiden tot inconsistentie in de functionaliteit van de website, zoals het niet correct werken van formulieren, interactieve elementen of ingebouwde functies.

### hoe kan je dit testen?

Je kan de impact van adblockers testen door er zelf een te gebruiken op je gekozen website.
 
* **Download een adblocker** naar keuze en ga naar je website
* **Controleer advertenties en content:** Kijk of er advertenties of andere content zijn die normaal gesproken door adblockers worden geblokkeerd. Let op ontbrekende advertenties, banners, pop-ups of andere elementen die mogelijk niet worden weergegeven.
* **Controleer functionaliteit:** Test de functionaliteit van de website, zoals interactieve elementen, formulieren, video's en andere ingebouwde functies. 
* **Meet de laadtijd van de website met en zonder de ad- en content blockers ingeschakeld.** Met bijvoorbeeld Pagespeed Insights.
 
### bronnen
 
* [De toenemende impact van ad-blockers voor Google Analytics](https://www.emerce.nl/achtergrond/ad-blockers-google-analytics)
* [Wat is een Adblocker?](https://www.consumentenbond.nl/internet-privacy/wat-is-een-adblocker)

***

# testen van de features

De website die ik erbij heb gepakt om deze features op te testen is de website van mijn middelbare school: www.damstedelyceum.net

## performance test

Ik heb via Google Lighthouse de performance test laten runnen, waaruit de volgende resultaten kwamen:

<img width="1203" alt="image" src="https://github.com/wingsvn/break-the-web/assets/144009709/9c142122-6aae-4a59-9110-6858f6d0bb49">

<img width="591" alt="image" src="https://github.com/wingsvn/break-the-web/assets/144009709/cdd702b9-06ff-4d29-b2f2-7f9bfaa40956">

De volgende metrics komen goed uit de test: first contentful paint, total blocking time, cumulative layout shift. Largest contentful paint en speed index doen het iets minder goed.

* **largest contentful paint**: de laadtijd voordat het grootste tekst of afbeelding zichtbaar wordt.

Dit kun je verbeteren door: 
* onnodige/ongebruitke css en javascript verwijderen
* het comprimeren van foto's

<img width="409" alt="image" src="https://github.com/wingsvn/break-the-web/assets/144009709/4a421ea2-aab6-40d6-ad6d-72a6c2a72ae4">
    

* speed index: hoe snel de content/inhoud van een pagina zichtbaar wordt.

Dit kun je verbeteren door:
* onnodige/ongebruikte javascript, html en css verwijderen
* comprimeren van foto's


## kleur & kleurenblindheid

Met behulp van de colour contrast analyzer tool heb ik een kleurcontrast test gedaan en gekeken of deze voldoet aan de WCAG guideline.

AA level
* kleine tekst: kleurcontrast van minimaal 4.5: 1
* grote tekst: kleurcontrast van minimaal 3: 1
* non-text: 3: 1

AAA level
* kleine tekst: kleurcontrast van minimaal 7: 1
* grote tekst: kleurcontrast van minimaal: 4.5 : 1
* non-text: 3: 1



<img width="575" alt="image" src="https://github.com/wingsvn/break-the-web/assets/144009709/43b33ff2-6112-44f4-8e92-bc40dc40b60e">

<img width="575" alt="image" src="https://github.com/wingsvn/break-the-web/assets/144009709/4a9be500-9c30-4251-8cb5-3682ad252a77">


Zoals je aan de resultaten hieronder ziet, voldoet een deel wel en een deel niet aan de WCAG guidelines.


<img width="272" alt="image" src="https://github.com/wingsvn/break-the-web/assets/144009709/a6ce5562-83a4-4aa4-aea6-ec768c89d827">

<img width="272" alt="image" src="https://github.com/wingsvn/break-the-web/assets/144009709/f9e734b2-8719-4e69-91d4-d2ae8a98d075">

<img width="272" alt="image" src="https://github.com/wingsvn/break-the-web/assets/144009709/1e922273-bd08-471f-9e7d-ad9ab122999c">

<img width="272" alt="image" src="https://github.com/wingsvn/break-the-web/assets/144009709/4368ffae-2cfb-459b-b278-73eeae9195e6">

<img width="272" alt="image" src="https://github.com/wingsvn/break-the-web/assets/144009709/b393b08f-09e2-4abf-991c-c864ce052ebc">

<img width="272" alt="image" src="https://github.com/wingsvn/break-the-web/assets/144009709/850f9e33-2f59-4435-8dfb-819cea6faa98">

<img width="272" alt="image" src="https://github.com/wingsvn/break-the-web/assets/144009709/9fc44efe-5d79-429c-b58d-8ef7a87cd57f">

Uit de Lighthouse accessbility test kwam er ook een onvoldoende kleurcontrast, maar alleen op de tekst "privacy verklaring".

<img width="258" alt="image" src="https://github.com/wingsvn/break-the-web/assets/144009709/e9b03674-69b1-4280-a680-41abf164174b">

Verder heb ik ook nog zelf gekeken hoe de website wordt waargenomen door iemand met een kleurenzienstoornis.

<img width="518" alt="image" src="https://github.com/wingsvn/break-the-web/assets/144009709/4842da3e-aa73-44d4-96ba-936578c96b9f">


## muis/trackpad

Voor deze feature heb ik de keyboard test uitgevoerd.

Als eerst navigeert hij door het menu, vervolgens kun je eigenlijk amper door de website heen navigeren. Hij haat wel volgens DOM order, maar er is geen focus state aanwezig en tijdens het tabben beweegt de website niet mee. Je blijft bovenaan de website hangen, niet-wetende waar de focus ligt.

Na het menu hoor je door de carrousel te gaan, maar deze werkt niet, je krijgt ook het volgende te zien links onderaan:

<img width="165" alt="image" src="https://github.com/wingsvn/break-the-web/assets/144009709/1cab8d54-e57a-44da-872f-af2c2384807f">

Dit betekent dat de carrousel niet gevonden wordt.


Bij het tabben door een kleiner scherm waar het menu is verborgen onder een hamburger icoon, wordt het menu niet geopend en zie je dus ook weer niet waar op de website je bevindt.
