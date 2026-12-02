# ThuisPaneel

Lichtgewicht Nederlandstalig dashboard voor een oudere iPad (Safari/iOS 12).

## Inhoud
- Klok en datum
- Tegels voor Google Agenda, Gmail, weer, nieuws, notities en snelkoppelingen
- Lokale herinneringen en notities
- Instelbare weerlocatie
- JSON-back-up maken en terugzetten
- Geen account of serverdatabase nodig

## Publiceren via GitHub Pages
1. Maak een nieuwe GitHub-repository.
2. Upload alle bestanden en mappen uit deze ZIP (niet de ZIP zelf).
3. Ga naar **Settings → Pages**.
4. Kies **Deploy from a branch**, branch `main`, map `/ (root)`, en sla op.
5. Open de getoonde HTTPS-link op de iPad in Safari.

## Op de iPad zetten
1. Open de website in Safari.
2. Tik op Delen → **Zet op beginscherm**.
3. Start voortaan via het nieuwe beginscherm-icoon.
4. Laat de iPad aan de oplader; de getoonde foto liet 2% batterij zien.

## Beperkingen
- Weer gebruikt Open-Meteo en vraagt locatie-toestemming, of gebruikt een plaatsnaam die je zelf instelt.
- Agenda en Gmail openen de Google-websites. Directe Gmail-/Agenda-integratie met ingebouwde gegevens vereist OAuth/API-configuratie en is niet inbegrepen.
- Nieuws opent de ingestelde nieuwswebsite; er is geen live nieuwsfeed in het dashboard ingebouwd.
- Notities, herinneringen en instellingen worden lokaal in Safari opgeslagen. Wis de websitegegevens niet zonder eerst een back-up te maken.
- Oude iOS-versies kunnen moderne Google-inlogschermen of websites beperkt ondersteunen. De app zelf gebruikt bewust gewone HTML/CSS/JavaScript.
