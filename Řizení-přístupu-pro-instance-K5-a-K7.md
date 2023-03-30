## Řizení přístupu pro K5

Přístup dotazů z K5 je stejný jako standardní přístup na chráněné dokumenty přímo na dané instanci. Chráněným kanálem se předávají všechny atributy získané z instance ČDK a pomocí nich lze řídit přístup přes mapující soubor [shibrules.txt](https://github.com/ceskaexpedice/kramerius/wiki/Shibboleth#mapuj%C3%ADc%C3%AD-soubor)


## Řizení přístupu pro K7

U K7 již neexistuje mapovací soubor, vše se odehrává pomocí serveru Keycloak, který drží informace o uživatelích a rolích.  Je třeba upravit následující

* Konfigurační soubor obohatit o možnost přístupu na keycloak

```
cdk.keycloak.url=<keycloak_url>
cdk.keycloak.adminuser=<admin_user>
cdk.keycloak.adminpass=<admin_user>

```

* V keycloaku vytvořit skupiny, které budou reprezentovat skupiny přistupujících uživatelů 

Každá skupina bude mít sadu atributů a roli. Pomocí atributů se uživatel ze serveru ČDK "ztotožní" s nějakou skupinou a od této skupiny získá asociované role. Ta je důležitá pro rozhodování o přístupu a přidělených licencích uživatele. 

Přiklad: 



 
