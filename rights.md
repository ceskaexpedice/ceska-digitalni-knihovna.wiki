#ČDK řešení přístupových práv

Server ČDK slouží pouze jako agregátor metadat a náhledů, vlastní data jsou uložena na zdrojových instancích K5 a jsou 
(při přístupu na titul v ČDK) získávána přímo ze zdrojové instance.  Rozhodnutí o tom, zda ten konkrétní titul je dostupný, záleží tedy převsím na ní. 

Realizace spočívá v implementaci vlastní [dodatečné podmínky](https://github.com/ceskaexpedice/kramerius/wiki/Prava#user-content-dodatečná-podmínka-a-parametry-podmínky) 
podobné striktnímu filtru. Snaží se získat chráněný obsah ze zdrojové instance K5 a na základě vráceného HTTP kódu rozhoduje ostrým stavem ANO, NE. 




