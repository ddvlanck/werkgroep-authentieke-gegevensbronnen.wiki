# Van GitHub naar het register voor Authentieke Gegevensbronnen

Alle informatie die in de directory `bronnen` staat wordt gebruikt om de website te voeden. Telkens er een nieuwe wijzigingen wordt doorgevoerd op de master branch van deze repository wordt een CI/CD-proces (via CircleCI) getriggerd.

Dit proces start met het identificeren welke bronn(nen) is/zijn aangepast zodat niet telkens alle bronnen en de bijhorende informatie moeten verwerkt worden. Eenmaal deze bronnen zijn geïdentificeerd wordt in het configuratiebestand het veld `documenten` lichtjes aangepast. Dit houdt in dat de absolute URL bepaalt wordt voor elke document en dit ingevuld wordt in het veld `documentNaam`. Op die manier kunnen gebruikers vanop de website 'doorklikken' naar het document.

Vervolgens wordt ook op zoek gegaan naar het document die de beschrijving van de bron bevat en werd geconfigureerd in het configuratiebestand in het veld `beschrijving`. Dit bestand, samen met het configuratiebestand wordt tijdelijk opgeslagen in de CI/CD-omgeving, tot alle gewijzigde bronnen zijn verwerkt.

Daarna doet CircleCI een checkout naar de branch `website` en worden alle tijdelijk opgeslagen bestanden in de CI/CD-omgeving gekopieerd naar de `content` folder op de `website` branch. De nieuwe wijzigingen op deze branch worden nu gepusht zodat ze globaal beschikbaar worden. Ook op de `website` branch is er CI/CD-configuratie. De bovenstaande wijzingen zullen een nieuw CI/CD-proces triggeren, maar nu op de `website` branch.

Dit proces is heel eenvoudig en zal de ganse website opnieuw compileren en vervolgens de *build* pushen naar de Azure Cloud Storage van OSLO. De proxy die OSLO hanteert controleert periodiek of de *build* is gewijzigd. Zo ja, dan worden deze nieuwe build ingeladen en worden de wijzigingen zichtbaar op de website.

![](https://github.com/informatievlaanderen/werkgroep-authentieke-gegevensbronnen/blob/master/images/ci-ci.PNG)
*Overzicht van het CI/CD-proces die nieuwe wijzigingen in de directory *bronnen* detecteert, de nodige bestanden aanpast, kopieert en pusht naar de branch waar de website wordt gebouwd.*