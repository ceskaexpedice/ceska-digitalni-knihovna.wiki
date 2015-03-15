#API pro zíkávání dat

Protože se na straně ČDK jedná o standardní instanci K5 s drobnými úpravami, lze použít pro přístup 
k datům stejný koncept, stejné [API](https://github.com/ceskaexpedice/kramerius/wiki/ClientAPIDEV)

Navíc přidává možnost získání informací o zdrojích. 

Příklad použítí:

`GET http://cdk-test.lib.cas.cz/search/api/v5.0/sources`


Výstup: 
```
[
    {
        "pid": "vc:44679769-b5bb-4ac7-ad27-a0c44698c2ea",
        "label": "\"vc:44679769-b5bb-4ac7-ad27-a0c44698c2ea\"",
        "url": "http://krameriusndktest.mzk.cz/search",
        "descs": {
            "en": "National digital library",
            "cs": "Národní digitální knihovna"
        }
    },
    {
        "pid": "vc:f750b424-bda4-4113-849a-5e9dbbfb5846",
        "label": "\"vc:f750b424-bda4-4113-849a-5e9dbbfb5846\"",
        "url": "http://k4.techlib.cz/search",
        "descs": {
            "en": "National technical library",
            "cs": "Národní technícká knihovna"
        }
    },
    {
        "pid": "vc:700a6cc7-1e5c-4487-b111-c425cbc51091",
        "label": "\"vc:700a6cc7-1e5c-4487-b111-c425cbc51091\"",
        "url": "http://kramerius.mzk.cz/search",
        "descs": {
            "en": "Moravian land library",
            "cs": "Moravská zemská knihovna"
        }
    },
    {
        "pid": "vc:c4bb27af-3a51-4ac2-95c7-fd393b489e26",
        "label": "\"vc:c4bb27af-3a51-4ac2-95c7-fd393b489e26\"",
        "url": "http://kramerius.lib.cas.cz/search",
        "descs": {
            "en": "Academy of Sciences Library",
            "cs": "Knihovna Akademie věd ČR"
        }
    }
]
```



Příklady klientských tříd:
- [SourcesClient] (https://github.com/ceskaexpedice/kramerius/blob/cdk/rest/src/main/java/cz/incad/kramerius/rest/api/client/v50/client/SourcesClient.java)

Pro ostatní příklady následujte do sekce [API](https://github.com/ceskaexpedice/kramerius/wiki/ClientAPIDEV) 



