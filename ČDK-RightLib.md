**Česká digitalní knihovna - RightLib**

# ČDK verze 7.0.2-beta1_cdk

Nová verze ČDK vychází principiálně z verze aplikace Kramerius verze 7.0.3, která je postavena na repositáři Akubra. Základní rozdíl mezi stávající verzí (5.4.2_cdk) a nynější je hlavně v tom, že je kladen důraz především data v indexu nad kterým operuje pouze jeden webový klient. Ten při přístupu na konkrétní titul dostává data ze zdrojového krameria a to buď přesměrováním (režim proxy) nebo forwardováním (režim forward).  

## Režim proxy

Při režimu proxy dostává webový klient při přístupu na konkrétní data (náhledy, OCR, obrázky) odpovědi ve formě přesměrování na zdrojový kramerius. V tomto případě vlastně data ani netečou přes instanci ČDK.    

## Režim forward

Pro poskytování licencovaných děl je mezi zdrojovým krameriem a ČDK vytvořen bezpečný kanál, který umožní komunikaci mezi ČDK serverem a zdrojovým krameriem. ČDK posbírá všechny dostupné informace u uživateli a ty pak putují ke zdrojovému krameriu. 

Sbíráné informace důležité pro autorizační rozhodnutí jsou následující: 

### Atributy z federace EDUID

* [cn](https://www.eduid.cz/cs/tech/attributes/cn)
* [eduPersonAffiliation](https://www.eduid.cz/cs/tech/attributes/edupersonaffiliation)
* [eduPersonPrincipalName](https://www.eduid.cz/cs/tech/attributes/edupersonprincipalname)
* [eduPersonScopedAffiliation](https://www.eduid.cz/cs/tech/attributes/edupersonscopedaffiliation)
* [eduPersonTargetedID](https://www.eduid.cz/cs/tech/attributes/edupersontargetedid)
* [eduPersonUniqueId](https://www.eduid.cz/cs/tech/attributes/edupersonuniqueid)
* [givenName](https://www.eduid.cz/cs/tech/attributes/givenname)
* [mail](https://www.eduid.cz/cs/tech/attributes/mail)
* [schacHomeOrganization](https://www.eduid.cz/cs/tech/attributes/schachomeorganization)
* [sn](https://www.eduid.cz/cs/tech/attributes/sn)
* [unstructuredName](https://www.eduid.cz/cs/tech/attributes/unstructuredname)

Z informací dostupných v rámci runtime posílá jádro ČDK ke zdrojovému krameriu ještě IP adresu.  Všechny tyto informace se používají ve zdrojovém krameriu pro autorizační rozhodnutí.  U instance **K5** jsou informace používány současně se souborem shibrules.txt viz stránka o [konfiguraci krameria](https://github.com/ceskaexpedice/kramerius/wiki/Shibboleth). 

Pokud je na druhé straně instance verze **K7**, pak autorizace jede pomocí serveru [Keycloak](https://www.keycloak.org/) a uživatel se vytváří při 
přístupu na chráněný zdroj a zařadí se do jedné ze skupin definovaných keycloakem. Skupiny pak slouží jako "nositelky" rolí a "atributů", které uživatel přistupující do krameria automaticky zdědí. 

Poznámka: U přístupu ke chráněným dokumentům byl ctěn principy:  

1. Administrátor má vždy kontrolu nad obsahem zdrojového krameria
2. Administrátor využívá standardní prostředky platné pro danou instanci. (shibrules u K5, Keycloak u verze K7)

## Sklízení dat 

Sklízení dat probíhá pouze sklízením indexu a obohacováním dat, potřebých pouze pro jádro ČDK.  Jedná se především o následující: 

* `cdk.sources` - seznam všech knihoven, kde je dílo dostupné. Slouží jako informace pro klienta, aby mohl rozhdonout ze které knihovny bude informace podávat. 

* `cdk.leader` - Knihovna která je u daného díla určena jako hlavní. 
* `cdk.licenses` - Slouží pouze pro licencovaná díla a uchovává se zde původce licence.  

Jednotlivé sklízecí procesy jsou realizovány jako ["joby"](https://kubernetes.io/docs/concepts/workloads/controllers/job/) a ["cronjoby"](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)  pod systémem Kubernetes.  

Poznámka: V rámci vývojových schůzek probíhaly debaty ohledně algoritmu určení hlavní knihovny pro konkrétní titul. To vyústilo v následující [dokument](https://docs.google.com/document/d/19zOWeQ0XPSI086Imr1P7D9uwlTiMeQK11r8GZniWTM8/edit?usp=sharing). 

### Příklad definování sklízení jednotlivé knihovny

Sklízí se ve dvou fázích, první je iniciální sklizeň, kdy se zkopíruje celý obsah zdrojového indexu. Toto se řeší jobem v Kubernetes.  Příklad takového jobu pro K5 může vypadat následovně: 

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: cdkprocess-<acronym_dl>
spec:
  template:
    metadata:
      name: cdkprocess-pod-<acronym_dl>
    spec:
      containers:
      - name: cdkprocesses-<acronhym_mlp>
        image: docker.io/pavelstastny/cdkprocesses:7.2.2
        env:
          # Akronym digitalni knihovny, propaguje se do indexu, musi korensopdovat se zkratkou v registru krameriu
          - name: ITERATION_DL
            value: "acronym"
          # Adresa zdrojoveho krameria
          - name: ITERATION_URL
            value: "https://kramerius.<acronym_dl>.cz/search/api/v4.6/cdk/solr"
          # Cilova adresa solr cloudu
          - name: DESTINATION_URL
            value: "destination_url"
          # Konfigurace. Popisny soubor ktery definuje parametry sklizeni (pocet vlaken, manipulaci s poli pri sklizni atd..)
          - name: CONFIG_SOURCE
            value: "/cz/incad/kramerius/services/workers/replicate/configurations/default_k5.xml"
          # Uzivatel pripojujici se na endpoint krameria
          - name: ITERATION_USER
            value: "iteration_user"
          # Heslo por uzivtele
          - name: ITERATION_PASS
            value: "iternat_pass"

        imagePullPolicy: Always
      restartPolicy: Never

```

A pro K7:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: cdkprocess-<acronym_dl>
spec:
  template:
    metadata:
      name: cdkprocess-pod-<acronym_dl>
    spec:
      containers:
      - name: cdkprocesses-<acronhym_mlp>
        image: docker.io/pavelstastny/cdkprocesses:7.2.2
        env:
          # Akronym digitalni knihovny, propaguje se do indexu, musi korensopdovat se zkratkou v registru krameriu
          - name: ITERATION_DL
            value: "acronym"
          # Adresa zdrojoveho krameria
          - name: ITERATION_URL
            value: "https://kramerius.<acronym_dl>.cz/search/api/v4.6/cdk/solr"
          # Cilova adresa solr cloudu
          - name: DESTINATION_URL
            value: "destination_url"
          # Konfigurace. Popisny soubor ktery definuje parametry sklizeni (pocet vlaken, manipulaci s poli pri sklizni atd..)
          - name: CONFIG_SOURCE
            value: "/cz/incad/kramerius/services/workers/replicate/configurations/default_k7.xml"
          # Uzivatel pripojujici se na endpoint krameria
          - name: ITERATION_USER
            value: "iteration_user"
          # Heslo por uzivtele
          - name: ITERATION_PASS
            value: "iternat_pass"

        imagePullPolicy: Always
      restartPolicy: Never

```

#### Přírustky

Poté je potřeba nastavit inkrementální přírustky. Ty se definují jako Kubernetes cronjoby: 

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: <acronym_dl>_update
spec:
  schedule: "0 0 * * *"
  jobTemplate:
    spec:
      template:
        spec:
          containers:
    spec:
      containers:
      - name: cdkprocesses-<acronhym_dl>
        image: docker.io/pavelstastny/cdkprocesses:7.2.2
        env:
          # Akronym digitalni knihovny, propaguje se do indexu, musi korensopdovat se zkratkou v registru krameriu
          - name: ITERATION_DL
            value: "acronym"
          # Adresa zdrojoveho krameria
          - name: ITERATION_URL
            value: "https://kramerius.<acronym_dl>.cz/search/api/v4.6/cdk/solr"
          # Cilova adresa solr cloudu
          - name: DESTINATION_URL
            value: "destination_url"
          # Konfigurace  pro updates; Pro K7 pouzijte /cz/incad/kramerius/services/workers/periodicupdates/configurations/defult_k7-update.xml
          - name: CONFIG_SOURCE
            value: "/cz/incad/kramerius/services/workers/periodicupdates/configurations/defult_k5-update.xml"
          # Uzivatel pripojujici se na endpoint krameria
          - name: ITERATION_USER
            value: "iteration_user"
          # Heslo por uzivtele
          - name: ITERATION_PASS
            value: "iternat_pass"
          # Timestamp url pro ukladani casu spousteni inkrementalniho prirustku
          - name: TIMESTAMP_URL
            value: "https://api.ceskadigitalniknihovna.cz/search/api/admin/v7.0/connected"

        imagePullPolicy: Always
        restartPolicy: Never          

```


## Náležitosti nutné pro zapojení do ČDK 

### Verze
Pro zapojení do systému ČDK je požadována minimální vezrze zdrojové instance verze **`5.7.2`**. Doporučená verze je **`5.8.3`** nebo **`7.0.14`**

### Registr kramériů
Zdrojový kramerius musí být registrován v registru kramériů. V ČDK pak figuruje pod zkratkou přiřazenou registrem. 

### Vytvoření uživatele

Zdrojový kramerius musí mít vytvořeného uživatele s rolí, která má povolenou akci `EXPORT_CDK_REPLICATIONS`. 



## Spojení s registrem krameriů

ČDK je závislá na datech ze zdrojových krameriů. Z toho důvodu je nutno monitorovat stav jednotlivých instancí, případně je deaktivovat.  Informace o dostupnosti je získávána z portálu [https://registr.digitalniknihovna.cz/](https://registr.digitalniknihovna.cz/)

Pokud je instance vyhodnocena jako nedostupná, je dočasně vyřazena z ČDK.  

## Rošíření API 

ČDK podporuje stejné klientské API popsané [zde](https://github.com/ceskaexpedice/kramerius/wiki/API-v7#client-api).  U ČDK je možno ještě využít endpointy prefixované danou knihovnou tedy. 

Volání podá informace o titulu vztažené k hlavní digitální knihovně uvedené v indexu v poli `cdk.leader`

`GET /api/client/v7.0/items/{pid}/info `

Pokud je to pro konrétní knihovnu, pak to vypadá následonvě: 

`GET /api/client/v7.0/items/{lib}/{pid}/info `

Příklady volání: 

1. `GET https://cdk-client-devel.k7-test.mzk.cz/search/api/client/v7.0/items/uuid:075f1320-d6ee-11e5-9ce1-005056827e51/info`
2. `GET https://cdk-client-devel.k7-test.mzk.cz/search/api/client/v7.0/items/mzk/uuid:075f1320-d6ee-11e5-9ce1-005056827e51/info`
3. `GET https://cdk-client-devel.k7-test.mzk.cz/search/api/client/v7.0/items/knav/uuid:075f1320-d6ee-11e5-9ce1-005056827e51/info`

Podobě obohaceny info endpointy: 
info:
 * `GET /api/client/v7.0/items/{pid}/info`
 * `GET /api/client/v7.0/items/{lib}/{pid}/info`
 * `GET /api/client/v7.0/items/{pid}/info/data`
 * `GET /api/client/v7.0/items/{lib}/{pid}/info/data`
 * `GET /api/client/v7.0/items/{pid}/info/structure`
 * `GET /api/client/v7.0/items/{lib}/{pid}/info/structure`
 * `GET /api/client/v7.0/items/{pid}/info/image`
 * `GET /api/client/v7.0/items/{lib}/{pid}/info/image`
 * `GET /api/client/v7.0/items/{pid}/info/providedByLicenses`
 * `GET /api/client/v7.0/items/{lib}/{pid}/info/providedByLicenses`  - poznámka: Endponit funguje jenom pokud je zdrojová knihovna nastavena v režimu **forward**

metadata:

 * `HEAD/GET /api/client/v7.0/items/{pid}/ocr/text`
 * `HEAD/GET /api/client/v7.0/items/{lib}/{pid}/ocr/text`
 * `HEAD/GET /api/client/v7.0/items/{pid}/ocr/alto`
 * `HEAD/GET /api/client/v7.0/items/{lib}/{pid}/ocr/alto`

obrázky:
 * `HEAD/GET /api/client/v7.0/items/{pid}/image`
 * `HEAD/GET /api/client/v7.0/items{lib}/{pid}/image`
 * `GET /api/client/v7.0/items/{pid}/image/thumb`
 * `GET /api/client/v7.0/items{lib}/{pid}/image/thumb`
 * `GET /api/client/v7.0/items/{pid}/image/preview`
 * `GET /api/client/v7.0/items/{lib}/{pid}/image/preview`


## Architektura 




