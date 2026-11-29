# Northguard Inspection – certificatenregister (project Termisol)

Statisch dashboard (geen server nodig) dat draait op GitHub Pages.

## Bestanden
- `index.html` – het dashboard
- `exceljs.min.js` – bibliotheek voor het lezen en schrijven van Excel (moet naast `index.html` staan)
- `shield-inspection.png` – het logo (optioneel: kopieer het uit de repository van de Northguard-site; ontbreekt het, dan wordt het van die site geladen)

## Online zetten met GitHub Pages
1. Maak een repository aan op GitHub en upload `index.html` en `exceljs.min.js` naar de hoofdmap.
2. Ga naar **Settings → Pages**.
3. Kies bij **Source** voor *Deploy from a branch*, branch `main`, map `/ (root)` en klik **Save**.
4. Na ongeveer een minuut staat het dashboard op `https://<gebruikersnaam>.github.io/<repository>/`.

## Gebruik
- **Nieuwe medewerker**: eigen scherm met alle velden; alleen de naam is verplicht.
- **Dubbelen**: bij uploaden worden medewerkers die al in het register staan (zelfde ID-/paspoortnummer, of zelfde naam en geboortedatum) niet overgenomen. Bijwerken kan met het vinkje in het importvenster.
- **Excel uploaden**: het bestand moet dezelfde indeling hebben als het sjabloon (zelfde kolommen als `Map1_Rev.xlsx` (A t/m AO, met Kewazo ladderlift in kolom Z), kolom A = `Company`. De oude indeling zonder Kewazo-kolom wordt ook herkend). Slepen naar het venster werkt ook.
- **Excel downloaden**: opgemaakt bestand met dezelfde kolommen, kleuren die in Excel zelf meelopen met de datum van vandaag, en een tabblad *Meldingen*. Dit bestand kan weer worden geüpload.
- **Dienstverband** (kolom B en rijkleur in het Excel): aangevinkt = in dienst; niet aangevinkt en groen = start binnenkort; niet aangevinkt en rood, of een zwarte rij = uit dienst. Medewerkers uit dienst tellen niet mee in de meldingen. Het moet een vaste opvulkleur zijn; voorwaardelijke opmaak kan niet worden uitgelezen.
- **Taal**: de knop EN/NL rechtsboven wisselt tussen Nederlands en Engels; de keuze wordt onthouden.
- **Instellingen**: termijnen (standaard 30 en 90 dagen) en welke kolommen als vervaldatum worden bewaakt.

## Privacy
De gegevens worden alleen in de browser van de gebruiker bewaard (localStorage) en niet naar GitHub verstuurd.
Zet het ingevulde Excel-bestand **niet** in de repository: het bevat geboortedatums en ID-/paspoortnummers.
