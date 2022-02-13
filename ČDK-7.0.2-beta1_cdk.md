# ČDK verze 7.0.2-beta1_cdk

Nová verze ČDK vychází principiálně z verze apliakce Kramerius verze **7.0.0-beta1**, která je postavena na repositáři Akubra.  Základní rozdíl mezi stávající verzí (**5.4.2_cdk**) a nynější je hlavně v tom,  že je kladen důraz především data v indexu a data uložená v repositáři Akubra hrají roli dočasných dat. Mohou být smazána, nastavení pro ČDK je schopno si data na požádání dotáhnout.  Výhodou tohoto přístupu je především v možnosti přenášet pouze data z indexu a plné objekty (foxml) mohou zůstat na zdrojovém krameriu. 


## Instalace 

Instalace vychází z plně Krameria 7.0.0-beta1.  Pro bližší informace je možno navštívit následující [stránku](https://github.com/ceskaexpedice/kramerius/wiki/Kramerius-7-Akubra-instalace-a-konfigurace). 

_Poznámka:  Pro běh na infrastruktuře MZK a NK je prosttředí plně kubernetizováno a pro jednotlivé části kontejnerizovány. Pro vyhledávací a procesní index byl využitý "Solr Cloud"_


## Řešení práv 

Server ČDK slouží pouze jako agregátor metadat a náhledů, vlastní data jsou uložena na zdrojových instancích K5 a jsou  (při přístupu na titul v ČDK) získávána přímo ze zdrojové instance.  Klient pří přístupu na  chráněný objekt je "redirektován" na konkrétní endpoint zdrojového krameria. Viz obrázek

![Prava](cdk/Prava.png)

## Sklízení dat
 
Sklízení dat je rozdělěno do dvou fází. První je sklízení indexu. To využívá nového endpointu vytvořeného v jádře ve verzi 5.7.2. Pokud se ČDK připojuje ke krameriovi verze 7.X, sklízí index tak jak je s tím, že přidává pole které jsou pro ČDK specifické, pokud sklízí verzi krameria 5.7.2 nebo 5.7.3 dochází k transformaci indexu na novější schéma: 

Druhý typ sklízení je sklízení samotného FOXML. K tomu dochází až při přístupu uživatele na konkrétní objekt. 

_Poznámka:  U instancí v5.X se nesklízí se virtuální sbírky a objekty, které jsou dostupné až ve verzi 7.X (konvoulty, nové sbírky, atd...)_
_Poznámka2: Sklízecí procesy jsou realizovány jako samostatné kubernetes joby_


## Nastavení

Pro nastavení je nutno obohatit o autentizaci vůči jednotlivým zdrojů. To je zařízeno konfiguračními proměnými, které jsou tvořeny následujícím způsobem: 

```
# nastaveni pro zdroj vc:44679769-b5bb-4ac7-ad27-a0c44698c2ea 
cdk.collections.sources.cccccccc-eeee-eeee-eeee-c425cbc51091.baseurl=https://xxxxxx/search
cdk.collections.sources.c4bb27af-3a51-4ac2-95c7-fd393b489e26.username=xxxx
cdk.collections.sources.c4bb27af-3a51-4ac2-95c7-fd393b489e26.pswd=yyyy
cdk.collections.sources.c4bb27af-3a51-4ac2-95c7-fd393b489e26.api=v5
```
 

