## Zabezpečená komunikace/chráněný kanál

Poskytování chráněného obsahu mezi ČDK a jednotlivými instancemi krameria je zabezpečeno tzv. chráněným kanálem. Jedná se endpoint povolený na straně zdrojové instance, který je dostupný pouze pomocí klientského certifikátu.  Vytvoření chráněného kanálu je pro K5 i K7 stejné. Pro K5 je vyžadována verze **`5.8.3`** a vyšší.  Zde je stručný popis vytvoření (návod platí pro distribuci `Debian GNU/Linux`): 
 
Poznámka: doménu `domena.nekde.cz` nahradit doménou, pod kterou běží/poběží instance Krameria s příslušným endpointem.

### Vytvoření certifikátů

**1. Příprava adresářové struktury:**
```
root@stroj:~# mkdir -p /usr/local/etc/ssl/{private,certs}/

root@stroj:~# chown -R 0.0 /usr/local/etc/ssl

root@stroj:~# chown -R 0.ssl-cert /usr/local/etc/ssl/private

root@stroj:~# chmod 750 /usr/local/etc/ssl/private
```

**2. Vytvoření lokální certifikační autority (dále jen CA), která bude pak použita pro podepsání certifikátů pro server a ČDK harvester:**

`root@stroj:~# pwgen`

příkaz vygeneruje množinu hesel, jedno vybrat, uložit (pro budoucí využití) do:
```
root@stroj:~# vim /usr/local/etc/ssl/kramerius-ca.cred <- uložit heslo

root@stroj:~# chmod 600 /usr/local/etc/ssl/kramerius-ca.cred

root@stroj:~# chown 0.0 /usr/local/etc/ssl/kramerius-ca.cred
```
použít vybrané heslo:

`root@stroj:~# openssl genrsa -des3 -out /usr/local/etc/ssl/private/kramerius-ca.key 2048`

datum expirace nastavit dlouhé (zde 20 let - 7300 dní):
```
root@stroj:~# openssl req -x509 -new -nodes -key /usr/local/etc/ssl/private/kramerius-ca.key -sha256 -days 7300 -out /usr/local/etc/ssl/certs/kramerius-ca.crt
```

**3. Vytvoření certifikátu pro endpoint na straně lokální instance Krameria, která bude zapojena do ČDK:**
```
root@stroj:~# openssl genrsa -out /usr/local/etc/ssl/private/cdk-auth.domena.nekde.cz.key 2048

root@stroj:~# openssl req -new -key /usr/local/etc/ssl/private/cdk-auth.domena.nekde.cz.key -out /usr/local/etc/ssl/certs/cdk-auth.domena.nekde.cz.csr -addext "subjectAltName = DNS:cdk-auth.domena.nekde.cz"
```
Při vytváření certifkátu je třeba vyplnit všechny atributy certifikátu: 

```
Country Name (2 letter code) [AU]: ...
State or Province Name (full name) [Some-State]: ...
Locality Name (eg, city) []: ...
```
Je možno rovněž zadat heslo ke klíči. Doporučujeme nechat prázdné: 
```
A challenge password []:
```

do konfiguračního souboru:

`root@stroj~:# vim /usr/local/etc/ssl/cdk-auth.domena.nekde.cz.ext`

uložit obsah:
```
authorityKeyIdentifier=keyid,issuer
basicConstraints=CA:FALSE
keyUsage = digitalSignature, nonRepudiation, keyEncipherment, dataEncipherment
subjectAltName = @alt_names

[alt_names]
DNS.1 = cdk-auth.domena.nekde.cz

```
a dále vytvořit samotný certifikát. Dopručená expirace certifkátu je 15 let:
```
root@stroj:~# openssl x509 -req -in /usr/local/etc/ssl/certs/cdk-auth.domena.nekde.cz.csr -CA /usr/local/etc/ssl/certs/kramerius-ca.crt -CAkey /usr/local/etc/ssl/private/kramerius-ca.key -CAcreateserial -out /usr/local/etc/ssl/certs/cdk-auth.domena.nekde.cz.crt -days 5475 -sha256 -extfile /usr/local/etc/ssl/cdk-auth.domena.nekde.cz.ext
```



**4. Vytvoření certifikátu pro ČDK harvester:**
```
root@stroj:~# openssl genrsa -out /usr/local/etc/ssl/private/ceskadigitalniknihovna.cz.key 2048

root@stroj:~# openssl req -new -sha256 -key /usr/local/etc/ssl/private/ceskadigitalniknihovna.cz.key -out /usr/local/etc/ssl/certs/ceskadigitalniknihovna.cz.csr -addext "subjectAltName = DNS:czechdigitallibrary.cz"
```

Opět je třeba vyplnit atributy certifkátu (Country Name, Locality Name, Organization Unit, atd..), doporučujeme zde minimálně vyplnit vlastnost 
common name následovně: 

```
Common Name (e.g. server FQDN or YOUR name) []:ceskadigitalniknihovna.cz
```

Opět možno rovněž zadat heslo ke klíči. Doporučujeme nechat prázdné: 
```
A challenge password []:
```

do konfiguračního souboru:

`root@stroj:~# vim /usr/local/etc/ssl/ceskadigitalniknihovna.cz.ext`

uložit obsah:

```
subjectAltName = @alt_names

[alt_names]
DNS.1 = czechdigitallibrary.cz

```
a dále použít (expirace 15 let):
```
root@stroj:~# openssl x509 -req -in /usr/local/etc/ssl/certs/ceskadigitalniknihovna.cz.csr -CA /usr/local/etc/ssl/certs/kramerius-ca.crt -CAkey /usr/local/etc/ssl/private/kramerius-ca.key -CAcreateserial -out /usr/local/etc/ssl/certs/ceskadigitalniknihovna.cz.crt -days 5475 -sha256 -extfile /usr/local/etc/ssl/ceskadigitalniknihovna.cz.ext
```

### Předání certifikátů a klíčů pověřené osobě

Privátní klíč a certifikát klienta, vytvořené v předchozím bodu předat bezpečným způsobem správci ČDK (kontakty podchycené v příslušné smlouvě). **Spolu s tím předejte i adresu, na které byl chráněný kanál zřízen.**

Certifikáty je možno poslat ve formátu zašifrovaného zipu s následující strukturou: 

![image](https://user-images.githubusercontent.com/675753/233322210-c5b380db-d6dd-4cd0-ae83-3023b1dd305a.png)

 
Heslo k zipu pak je možno poslat samosatně, například formou SMS pověřené osobě. 

### Konfigurace serveru apache

Fragmenty konfigurace pro Apache webserver (u proxy modulu případně upravit číslo portu na kterém na backendu poslouchá Tomcat s jádrem Krameria - zde 8080, případně i IP adresu)

#### Kramerius 5 

 ```
<IfModule mod_ssl.c>

    <VirtualHost *:443>

        ServerAdmin webmaster@domena.nekde.cz
        ServerName cdk-auth.domena.nekde.cz

        HostnameLookups On
        ServerSignature Off

        SSLEngine On
        SSLUseStapling Off
        SSLVerifyClient require
        SSLVerifyDepth 10

        SSLCertificateFile /usr/local/etc/ssl/certs/cdk-auth.domena.nekde.cz.crt
        SSLCertificateKeyFile /usr/local/etc/ssl/private/cdk-auth.domena.nekde.cz.key
        SSLCACertificateFile /usr/local/etc/ssl/certs/kramerius-ca.crt

        DocumentRoot "/var/www/cdk-auth.domena.nekde.cz"

        <Directory "/var/www/cdk-auth.domena.nekde.cz/">
            Options -Indexes +FollowSymLinks +MultiViews
            SSLOptions +StdEnvVars
            AllowOverride None
            <RequireAll>
                <RequireAny>
                    Require expr %{SSL_CLIENT_S_DN_CN} == "ceskadigitalniknihovna.cz"
                    Require expr %{SSL_CLIENT_S_DN_CN} == "czechdigitallibrary.cz"
                </RequireAny>
            </RequireAll>
        </Directory>

        ErrorLog ${APACHE_LOG_DIR}/cdk-auth.domena.nekde.cz-error.log

        # Possible values include: debug, info, notice, warn, error, crit,
        # alert, emerg.
        LogLevel warn

        CustomLog ${APACHE_LOG_DIR}/cdk-auth.domena.nekde.cz-access.log combined

        # pro debug ucely logovat obsah autorizacniho tokenu z CDK
        LogFormat "%h -> %t -> \"Status: %>s\" -> \"CDK_TOKEN_PARAMETERS: %{CDK_TOKEN_PARAMETERS}i\"" cdk-auth-audit

        CustomLog ${APACHE_LOG_DIR}/cdk-auth.domena.nekde.cz-audit.log cdk-auth-audit

        <IfModule mod_proxy.c>
            ProxyIOBufferSize 65536
        </IfModule>

        <LocationMatch "^/search/api/v5.0/cdk/forward/(.*)$">
            SSLOptions +StdEnvVars
            <RequireAll>
                <RequireAny>
                    Require expr %{SSL_CLIENT_S_DN_CN} == "ceskadigitalniknihovna.cz"
                    Require expr %{SSL_CLIENT_S_DN_CN} == "czechdigitallibrary.cz"
                </RequireAny>
            </RequireAll>
            <IfModule mod_proxy_http.c>
                ProxyPreserveHost On

                # Nastaveni pro K5

                ProxyPass "http://localhost:8080/search/api/v5.0/cdk/forward/$1" retry=5
                ProxyPassReverse "http://localhost:8080/search/api/v5.0/cdk/forward/$1"

            </IfModule>
        </LocationMatch>

        <IfModule mod_rewrite.c>
            RewriteEngine On
            RewriteRule "^/search/api/v5.0/cdk/forward$" "https://%{HTTP_HOST}/search/api/v5.0/cdk/forward/" [R=301,L]
        </IfModule>

    </VirtualHost>

</IfModule>
```


#### Kramerius 7
 ```
<IfModule mod_ssl.c>

    <VirtualHost *:443>

        ServerAdmin webmaster@domena.nekde.cz
        ServerName cdk-auth.domena.nekde.cz

        HostnameLookups On
        ServerSignature Off

        SSLEngine On
        SSLUseStapling Off
        SSLVerifyClient require
        SSLVerifyDepth 10

        SSLCertificateFile /usr/local/etc/ssl/certs/cdk-auth.domena.nekde.cz.crt
        SSLCertificateKeyFile /usr/local/etc/ssl/private/cdk-auth.domena.nekde.cz.key
        SSLCACertificateFile /usr/local/etc/ssl/certs/kramerius-ca.crt

        DocumentRoot "/var/www/cdk-auth.domena.nekde.cz"

        <Directory "/var/www/cdk-auth.domena.nekde.cz/">
            Options -Indexes +FollowSymLinks +MultiViews
            SSLOptions +StdEnvVars
            AllowOverride None
            <RequireAll>
                <RequireAny>
                    Require expr %{SSL_CLIENT_S_DN_CN} == "ceskadigitalniknihovna.cz"
                    Require expr %{SSL_CLIENT_S_DN_CN} == "czechdigitallibrary.cz"
                </RequireAny>
            </RequireAll>
        </Directory>

        ErrorLog ${APACHE_LOG_DIR}/cdk-auth.domena.nekde.cz-error.log

        # Possible values include: debug, info, notice, warn, error, crit,
        # alert, emerg.
        LogLevel warn

        CustomLog ${APACHE_LOG_DIR}/cdk-auth.domena.nekde.cz-access.log combined

        # pro debug ucely logovat obsah autorizacniho tokenu z CDK
        LogFormat "%h -> %t -> \"Status: %>s\" -> \"CDK_TOKEN_PARAMETERS: %{CDK_TOKEN_PARAMETERS}i\"" cdk-auth-audit

        CustomLog ${APACHE_LOG_DIR}/cdk-auth.domena.nekde.cz-audit.log cdk-auth-audit

        <IfModule mod_proxy.c>
            ProxyIOBufferSize 65536
        </IfModule>



        # Nastaveni pro Kramerius 7
        <LocationMatch "^/search/api/cdk/v7.0/forward/(.*)$">
            SSLOptions +StdEnvVars
            <RequireAll>
                <RequireAny>
                    Require expr %{SSL_CLIENT_S_DN_CN} == "ceskadigitalniknihovna.cz"
                    Require expr %{SSL_CLIENT_S_DN_CN} == "czechdigitallibrary.cz"
                </RequireAny>
            </RequireAll>
            <IfModule mod_proxy_http.c>
                ProxyPreserveHost On

                # Nastaveni pro K7 - port api krameria se muze lisit podle dane instalace
                ProxyPass "http://127.0.0.1:8088/search/api/cdk/v7.0/forward/$1" retry=5
                ProxyPassReverse "http://127.0.0.1:8088/search/api/cdk/v7.0/forward/$1"

            </IfModule>
        </LocationMatch>


        <LocationMatch "^/search/api/client/v7.0/(.*)$">
           SSLOptions +StdEnvVars
           <RequireAll>
               <RequireAny>
                   Require expr %{SSL_CLIENT_S_DN_CN} == "ceskadigitalniknihovna.cz"
                   Require expr %{SSL_CLIENT_S_DN_CN} == "czechdigitallibrary.cz"
               </RequireAny>
           </RequireAll>
           <IfModule mod_proxy_http.c>
               ProxyPreserveHost On

               # Nastaveni pro K7 - port api krameria se muze lisit podle dane instalace
               ProxyPass "http://127.0.0.1:8088/search/api/client/v7.0/$1" retry=5
               ProxyPassReverse "http://127.0.0.1:8088/search/api/client/v7.0/$1"

           </IfModule>
        </LocationMatch>


        # Pro K7  
        <IfModule mod_rewrite.c>
            RewriteEngine On
            RewriteRule "^/search/api/cdk/v7.0/forward$" "https://%{HTTP_HOST}/search/api/cdk/v7.0/forward/" [R=301,L]
        </IfModule>


    </VirtualHost>

</IfModule>
```

### Konfigurační změny na straně jádra

#### Společné pro K5 i K7
Povolit autorizační endpoint jádra
 * V adresáři ~/.kramerius4/configuration.properties povolit konfigurační proměnnou:
```
cdk.secured.channel=true
```  

#### Dodatečná editace web.xml u K5

 * U instance K5 je ještě navíc nutno odkomentovat v konfiguračním souboru web.xml:

`kramerius@stroj:~$ vim $CATALINA_BASE/webapps/search/WEB-INF/web.xml`

![web xml-00](https://user-images.githubusercontent.com/8750622/223075879-57888136-4e8e-45b3-9c10-883e7125015e.png)


### Zakázání proxy pro standardní API

Zákázat komunikaci přes API `/search/api/v5.0/cdk/forward/*` ze standardního prostředí. Konfigurace pro server Apache může být konfigurace následující:

#### Pro K5
`ProxyPass /search/api/v5.0/cdk/forward/* !`

#### Pro K7
`ProxyPass /search/api/cdk/v7.0/forward/* !`


Restart instance Krameria a testování.


### Testování funčnosti kanálu

Pro otestování je možno použít příkaz curl a vygenerované certifikáty. 

#### Příklad dotazu pro K5
```
curl --cert /usr/local/etc/ssl/certs/ceskadigitalniknihovna.cz.crt --key /usr/local/etc/ssl/private/ceskadigitalniknihovna.cz.key --cacert /usr/local/etc/ssl/certs/cdk-auth.domena.nekde.cz.crt  https://cdk-auth.domena.nekde.cz/search/api/v5.0/cdk/forward/user
```

#### Příklad dotazu pro K7
```
curl --cert /usr/local/etc/ssl/certs/ceskadigitalniknihovna.cz.crt --key /usr/local/etc/ssl/private/ceskadigitalniknihovna.cz.key --cacert /usr/local/etc/ssl/certs/cdk-auth.domena.nekde.cz.crt  https://cdk-auth.domena.nekde.cz/search/api/cdk/v7.0/forward/user
```

Výsledkem by měl být json objekt, reprezentující uživatele. 
 

#### Přístup přes browser
Jakýkoliv přístup přes browser by měl vyhodit chybu z důvodu neexistence klientského certifikátu.

![image](https://github.com/ceskaexpedice/ceska-digitalni-knihovna/assets/16591052/87ae7b93-c776-43a0-a026-feefa94024ac)


#### Docker compose

Pro zprovoznění stačí nastavit nastavit systémovou proměnnou CDK_HOSTNAME, vytvořit prázdné adresáře a vytvářené konfigurace a certifikáty a spustit. Bližší popis je vidět [zde](https://github.com/ceskaexpedice/kramerius-docker-compose/blob/main/README.md#spu%C5%A1t%C4%9Bn%C3%AD-image-pro-chr%C3%A1n%C4%9Bn%C3%BD-kan%C3%A1l)
 


