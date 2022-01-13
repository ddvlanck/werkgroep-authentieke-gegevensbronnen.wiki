# Een document, link of contactpersoon toevoegen aan een bestaande bron

## Toevoegen (of updaten) van een contactpersoon

Ga naar het configuratiebestand van de bron waarvan je de contactpersoon wil toevoegen of updaten. Na aanpassen van het configuratiebestand moet onderaan op de groene knop 'Commit changes' geklikt worden om de wijzigingen op te slaan.
<table>
<tr>
<th> Geen contactpersonen </th>
<th> Eén contactpersoon</th>
<th> Meerdere contactpersonen </th>
</tr>
<tr>
<td>

```json
"contactpersoon" : []
```

</td>
<td>

```json
"contactpersoon": [
   {
      "naam" : "John Doe",
      "email" : "johndoe@example.com"
   }
]
```

</td>
<td>

```json
"contactpersoon": [
   {
      "naam" : "John Doe",
      "email" : "johndoe@example.com"
   },
   {
      "naam" : "Jane Doe",
      "email" : "janedoe@example.com"
   }
]
```

</td>
</tr>
</table>

## Toevoegen van een link

Ga naar het configuratiebestand van de bron waarvan je links wil toevoegen of updaten. Na aanpassen van het configuratiebestand moet onderaan op de groene knop 'Commit changes' geklikt worden om de wijzigingen op te slaan.
<table>
<tr>
<th> Geen links</th>
<th> Eén link</th>
<th> Meerdere links</th>
</tr>
<tr>
<td>

```json
"links" : []
```

</td>
<td>

```json
"links": [
   {
      "naam" : "Google",
      "url" : "http://google.com"
   }
]
```

</td>
<td>

```json
"links": [
   {
      "naam" : "Google",
      "url" : "http://google.com"
   },
   {
      "naam" : "GitHub",
      "url" : "http://github.com"
   }
]
```

</td>
</tr>
</table>

## Toevoegen van een document

Het toevoegen van een nieuw document aan het register voor authentieke gegevensbronnen bestaat uit **twee** stappen:
1. Uploaden van het document in de directory `documenten` van de corresponderende bron
1. Aanpassen van het configuratiebestand van de bron waaraan de gebruiker een document wil toevoegen (vergeet niet om de wijzigingen op te slaan door onderaan op de groene knop 'Commit changes' te klikken)

Voorbeeld: we wensen een Word-bestand met naam 'testbestand.docx' toe te voegen aan de bron Actie- en Waakgebieden. Hiervoor dienen we het Word-bestand up te loaden in de directory `documenten` van de bron Actie- en Waakgebieden. Vervolgens moeten we het configuratiebestand ook aanpassen om het nieuwe document zichtbaar te maken op de website ↓.
<table>
<tr>
<th> Geen documenten</th>
<th> Nieuwe document toegevoegd</th>
</tr>
<tr>
<td>

```json
"documenten" : []
```

</td>
<td>

```json
"documenten": [
   {
      "weergaveNaam" : "Nieuw document met naam testbestand",
      "documentNaam" : "testbestand.docx"
   }
]
```

</td>

