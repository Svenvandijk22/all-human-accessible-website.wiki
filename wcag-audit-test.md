# De score
<img width="682" height="893" alt="Schermopname (85)" src="https://github.com/user-attachments/assets/75ae29d0-69c5-4d19-9b4e-f8c9cec0dd57" />



## passed audits

### Afbeeldingselementen bevatten [alt]-kenmerken

Alle afbeeldingen bevatten in de html bevatten een altkenmerk


### title website

Document bevat een <title>-element<br>
De titel geeft gebruikers van een schermlezer een overzicht van de pagina.

### [aria-hidden="true"] is niet aanwezig in het document <body>

informatie in de body (belangrijke content) wordt door aria hidden true niet weggelaten

### langkenmerk

html element bevat een [lang]-kenmerk Als de pagina geen lang-kenmerk precies aangeeft, neemt een schermlezer aan dat<br>
de pagina is geschreven in de standaardtaal die de gebruiker heeft gekozen toen de schermlezer werd ingesteld.<br>
Als de pagina niet in de standaardtaal is geschreven, kan de schermlezer de tekst van de pagina mogelijk niet juist voorlezen.

### Links zijn te onderscheiden zonder afhankelijk te zijn van kleur.

Voor veel gebruikers is tekst met weinig contrast moeilijk of onmogelijk te lezen. Met onderscheidbare linktekst wordt de <br>
gebruikerservaring voor slechtzienden verbeterd. Ik heb in mijn website de links kwa kleur goed in contrast gezet waardoor de link goed zichtbaar is.



## failed audits

### de oostlabel

De contrastverhouding van achtergrond- en voorgrondkleuren is niet voldoende<br>
Voor veel gebruikers is de tekst met weinig contrast in het oost label moeilijk te lezen. 
<img width="670" height="189" alt="Schermopname (86)" src="https://github.com/user-attachments/assets/2ad10993-5520-4a51-9a5e-7caea49e8abf" />

Oplossing: de tekst donker de maken wat zorgt voor een beter contrast op een lichte achtergrond.

### Links hebben geen herkenbare naam

 er staat geen arial label in de links en a en wordt dan voorgelezen als en link met geen beschrijving voor mensen met een visuele beperking.

<img width="670" height="533" alt="Schermopname (87)" src="https://github.com/user-attachments/assets/a0dae844-a667-40ca-8648-0cc4a75cf000" />

Oplossing: om een arial label toe tevoegen aan de link met een beschrijving erin 

### lijst ul bevat niet alleen li

Dit betekent dat binnen een <ul> alleen <li>-elementen zijn toegestaan als directe kinderen. In mijn geval had ik een afbeelding <img> los <br>
in de lijst geplaatst, zonder dat deze in een <li> stond. Hierdoor werd de lijststructuur ongeldig, en kunnen de schermlezers de inhoud <br>
niet goed voorlezen.

<img width="651" height="499" alt="Schermopname (88)" src="https://github.com/user-attachments/assets/63e9b9ea-1284-48be-8415-23e78780b3de" />

oplossing: De oplossing is om de afbeelding binnen een <li>-element te plaatsen, zodat de structuur goed is en schermlezers <br>
de lijst weer juist herkennen.



