# Code documentatie

Deze pagina bevat de documentatie voor mijn code die ik heb gemaakt tijdens het vak Web App From Scratch. De webpagina is een persoonlijke pagina van het eendje. De webpagina is gemaakt om te oefenen met API's, JSON.files en mijn vaardigheden in CSS, HTML en Javascript te verbeteren.

## HTML Structuur

### Document structuur 
Het HTML document bevat een header,main en een footer

### Header 

![image](https://github.com/JustinPrins98/web-app-from-scratch-2324/assets/118190801/ca119297-21cb-4835-aaee-b38ed0c63975)

De header bevat een fixed nav met een mijn naam "Justin Prins" en een eenden icoon. Het icoontje is klikbaar en scrollt je naar de button die ervoor zorgt dat je een random eenden foto te zien krijgt.

### Main 

![image](https://github.com/JustinPrins98/web-app-from-scratch-2324/assets/118190801/9351ea38-debc-46bc-8755-a250fb9b8e0b)

De main is onderverdeel in 3 verschillende secties.

### Sectie 1 

![image](https://github.com/JustinPrins98/web-app-from-scratch-2324/assets/118190801/1f74e9d2-cc9e-4772-bda6-06272b7b87dc)

Deze sectie laat een png afbeelding zien van het eendje wat ik bij de introductie van de minor heb ontvangen. Onder het eendje staan buttons, wanneer je op de buttons klikt verschijnt er informatie over het eendje in het vakje naast het eendje. De informatie komt vanuit een JSON.file.

### Sectie 2

![image](https://github.com/JustinPrins98/web-app-from-scratch-2324/assets/118190801/c59c74d9-3234-4926-bc21-6f2dce69d2b5)

Deze sectie bevat wat aanvullende tekt over het eendje. De tekt is gegenereerd door chatgpt. Naast de text staat een button en een afbeelding. De button is gelinkt met een Unsplash API wanneer je op de button klikt zal er een willekeurig afbeelding van een een in de figure verschijnen.

### Sectie 3 

![image](https://github.com/JustinPrins98/web-app-from-scratch-2324/assets/118190801/c5314724-9a1c-433c-bd17-80fd51387dd1)

Deze sectie bevat 3 karakter waarop de eend op zou willen poepen. Wanneer je op een bepaalde VH komt binnen de webpagina zullen de karatkers een klein beetje bewegen.

### Footer 

![image](https://github.com/JustinPrins98/web-app-from-scratch-2324/assets/118190801/7963c315-d29c-465a-92da-3772c3111984)

De footer bevat contact informatie ook deze tekst is gegenereerd door chatgpt.

## CSS Styling

Dingen waar ik vooral mee gewerkt heb binnen CSS tijdens deze opdracht zijn.

### Flexboxes 

![image](https://github.com/JustinPrins98/web-app-from-scratch-2324/assets/118190801/17aa7675-dec8-40ee-85f1-2758ea769ef1)

Voorheen gebruikte ik niet zo vaak flexboxes en was ik slecht in het plaatsen van elementen. Ik heb bij het maken van deze CSS veel gewerkt met flexboxes om elementen te plaatsen en flex-wrap om elementen responsive te maken.

### Media Queries

![image](https://github.com/JustinPrins98/web-app-from-scratch-2324/assets/118190801/fc6cb2e7-160c-4d98-8b90-d479f5c68e1f)

Media Queries heb ik nooit eerder toegepast in CSS. Dit keer moest ik het wel gebruiken omdat ik op een bepaald breakpoint de tekst onder elkaar moest krijgen. Dit heeft geholpen om de pagina responsive te krijgen en heeft mij de basis van media queries geleerd.

### Hover states 

![image](https://github.com/JustinPrins98/web-app-from-scratch-2324/assets/118190801/5ce17e7a-6c20-45f9-914e-6e1a0b2d52b0)

Om buttons te stijlen wanneer je erover heen hovert.

### Wat kan ik anders doen

Wat ik de volgende keer anders kan doen. Costum properties en benamingen: De volgende keer wil ik costum properties toevoegen om makkelijker de styling aan te passen eventueel een darkmode toe te voegen. Ook wil ik mijn classnames verbeteren om mijn CSS meer structuur te geven waardoor het voor mij en voor anderen overzichtelijker wordt.

## JavaScript

### fetchData

![image](https://github.com/JustinPrins98/web-app-from-scratch-2324/assets/118190801/b6f13e2b-52d2-4eee-b4c8-a60d411e010b)

Hier maak ik de functie aan die data haalt uit mijn json file, die op github staat. 'return' statement zorgt ervoor dat het resultaat van de
fetch functie wordt doorgegeven aan de rest van het programma. .then staat toe dat de code wordt uitgevoerd als !response.ok is wordt er
de json file gereturned. Gaat dit fout dan wordt throw getriggerd en om te voorkomen dat er vanaf het begin een error op de site wordt getoond
wanneer er iets fout gaat, gebruikt ik .catch.

### toggleDisplayData

![image](https://github.com/JustinPrins98/web-app-from-scratch-2324/assets/118190801/f3dc45a0-2993-461d-8d81-351a2a37a51c)

De functie toggleDisplayData(key) regelt de weergave van gegevens op basis van een specifieke key. Wanneer de huidige key gelijk is aan de opgegeven key, wordt de weergave van gegevens gewist. Als de keys niet overeenkomen, wordt via een asynchrone fetchData-functie gegevens opgehaald en getoond in het outputDiv-element, specifiek gerelateerd aan de opgegeven key.

### De knoppen

![image](https://github.com/JustinPrins98/web-app-from-scratch-2324/assets/118190801/fd740638-3dfa-40ac-9da0-7444842c586c)

Hier worden een paar consts aan html elementen(id) gekoppeld. Er zitten nu event listeners aan de knoppen. ToggleDisplayData(key)-functie wordt aangeroepen wanneer er op een knop wordt geklikt.

### Unsplash API

![image](https://github.com/JustinPrins98/web-app-from-scratch-2324/assets/118190801/ae8377d5-5f53-4866-9ea7-65671388de2c)

Deze code haalt willekeurige eendafbeeldingen op van de Unsplash API wanneer er op een knop met ID "getRandomDuck" wordt geklikt. Het gebruikt een acceskey om toegang te krijgen tot de API. Nadat de afbeeldings-URL is ontvangen, wordt deze toegewezen aan het src-attribuut van een afbeeldingselement met ID "duckImage" op de webpagina. Eventuele fouten tijdens het fetchen van de afbeelding worden afgehandeld en gelogd naar de console.

### Scroll

![image](https://github.com/JustinPrins98/web-app-from-scratch-2324/assets/118190801/fa5d1ed7-9b7b-4a40-ae19-13098e57e8b3)

Er wordt een scroll event listener toegevoegd aan de pagina, die controleert of de gebruiker naar de sectie is gescrolld door de positie van de pagina te vergelijken met de berekende offset. Als de gebruiker naar de sectie heeft gescrolld, past de code transformaties toe op de podiumitems om ze omhoog te bewegen.

### NAV image

![image](https://github.com/JustinPrins98/web-app-from-scratch-2324/assets/118190801/133417c3-9a67-4a18-8d26-e3ea1a422a65)

Deze code voegt een event listener toe aan een klikbaar element met de ID 'clickableNavImage'. Wanneer dit element wordt geklikt, wordt de functie uitgevoerd. Deze functie zoekt het element met de ID 'duckImage' en schuift de viewport van de pagina naar dit element met een vloeiende animatie, dankzij de optie 'smooth' in de methode 'scrollIntoView'.

### Aanvullingen

De code bevat comments om de overzichtelijkheid te bevorderen. De Web app is gebouwd met HTML, CSS en vanilla JavaScript. De Web app maakt gebruik van externa data zoals JSON files en een Unsplash API.