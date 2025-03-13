
## Realizace deploymentu ČDK

Nasazení systému ČDK je postaveno na Kubernetes architektuře, která umožňuje efektivní škálování, vysokou dostupnost a distribuci zátěže mezi geograficky oddělenými lokalitami. Relaizace bude nad jedním Kubernetes clusterem, deployment schém je vidět na následujícím obrázku: 

```mermaid
graph TD;
    %% Kubernetes Cluster obsahující SolrCloud, DB, Proxy a CDK pody
    subgraph "Kubernetes Cluster"
        subgraph "Worker Nodes (MZK)"
            CDK1["Kramerius/CDK (3 pody)"]
        end

        subgraph "Worker Nodes (NKP)"
            CDK2["Kramerius/CDK (3 pody)"]
        end

        Solr["SolrCloud (5 shardů, 3 repliky)"]
        DB["Databáze"]
        PROXY["🔒 Proxy - Chráněný kanál"]


        %% Proxy směruje data do CDK serverů
        PROXY --> CDK1
        PROXY --> CDK2

        %% Spojení CDK s databází a SolrCloud
       CDK1 -->|Indexace a dotazy| Solr
       CDK2 -->|Indexace a dotazy| Solr
       CDK1 -->|Provozní data| DB
       CDK2 -->|Provozní data| DB


    end

    %% Zdrojové knihovny mimo Kubernetes Cluster
    subgraph "Zdrojové knihovny"
        KNAV["KNAV"]
        NDK["NDK"]
        CBVK["CBVK"]
        SVKHK["SVKHK"]
    end


    %% Zdrojové knihovny se připojují na Proxy
    KNAV --> |Bezpečný přenos| PROXY
    NDK --> |Bezpečný přenos| PROXY
    CBVK --> |Bezpečný přenos| PROXY
    SVKHK --> |Bezpečný přenos| PROXY

```
## Architektura

Nasazení zahrnuje:

- **Dvě geografické lokace**:  
  - **MZK** (Moravská zemská knihovna)  
  - **NKP** (Národní knihovna České republiky)  
- **SolrCloud** (5 shardů, 3 repliky) pro rychlou indexaci a vyhledávání  
- **Databázovou vrstvu** pro ukládání metadat  
- **Chráněný kanál (Proxy)** pro bezpečný přenos dat mezi zdrojovými knihovnami a clusterem  
- **ČDK aplikaci běžící v podech Kubernetes**  

---
Klíčové vlastnosti systému
Mirroring
Je důležité aby data byla uchovávána na dvou geografických instancích, primární instance bude MZK, sekundární bude zrcadlena do úložiště v NKP.  Data by měla být identická a mirroring by měl plnit následující funkce: 
- Zamezení ztráty dat 
- Automatické přebírání provozu v případě výpadku primární instance
- Zajištění vysoké dostupnosti služby
Data jsou neustále synchronizována mezi oběma instancemi.

Load balancing
Dalším klíčovým prvkem projektu je load balancing. Jedná se o techniku, která rozkládá provoz mezi primární a sekundární instancí digitální knihovny tak, aby byla optimalizována zátěž na jednotlivé servery. Tímto způsobem lze dosáhnout většího výkonu a rychlosti odezvy digitální knihovny pro koncové uživatele, a to i v případě, že jedna z instancí je přetížená nebo mimo provoz. Load balancing také pomáhá minimalizovat riziko výpadků dostupnosti z důvodu nadměrné zátěže.

Vysoká dostupnost
Důležitým faktorem systému je vysoká dostupnost. Mělo by být zajištěno, že samotné služby poskytující obsah ČDK poběží v několika instancích a v případě pádu jedné budou ostatní schopny přebrat požadavky uživatelů. 
