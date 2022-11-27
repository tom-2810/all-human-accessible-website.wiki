# Lighthouse test

## Accessibility resultaat Homepage

![image](https://user-images.githubusercontent.com/112861614/204152467-d4888cfd-3b2e-42bb-9e03-00a6538b912f.png)

## Accessibility resultaat Toolboard

![image](https://user-images.githubusercontent.com/112861614/204153318-df26b31d-77e2-4214-9631-0977bc21bfac.png)

### Aandachtspunten

Volgens de automatische Lighthouse test hebben de afbeeldingen geen (goede) alternatieve tekst.
Ook staat erbij dat dit alleen hoeft te gelden voor informatieve elementen. En is dus niet van toepassing op de afbeeldingen die ik toon.
Door Toolgankelijk toegankelijker te maken, kan ik iedere afbeeldingen een `alt=""` geven. Hierdoor begrijpt de browser en hulpprogramma's, zoals screenreaders, dat deze content niet informatief is en dus niet voorgelezen hoeft te worden.

![image](https://user-images.githubusercontent.com/112861614/204153434-239643ea-89bb-4ced-81f5-d0c028b62240.png)

Ook geeft de Lighthouse test aan, dat een checkbox geen bijbehorende `<label>` element heeft. Deze checkbox wil ik als darkmode switch gaan gebruiken en stylen. Zodra ik dit ga doen, kan ik dit bijvoorbeeld met een label duidelijk maken. _ 🌙 donkere modus _ .
Voor het Toolboard meldt de test ook aandachtspunten met betrekking tot de labels. De checkboxes van iedere richtlijn hebben namelijk geen `<label>` buiten `<input>`. Ik zou een label kunnen maken die de checkbox meer betekenis geeft voor screenreader gebruikers. Vervolgens zet ik dit element op `display: none;`.

![image](https://user-images.githubusercontent.com/112861614/204153379-69a640a5-ad68-43a4-932a-0d601974491e.png)

# Handmatige test

## ⌨️ Start with the keyboard

## 🎧 Try it with a screen reader

## 🖲️ Interactive elements

## 🚩 headings and landmarks