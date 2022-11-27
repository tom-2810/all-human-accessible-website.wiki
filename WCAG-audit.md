# Lighthouse test

## Accessibility resultaat Homepage

<img src="https://user-images.githubusercontent.com/112861614/204152467-d4888cfd-3b2e-42bb-9e03-00a6538b912f.png" width="420px">
<img src="https://user-images.githubusercontent.com/112861614/204153503-881d0c55-79ac-4768-a2e2-55457f9f6ab6.png" width="420px">

## Accessibility resultaat Toolboard

<img src="https://user-images.githubusercontent.com/112861614/204153318-df26b31d-77e2-4214-9631-0977bc21bfac.png" width="420px">
<img src="https://user-images.githubusercontent.com/112861614/204153568-d0d49619-5a89-44c1-9697-c18e2bc7100e.png" width="420px">

### Aandachtspunten

Volgens de automatische Lighthouse test hebben de afbeeldingen geen (goede) alternatieve tekst.
Ook staat erbij dat dit alleen hoeft te gelden voor informatieve elementen. En is dus niet van toepassing op de afbeeldingen die ik toon.
Door Toolgankelijk toegankelijker te maken, kan ik iedere afbeeldingen een `alt=""` geven. Hierdoor begrijpt de browser en hulpprogramma's, zoals screenreaders, dat deze content niet informatief is en dus niet voorgelezen hoeft te worden.

<img src="https://user-images.githubusercontent.com/112861614/204153434-239643ea-89bb-4ced-81f5-d0c028b62240.png" width="840px">

Ook geeft de Lighthouse test aan, dat een checkbox geen bijbehorende `<label>` element heeft. Deze checkbox wil ik als darkmode switch gaan gebruiken en stylen. Zodra ik dit ga doen, kan ik dit bijvoorbeeld met een label duidelijk maken. _ 🌙 donkere modus _ .
Voor het Toolboard meldt de test ook aandachtspunten met betrekking tot de labels. De checkboxes van iedere richtlijn hebben namelijk geen `<label>` buiten `<input>`. Ik zou een label kunnen maken die de checkbox meer betekenis geeft voor screenreader gebruikers. Vervolgens zet ik dit element op `display: none;`.

<img src="https://user-images.githubusercontent.com/112861614/204153379-69a640a5-ad68-43a4-932a-0d601974491e.png" width="840px">

# Handmatige test

## ⌨️ Start with the keyboard

De tab volgorde gaat zoals ik wil dat het werkt. De eerste tab begint namelijk bij het logo - Begin hier knop - Lees meer knop. Vervolgens helemaal onderaan weer een Begin knop en als laatste Vragen? knop.

Ook bij het Toolboard begint de tab bij het logo. Maar vervolgens brengt de volgende tab mij naar het eerste richtlijn element met daarna de checkbox. Dit lijkt in eerste instantie misschien de bedoeling, maar de navigatie komt pas aan het einde aan bod. Deze volgorde klopt natuurlijk niet. De navigatie rechts in beeld, zou namelijk eerst in focus moeten komen. Dit is op te lossen met een tabindex. Daarnaast verwachte ik een probleem nadat er een principe geselecteerd zou zijn in de navigatie. Tot mijn verbazing werkte dit wel al goed. De focus ligt namelijk meteen bij de betreffende principe/richtlijn.

## 🎧 Try it with a screen reader

Tijdens het gebruiken van de Verteller die met Windows word meegeleverd, werd alle informatieve content voorgelezen. Toch kan ik me voorstellen dat de headings die ik gebruik verwarrend kunnen zijn, zoals: "W3C. Richtlijnen". Daarnaast werd de afbeelding op de homepage voorgelezen als "afbeelding", wat natuurlijk onnodig is. Zoals ik al bij de Lighthouse test had omschreven, kan ik hiervoor een `alt=""` meegeven aan het `<img>` element.

## 🖲️ Interactive elements

Door herkenbare elementen te gebruiken, zoals vierkante checkboxes verbeter ik de User Experience. Ook zorg ik ervoor dat klikbare elementen een `cursor: pointer;` hebben, zodat de klik functie duidelijk is.
Voor de uitklapbare `<details>` elementen heb ik een driehoekje gemaakt die van kleur veranderd en omdraait, zodra de inhoud word getoond.

Ik vind nog wel dat ik duidelijke(re) hover en focus states kenbaar kan maken. De knoppen worden groter op hover, maar met een kleur tint kan ik het verbeteren.

## 🚩 Headings and Landmarks

Door gebruik te maken van zoveel mogelijke semantische code, help ik browser de content te begrijpen. Ook gebruik ik de headings in chronologische volgorde. Hieronder twee resultaten vanuit de Chrome extensie: "Web Developer".

### Document outline Home

<img src="https://user-images.githubusercontent.com/112861614/204154840-bd2d3a5b-5715-4cc0-8697-1eeddcb20d41.png" width="840px">

### Document outline Toolboard

<img src="https://user-images.githubusercontent.com/112861614/204154814-3e837f67-baf2-4663-976f-1f9e867772e9.png" width="840px">
