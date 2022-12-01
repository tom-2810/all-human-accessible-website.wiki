# Labels

De eerste verbetering die ik heb aangebracht om Toolgankelijk toegankelijker te maken zijn de labels. Uit de Lighthouse test kwam namelijk het volgende aandachtpunt: "Form elements do not have associated labels". Deze melding had betrekking op de checkboxes voor de richtlijnen checklist. De oplossing kwam voor mij niet vanzelf sprekend, aangezien er al een label element aanwezig was, om het input element. Maar dit label element gaf verder nog niets door, waardoor hulpprogramma's zoals een screenreader niet wisten waar deze checkbox voor zal dienen. Door middel van een aria-label heb ik dit wel kunnen aangeven. Met `<label aria-label="Richtlijn 1 punt 1 Tekstalternatieven">` heb ik dit probleem opgelost.

# Alt

Ook gaf Lighthouse aan dat er alt attributen miste. Hier had ik bewust voor gekozen, omdat ik dacht dat deze alleen nodig zijn bij informatieve content. Blijkbaar moet je dit expliciet aangeven door een lege alt toe te voegen `alt=""`. 

# Verbeterde Lighthouse test

## Resultaat Homepage
<img src="https://user-images.githubusercontent.com/112861614/205074455-7fa966f9-3145-4d8c-bece-a77a9d631c60.png" width="420px">