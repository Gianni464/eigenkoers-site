# EigenKoers website: instructies voor Claude

Dit is de website van **EigenKoers**, motivatie- en mindsetcoaching. Live op https://eigen-koers.com.
De eigenaar (Charissa) is geen programmeur: leg kort en in gewoon Nederlands uit wat je verandert.

## Hoe de site werkt
- De hele site is één bestand: `index.html` (HTML, CSS en JavaScript samen). Geen build-stap, geen framework.
- Logo-bestanden staan in `logos/`.
- Hosting: Netlify, gekoppeld aan deze GitHub-repository. **Elke push naar `main` gaat binnen ongeveer een minuut live** op eigen-koers.com.
- Werkwijze bij een wijziging: pas `index.html` aan, bekijk het resultaat (desktop én telefoonformaat 390px), laat de eigenaar het goedkeuren, dan pas `git commit` en `git push`.
- Twijfel of iets mis gaat? Niet pushen, eerst vragen.

## Huisstijl (niet zomaar veranderen)
- Kleuren: donkerblauw `#293F50`, zand `#DCCBB4`, gebroken wit `#F8F6F1`, grijsblauw `#829BA5`, wit.
- Lettertype: Plus Jakarta Sans (Google Fonts).
- Strak ontwerp: geen afgeronde hoeken (border-radius 0), geen emoji's.
- Foto's: Unsplash, bij gevoelige doelgroepen geen herkenbare gezichten.

## Schrijfregels
- **Nooit gedachtestreepjes (—) in teksten**: gebruik een punt of komma. Dat oogt anders als AI-tekst.
- Geen prijzen op de site: prijs en invulling worden besproken in het intakegesprek.
- Geen vast aantal sessies noemen: alles is maatwerk.
- Toon: warm, professioneel, kort. Je-vorm voor particulieren, u-vorm mag voor gemeenten.

## Inhoud
- Programma's (volgorde aanhouden): **Persoonlijk** (particulieren, 12 tot 65 jaar), **Junior** (onderwijs: voortgezet onderwijs, mbo, hbo, universiteit), **Professional** (bedrijven: medewerkers en leidinggevenden), **Herstel** (gedupeerden toeslagenaffaire, vergoed via de gemeente).
- Intakegesprek: altijd kosteloos en altijd online.
- Afspraken worden geboekt via Cal.com: `BOOKING_URL` in `index.html` (zoek op `const BOOKING_URL`). Alle knoppen met class `js-book` openen die agenda.
- Footer bevat nog placeholders `[adres]`, `[postcode + plaats]`, `KVK [nummer]`: alleen invullen met gegevens die de eigenaar zelf geeft.

## Controle vóór elke push
1. Geen `—` in de tekst (`grep -c "—" index.html` moet 0 zijn).
2. Op telefoonformaat valt niets buiten het scherm.
3. De knoppen "Plan intakegesprek" openen nog de agenda.
