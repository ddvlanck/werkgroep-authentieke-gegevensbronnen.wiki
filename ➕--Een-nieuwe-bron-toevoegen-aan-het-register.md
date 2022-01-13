# Ik wil een nieuwe bron toevoegen

> Deze pagina bevat informatie om als gebruiker een volledig nieuwe bron te registeren en publiceren op het register voor authentieke gegevensbronnen.

## Wat kan ik terugvinden in deze repository?

Elke bron heeft zijn eigen directory waarin de configuratie en de bijhorende documenten worden opgeslagen. De directory van elke bron kan gevonden worden op de **master branch** in de directory _bronnen_ ↓. De andere directories (.circleci, scripts en images) moeten ***nooit*** door de gebruiker zelf aangepast worden.

![Overzicht repository](https://github.com/ddvlanck/werkgroep-authentieke-gegevensbronnen/blob/master/images/overzicht-repository.PNG)

In deze directory heeft elke bron zijn eigen directory met daarin een configuratiebestand, een Markdown-bestand met een korte beschrjving van de bron en een directory waar alle documenten relevant voor de bron opgeslagen kunnen worden.

![Overzicht directory van een bron](https://github.com/ddvlanck/werkgroep-authentieke-gegevensbronnen/blob/master/images/overzicht-directory-agb-bron.PNG)

*Inhoud van de directory van een bron → Het configuratiebestand (configuratie.json), de beschrijving (beschrijving.md) en de directory 'documenten' met nul of meerdere documenten voor de bron*

## Het configuratiebestand

Om een bron te publiceren op het register dient een configuratiebestand met de naam `configuratie.json` aanwezig te zijn. Het configuratiebestand is een JSON-bestand en moet volgende velden bevatten:
### `naam`
De naam van de bron zoals ze gepubliceerd dient te worden op het register

### `status`
De huidige status van de bron. Mogelijke opties zijn `erkend`, `kandidaat` of `lopend`

### `statusDetail`
Meer informatie over de huidige status van de bron

### `datumStatus`
Datum waarop de bron de huidige status kreeg

### `verantwoordelijkeOrganisatie`
De organisatie die verantwoordelijk is voor de bron

### `organisatielink`

De data.vlaanderen URI van de organisatie en is als volgt opgebouwd → https://data.vlaanderen.be/id/organisatie/{OVO-code}. De OVO-code van de organisatie is eenvoudig terug te vinden via de [Wegwijs-applicatie](https://wegwijs.vlaanderen.be/).

### `contactpersoon` 

Eén of meer contactpersonen die gecontacteerd mogen worden over deze bron. Dit veld stelt een lijst (`[]`) voor. Elk item (`{}`) in de lijst heeft twee velden, namelijk `naam` en `email`. Bijvoorbeeld, voor een bron met contactpersonen ziet de waarde er als volgt uit:
```json
[
   {
      "naam":"John Doe",
      "email":"johndoe@example.com"
   },
   {
      "naam":"Jane Doe",
      "email":"janedoe@example.com"
   }
]
```

Er zijn echter verschillende scenario's mogelijk:
- Er is (nog) geen contactpersoon voor de bron → Geef als waarde een lege lijst mee: `[]`
- Er is is een naam, maar geen email → Laat het veld email leeg ↓
```json
[
   {
      "naam":"John Doe",
      "email":""
   }
]
```

### `opmerking`
Eventuele opmerking over de bron

### `beschrijving`

De naam van het Markdown-bestand waarin een korte beschrijving van de bron staat. Bij voorkeur heet dit bestand `beschrijving.md` en staat in dezelfde map als het configuratiebestand (root van de bronmap).

### `documenten`
Eén of meerdere documenten die samen met de bron gepubliceerd dienen te worden op het register. Als waarde wordt een lijst (`[]`) met nul of meer items (`{}`} verwacht. Elk item heeft twee velden namelijk, `weergaveNaam` en `documentNaam`. Het eerste veld dient om de naam in te stellen van het document op de website, terwijl het tweede de naam is van het bestand zoals het werd opgeslagen in de directory `documenten` van de bron.

Zie het voorbeeld onderaan (configuratie bron Actie-en Waakgebieden) → Daar heeft het veld `weergaveNaam` de waarde "Advies erkenning Actie- en waakgebieden" en is dat ook zo te zien op de website. De 'echte' naam van het document, m.a.w. de naam van het document in de directory `documenten` van de bron is "Actie- en waakgebieden - def.docx".

**Documenten die niet in de directory `documenten` zijn opgeslagen, zullen ook niet getoond kunnen worden op de website**.

### `links`

Eén of meer interessante links voor gebruikers van de bron. Dit veld verwacht een lijst (`[]`) met nul of meer items (`{}`). Elk item heeft twee velden, namelijk, `naam` en `url`.

### Voorbeeld van een volledig configuratiebestand

Hieronder staat het configuratiebestand van de bron Actie- en Waakgebieden. ↓

```json
{
  "naam": "Actie- en Waakgebieden",
  "status": "kandidaat",
  "statusDetail": "Gevalideerd",
  "datumStatus": "01/10/2020",
  "verantwoordelijkeOrganisatie": "Departement Omgeving",
  "organisatielink" : "https://data.vlaanderen.be/id/organisatie/OVO003323",
  "contactpersoon" : [
    {
      "naam": "Marleen Van Damme",
      "email": "marleen.vandamme@vlaanderen.be"
    }
  ],
  "opmerking" : "",
  "beschrijving" : "beschrijving.md",
  "documenten" : [
    {
      "weergavenaam" : "Advies erkenning Actie- en waakgebieden",
      "documentnaam" : "Actie- en waakgebieden - def.docx"
    }
  ],
  "links" : [
    {
      "naam" : "Metadatacatalogus",
      "url" : "https://metadata.vlaanderen.be/srv/dut/catalog.search#/metadata/dd8142d6-ec08-4264-a9c2-f29c2b4ea869"
    },
    {
      "naam" : "Geopunt",
      "url": "https://www.geopunt.be/catalogus/datasetfolder/dd8142d6-ec08-4264-a9c2-f29c2b4ea869"
    }
  ]
}
```

## Een beschrijving van de bron

Elke bron dient voorzien te zijn van een (korte) beschrijving, die vervolgens getoond wordt op de website. Die beschrijving dient te gebeuren in een Markdown-bestand (`.md`) en heet bij voorkeur `beschrijving.md`. Vanuit het configuratiebestand, via het veld `beschrijving` moet verwezen worden naar dit bestand.

**Dit bestand staat in dezelfde map als het configuratiebestand van de bron (root van de bronmap)**

## Documenten voor deze bron

Alle relevante documenten voor een bron dienen in de directory `documenten` van de bronmap geplaatst te worden. Vanuit het configuratiebestand wordt naar deze documenten verwezen via `documenten > documentNaam`. In het veld `documentNaam` is het voldoende om de naam van het document zoals het werd opgeslagen in de directory over te nemen.

**Documenten die niet in deze directory opgeslagen worden zullen niet correct weergegeven worden op de website**

## Configuratie, documenten en beschrijving van de nieuwe bron toevoegen aan deze repository

Er zijn twee mogelijkheden om al het nodige toe te voegen aan GitHub

### Manueel aanmaken via GitHub

Indien je voor deze optie kiest, maak je best eerst het configuratiebestand aan en doe je als volgt
- Navigeer naar de directory `bronnen`
- Rechtsboven vind je en klik je op de knop 'Add file' > 'Create new file'.

![](https://github.com/ddvlanck/werkgroep-authentieke-gegevensbronnen/blob/master/images/add-file-github.PNG)

- Bovenaan kan je nu het pad configureren → Je geeft als eerste de naam in van de nieuwe bron en sluit af met een forward slash (`/`).
- Na de `/`, type je nu de naam van het configuratiebestand, namelijk `configuratie.json`

Het pad moet er nu als volgt uit zien: 
![](https://github.com/ddvlanck/werkgroep-authentieke-gegevensbronnen/blob/master/images/pad-nieuwe-bron.PNG)

- Vervolgens kan je nu starten met het opstellen van de configuratie in JSON-formaat. Je kan van nul af aan beginnen of de configuratie van een andere bron overnemen en die aanpassen voor de nieuwe bron
- Het configuratiebestand is nu klaar en kan toevoegen worden! Klik onderaan op de groene knop `Commit new file'.

![](https://github.com/ddvlanck/werkgroep-authentieke-gegevensbronnen/blob/master/images/overzicht-toevoegen-configuratie.PNG)
*Overzicht bij het aanmaken van het configuratiebestand via GitHub. Bovenaan staat het geconfigureerde pad, namelijk `/bronnen/{naam-nieuwe-bron}/configuratie.json`. In het midden staat de inhoud van het configuratiebestand in JSON-formaat en onderaan de knop 'Commit new file' om het bestand toe te voegen op GitHub.*

### Lokaal aanmaken en uploaden naar GitHub

De gebruiker kan er ook voor kiezen om lokaal deze structuur op te bouwen. Hiervoor maakt de gebruiker op zijn computer een directory (map) aan met de naam van de bron, bijvoorbeeld nieuwe-test-bron. Houdt hierbij rekening om geen hoofdletters te gebruiken. In deze directory moeten volgende zaken aanwezig zijn:
- Een confguratiebestand met de naam `configuratie.json`
- Een Markdown-bestand met een (korte) beschrijving van de bron. Bij voorkeur heeft dit bestand de naam `beschrijving.md`. De gekozen naam moet overgenomen worden in het configuratiebestand bij het veld `beschrijving`. 
- Een directory met naam `documenten`, waarin alle relevante documenten van deze bron geplaatst worden.

Eenmaal alle nodige zaken aanwezig zijn in deze directory surft de gebruiker naar de [repository voor authentieke gegevensbronnen](https://github.com/informatievlaanderen/werkgroep-authentieke-gegevensbronnen). In deze repository klikt hij op de map `bronnen`. Rechtsboven selecteert de gebruiker 'Add file' > 'Upload files'. Vervolgens kan de gebruiker één of meer bestanden uploaden.

**Het is belangrijk dat de gebruiker de *directory* naar dit upload-veld sleept! Dit zal ervoor zorgen dat het pad meteen juist staat.** 

![](https://github.com/ddvlanck/werkgroep-authentieke-gegevensbronnen/blob/master/images/upload.PNG)
*Om een nieuwe bron toe te voegen moet gebruiker **de volledige directory slepen naar het upload-veld**. Dit zal ervoor zorgen dat het pad onmiddellijk juist staat. Individueel uploaden van files zal echter voor een niet correcte werking van de website zorgen.*