# Lighthouse test

## Accessibility resultaat

![image](https://user-images.githubusercontent.com/112861614/204152467-d4888cfd-3b2e-42bb-9e03-00a6538b912f.png)

### Aandachtspunten

Volgens de automatische Lighthouse test hebben de afbeeldingen geen (goede) alternatieve tekst.
Ook staat erbij dat dit alleen hoeft te gelden voor informatieve elementen. En is dus niet van toepassing op de afbeeldingen die ik toon.
Door Toolgankelijk toegankelijker te maken, kan ik iedere afbeeldingen een `alt=""` geven. Hierdoor begrijpt de browser en hulpprogramma's, zoals screenreaders, dat deze content niet informatief is en dus niet voorgelezen hoeft te worden.

![image](https://user-images.githubusercontent.com/112861614/204152847-3d9d2ee8-faed-40cc-a579-8abfea2f3f11.png)

Ook geeft de Lighthouse test aan, dat een checkbox geen bijbehorende `<label>` element heeft. Deze checkbox wil ik als darkmode switch gaan gebruiken en stylen. Zodra ik dit ga doen, kan ik dit bijvoorbeeld met een label duidelijk maken. _ 🌙 donkere modus _

![image](https://user-images.githubusercontent.com/112861614/204152902-8300d0fe-bd5e-4110-8392-73b89f502bbb.png)

# Handmatige test

## ⌨️ Start with the keyboard

## 🎧 Try it with a screen reader

## 🖲️ Interactive elements

## 🚩 headings and landmarks