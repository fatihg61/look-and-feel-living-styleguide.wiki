# Analyseren

De sprint ging over accessibility dus toegankelijkheid voor alle eindgebruikers op het net! Onze focus lag vooral bij mensen met een visuele beperking. 

Het doel van deze leertaak is om een onze page die we hadden gemaakt voor de vorige sprint toegankelijker te maken voor de eindgebruikers. Om een beeld te krijgen van wat er moet gebeuren hiervoor maken we gebruik van automatische en handmatige testen die we tijdens de lessen hebben behandeld.

### Lighthouse test
Zoals te zien op de schermafbeelding zitten we met de automatische test op een keurige 82%. Ik had zelf al zoiets gezien de pagina niet al te veel code bevat en ik met code schrijven altijd logische keuzes probeer te nemen zo dat ik later niet met 5 a4'tjes per pagina eindig. Als ik ook kijk naar de meldingen ziet het niet als een bepaalde ingewikkelde probleem uit. 

![image](https://user-images.githubusercontent.com/112856020/198910531-1f2d9d55-b511-47f7-bfdf-1a4f8f5cd476.png)

### Handmatige test A11y

Ik heb tijdens de handmatige test van A11Y gebruik gemaakt van de checklist. zie hieronder mijn bevindingen.

1. Keyboad test
Je kan aan de hand van de keyboard navigeren door de pagina behalve dan bij google maps. Je kan niet tabben tussen de verschillende POI. Misschien zou ik het wel kunnen oplossen door middel van JS een sidebar te kunnen maken met PoI's want dan zou je het wel doormiddel van je keyboard kunnen selecteren.

2. Screenreader test
Het zelfde probleem eigenlijk zoals met de keyboard. Ik kan alles gebruiken in me page alles wordt ook opgelezen alleen wanneer we beginnen met PoI krijgen het niet aan de praat. de oplossing van hier boven zou dat kunnen oplossen.

3. interactive elements
Ik heb klikbare elementen in de header een hover effect gegeven zodat het makkelijker herkenbaar is. en de tekst is ook leesbaar door een screenreader.

4. headings and landmarks
Op een logische hiërarchisch manier alles onder elkaar zetten. Van de header boven en footer onder en de h1 boven en h6 onder bijvoorbeeld alles moet in een logische volgorde zijn om zo geen verwarring te veroorzaken.

Bij de handmatige test zien we dat eigenlijk een heel ander probleem te voorschijn komt dan wat light house aan geeft. Alleen helaas wegens dat we nog niet gevorderd zijn in JS kan hier niks mee doen maar het is wel iets wat me leuk lijkt voor in de toekomst.

Ik zal tijdens deze taak dan vooral aan de hand van Lighthouse de toegankelijkheid van me page verbeteren. 

