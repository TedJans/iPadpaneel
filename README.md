# ThuisPaneel

Lichtgewicht Nederlandstalig dashboard voor een oudere iPad (Safari/iOS 12).

## Inhoud
- Klok en datum
- Tegels voor agenda, Gmail, weer, nieuws, notities en snelkoppelingen
- Kaarten tonen hun eerste inhoudsregel en vergroten inline uit op dezelfde achtergrondkleur
- Instellingen blijven zichtbaar tot je ze zelf sluit; opslaan staat boven en onderaan
- Lokale agenda met afspraken toevoegen en verwijderen
- Nieuwsheadlines uit een instelbare RSS-feed (standaard NOS)
- Uitgebreid weer met gevoelstemperatuur, luchtvochtigheid, wind, neerslag, UV-index, zonuren en driedaagse verwachting
- Live Google Agenda en vijf recente Gmail-inboxberichten na OAuth-toestemming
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
- Eigen agenda-afspraken, herinneringen, notities en instellingen worden lokaal in de browser opgeslagen en synchroniseren niet automatisch tussen apparaten. Google Agenda-data wordt via een OAuth-koppeling live opgehaald en alleen-lezen getoond.
- Vul in Instellingen de webapp-OAuth-client-ID van Google Cloud in. Schakel Google Calendar API en Gmail API in en registreer de exacte website-origin. De OAuth-client-ID wordt lokaal in elke browser opgeslagen; de gebruiker verleent toegang door de Agenda- of Gmail-kaart te openen. Gmail-leestoegang is een beperkte Google OAuth-scope en kan verificatie van de app vereisen.
- De nieuwsfeed toont RSS-koppen. De standaardbron is NOS; de RSS-feed kan via Instellingen worden aangepast. RSS wordt via RSS2JSON opgehaald en opent het artikel op de website van de bron.
- Gmail toont maximaal vijf recente inboxberichten en kan Gmail openen voor het hele postvak.
- Wis de websitegegevens niet zonder eerst een back-up te maken.
- Oude iOS-versies kunnen moderne Google-inlogschermen of websites beperkt ondersteunen. De app zelf gebruikt bewust gewone HTML/CSS/JavaScript.
