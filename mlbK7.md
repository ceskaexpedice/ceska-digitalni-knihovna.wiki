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
