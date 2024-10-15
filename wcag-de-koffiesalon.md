# Lighthouse Test
![wcag_lighthouse](https://github.com/user-attachments/assets/9471396b-2310-4aac-924f-70d22dfea367)

Positieve punten:
- Goede volgorde van heading-elementen:
De headings (zoals h1, h2, etc.) zijn in de juiste volgorde geplaatst, dit zorgt ervoor dat screen readers makkelijk door de tekxt heen kunnen.
- Afbeeldingen hebben een alt-attribuut: Dit betekent dat er tekst wordt ingeladen als er iets mis is met de foto.
- Er is geen element met tab index die groter is dan 0, dit maakt het makkelijker voor mensen met een screen reader om door de pagina heen te gaan.

Verbeterpunten:
- Laag contrast op bepaalde teksten:
Sommige teksten hebben onvoldoende contrast, waardoor ze moeilijk te lezen zijn. Dit kan worden verbeterd door de achtergrondkleur iets donkerder te maken.
- HTML-element mist het lang-attribuut:
Het html element heeft geen lang-attribuut. Dit kan makkelijk opgelost worden door het attribuut toe te voegen.
- Logo-link is niet duidelijk als link:
Het logo is een link, maar bevat geen tekst binnen de a tag (alleen een afbeelding). Omdat de link alleen naar de hoofdpagina leidt op een one-page website, is de link mogelijk overbodig. De <a>-tag kan verwijderd worden en alleen de img kan blijven staan.


# Handmatige Tests
Positieve punten:

- Geen automatische pagina-refresh:
De pagina gebruikt geen http-equiv="refresh", wat belangrijk is omdat automatische refreshes problematisch zijn voor schermlezers. Die zouden na elke refresh opnieuw moeten beginnen met het lezen van de pagina.

Verbeterpunten:

Weinig gebruik van ARIA-labels:
De website maakt nauwelijks gebruik van ARIA-attributen die essentieel zijn voor de toegankelijkheid. Er is slechts één ARIA-attribuut gebruikt: aria-current="page". Deze kan in een nav gebruikt worden om de screen reader te laten zien op welke pagina de gebruiker zich bevindt.

Ontbrekende ARIA-role-elementen:
Er zijn nauwelijks ARIA-roles gebruikt zoals meter, progressbar, of treeitem, die screen readers meer context zouden geven. De roles die wel gebruikt worden:
  - role="banner" wordt gebruikt om de header van een pagina aan te geven.
  - role="navigation" wordt gebruikt om een nav aan te geven
  - role="button" deze laat screen reader zien dat het element een button is die geklickt kan worden
  - role="dialog" deze helpt screenreaders navigeren binnen een stuk tekst.

Geen ARIA-labels of aria-labelledby:
Er zijn geen aria-label of aria-labelledby attributen gebruikt, deze attributen geven elementen zonder duidelijke inhoud een beschrijvende naam.

Overmatig gebruik van div elementen:
De hele website is opgebouwd uit div elementen, zelfs voor belangrijke onderdelen zoals headers, buttons, navigatie, etc. Dit is niet semantisch correct en maakt de website moeilijker te navigeren voor mensen met een beperking.

alt-attributen bij afbeeldingen:
In de alt attributen hebben staat een heele zin geschreven, niet iets dat kort ben krachtig is.

Onduidelijke links naar Instagram:
Er zijn vier links naar Instagram naast elkaar, maar ze zijn pas zichtbaar als je eroverheen hovert of erop klikt.

Screen reader werkt niet optimaal:
De screen reader leest alle tekst op de pagina sequentieel, zelfs de minder belangrijke teksten. Dit kan verbeterd worden door de HTML sematisch te maken en. Daarnaast leest de screen reader de pagina in het Engels, terwijl de content in het Nederlands is. Dit komt doordat het lang-attribuut ontbreekt.

## conclusie
Deze website is niet toegankelijk voor gebruikers met een screenreader. Het is een kleine, één-pagina website, navigeren zonder ARIA-labels en semantische HTML kan lastig zijn. Maar het is wel mogelijk om belangrijke informatie uit de website te halen, zoals locaties en contact informatie.
