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

Přiklad standardního nastavení: 

Předpokládejme, že máme definovanou roli `dnnt_users`, která má právo číst dokumenty s licencí `dnnto` a chceme tuto roli propagovat pro uživatele přistupující přes ČdK.  Vytvoříme skupinu pro uživatele 

![image](https://user-images.githubusercontent.com/675753/229025350-b216adac-5f60-43c0-9001-7e7b807be707.png)


Po spuštění by se v logu měly objevovat opakující hlášky o rozpoznaných skupinách: 

```
03-Mar-2023 08:31:39.432 INFO [cz.incad.kramerius.processes.cdk.KeycloakCDKCache-thread] cz.incad.kramerius.processes.cdk.KeycloakCDKCache.setGroups Recognized groups for cdk:[cdk_dnnto, cdk_knav]
```


 
