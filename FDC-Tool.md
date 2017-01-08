#FDC CookieLaw Tool
Plugin jQuery per la generazione delle pagine cookie policy e privacy policy, nonché del banner di informativa breve. Al momento questo tool non blocca preventivamente i cookie.

## Documentazione
Documentazione sull'uso del plugin

### Installazione

Il tool richiede l'inclusione del file css, della libreria [jQuery](http://jquery.com) e del plugin **jquery.fdCookieLaw.js**

```html
<link href="fdc-tool/css/fdCookieLaw.css">
<script src="http://code.jquery.com/jquery-1.11.3.min.js"></script>
<script src="fdc-tool/js/jquery.fdCookieLaw.js"></script>
```

#### Bower
&Egrave; possibile scaricare e gestire il pacchetto usando **[Bower](http://bower.io/)**

`$ bower install italian-privacy-policy --save-dev`

***

### Uso del plugin
Il plugin permette di generare:

* Banner di Informativa Breve
* Informativa estesa sull'uso dei cookie
* Privacy Policy

Puoi quindi decidere se intendi mostrare una delle pagine di policy o solo il banner di informativa breve o entrambi.

***

### Cookie: Banner (informativa breve)
Per attivare il banner è sufficiente inizializzare il plugin sull'elemento **body**

```javascript
$('body').fdCookieLaw();
```
Ricordate che se la struttura dei file non corrisponde a quella del pacchetto è necessario indicare al plugin l'ubicazione dei file json di configurazione e documenti:
```javascript
$('body').fdCookieLaw({
    docs: "path/to/docs.complete.json",
    config: "path/to/config.json"
});
```
I testi e la posizione del banner possono essere gestiti dal file di configurazione. <br>
Vedi il paragrafo *"Configurazione"*

***

### Cookie: Informativa Estesa
Per generare l'informativa estesa all'interno di una pagina sarà sufficiente creare un elemento nel markup associandogli una id univoca.

```html
<div id="cookiePolicy"></div>
```

In questo caso il plugin andrà inizializzato sull'elemento creato e con l'opzione *page:"cookie"*

```javascript
$('#cookiePolicy').fdCookieLaw({
    page: "cookie"
});
``` 
Utilizzando il plugin in questo modo verrà comunque attivato anche il banner di informativa breve (a meno che non sia stato disattivato nel file di configurazione o con apposita opzione del plugin).<br>
Le configurazioni per la personalizzazione della pagina a seconda delle esigenze, possono essere gestite dal file di *config.json*<br>
Vedi il paragrafo *"Configurazione"*

***

### Privacy Policy

L'uso del tool per la generazione della privacy policy è lo stesso della cookie policy, con la differenza che l'opzione da utilizzare per l'inizializzazione del plugin è *page:"privacy"*.


```html
<div id="privacyPolicy"></div>
```
```javascript
$('#privacyPolicy').fdCookieLaw({
    page: "privacy"
});
``` 

***

## Configurazione

_**Attenzione**: dalla versione 1.3.0 il file di configurazione è sostanzialmente cambiato. E' stata però mantenuta retro compatibilità con i file delle versioni precedenti. Dalla versione 1.5.0 i file di configurazione precedenti la 1.3.0 saranno considerati come completamente deprecati._

La configurazione del tool è molto semplice e permette una notevole personalizzazione del prodotto a seconda delle esigenze del sito in cui viene utilizzato.
La maggior parte dei parametri viene passata al plugin attraverso un file in formato json.

Avere un solo file di configurazione permette di avere una configurazione separata dal javascript, di non dover passare al plugin la configurazione ogni volta e poterla modificare velocemente per adattarla ad ogni sito.<br>
Alcuni parametri possono essere sovrascritti attraverso le opzioni del plugin, come ad esempio l'attivazione del banner o la sua posizione. Vedi il paragrafo *"Opzioni Plugin"*.

Il file di configurazione è **config.json** v.1.4.5 o superiore (di seguito il contenuto)

```json
{
    "globals": {
        
        "site": {
            "name": "NomeDelSito.com",
            "url": "http://www.nomedelsito.com",
            "email": "info@nomedelsito.com"
        },
        "company": {
            "name":"Carullis inc",
            "address": "Via dalle scatole 00, 0000 Scatolonia (XY)",
            "vatNumber": "XXXXXXXXXXXX",
            "vatLabel": "P.I.:",
            "otherCode-1": "",
            "otherCode-2": "",
            "otherInfo": ""
        },
        "administrator":{
            "name": "Carullo Carulli"
        },
        "dataStorageLocation": "Via dalle scatole X, ZIPCODE Scatolonia (XX)"
        
    },
    
    "cookieBanner": {
        "active": true,
        "position":"bottom",
        "text": {
            "techCookies": true,
            "profCookies": true,
            "embedCode": true,
            "customText": false
        },
        "acceptOnScroll": false,
        "cookieName": "fdCookieLaw",
        "cookieValue": "accepted",
        "cookieValueRejected": "rejected",
        "cookieExpire": 365
    },
    
    "cookiePolicy": {
        "url": "demo_cookiePolicy.html",
        "services": [
            {
                "catName":"stats",
                "catLabel": "Servizi per statistiche",
                "active": true,
                "services": {
                    "google-analytics": true,
                    "shinystat": true,
                    "piwik": true,
                    "hotjar": true
                }
            },
            {
                "catName":"sharing",
                "catLabel": "Condivisione su Social Networks",
                "active": true,
                "services": {
                    "addthis": true,
                    "sharethis": true
                }
            },
            {
                "catName":"embed",
                "catLabel": "Codice Incorporato",
                "active": true,
                "services": {
                    "google-maps": true,
                    "youtube": true,
                    "vimeo": true,
                    "social-networks": true,
                    "facebook-connect": true,
                    "facebook-social-plugins": true
                }
            },
            {
                "catName":"comments",
                "catLabel": "Sistemi per la gestione dei commenti",
                "active": true,
                "services": {
                    "disqus": true,
                    "facebook-comments": true
                }
            },
            {
                "catName":"adv",
                "catLabel": "Sistemi di ADV",
                "active": true,
                "services": {
                    "google-adsense": true,
                    "doubleclick": true,
                    "adform": true,
                    "facebook-pixel": true
                }
            }
    
        ]
    },
    
    "privacyPolicy": {
        "url": "demo_privacyPolicy.html",
        "deviceDataTitle": "Dati relativi al dispositivo dell'utente",
        "deviceDataDesc": "Sono dati raccolti automaticamente dal sistema che riguardano il dispositivo con il quale viene navigato il sito. I dati così raccolti vengono conservati in forma completamente anonima e sono consultabili solo in forma aggreta. In alcuni casi l'indirizzo ip viene anonimizzato sottraendo ad esso le ultime tre cifre.",
        "deviceData": [
            "indirizzo internet protocol (IP)",
            "tipo di browser",
            "dispositivo usato per connettersi al sito",
            "internet service provider (ISP)",
            "data e orario di visita",
            "pagina web di provenienza del visitatore (referral) e di uscita",
            "numero di click"
        ],
        "personalDataTitle": "Dati personali dell'utente",
        "personalDataDesc": "I dati personali dell'utente vengono rilasciati volontariamente, dove espressamente richiesto, e sono conservati secondo le modalità descritte.",
        "personalData": [
            "nome e cognome",
            "data di nascita",
            "sesso",
            "indirizzo di residenza",
            "numero di telefono", 
            "indirizzo e-mail"
        ],
        "purposes": [
            "instaurare una comunicazione richiesta dall’utente al fine di poter godere appieno dei servizi offerti dalla nostra attività",
            "invio di future proposte commerciali legate alla nostra attività",
            "compimento di ricerche di mercato e scopi statistici riguardanti la nostra attività",
            "Invio di Campagne DEM e di Newsletter informative e pubblicitarie del portale"
        ]
        
    }
    
    
}
```

Il file json dovrebbe essere abbastanza intuitivo. Sostanzialmente è diviso in quattro macro-aree:

1. Impostazioni Globali
2. Informativa Breve
3. Informativa Estesa
4. Privacy Policy

## Opzioni Plugin

Il plugin jQuery permette di poter configurare alcune opzioni specifiche per la pagina nella quale viene usato. Queste opzioni sovrascrivono eventuali opzioni identiche presenti nel file di configurazione.

| Parametro  | Tipo | Valori Accettati  | Descrizione  |
|---|---|---|---|
| **config** | *STRING*  | *any string*  | Questo parametro serve a passare la **path del file di configurazione**.<br>La path deve essere relativa al file dove viene utilizzato il plugin  |
| **docs** |  *STRING* | *any string* | Questo parametro serve a passare la **path del file json contenente i testi da utilizzare**.<br>La path deve essere relativa al file dove viene utilizzato il plugin  |
| **page**  | *STRING* | *" " / "cookie" / "privacy"*  | Questo parametro serve ad indicare quale pagina caricare |
| **banner**  | *BOOL* | *true / false*  | Questo parametro serve ad attivare/disattivare il banner |
| **callbackOnAccepted**  | *FUNCTION* | *any function*  | Questo parametro serve a lanciare una funzione di callback solo quando la cookie policy è stata accettata.|
| **callbackOnNotAccepted**  | *FUNCTION* | *any function*  | Questo parametro serve a lanciare una funzione di callback al caricamento della pagina e solo quando la cookie policy NON è stata accettata. Questa funzione non viene lanciata quando l'utente ritira il consenso con il click.|
| **callbackOnRejected**  | *FUNCTION* | *any function*  | Questo parametro serve a lanciare una funzione di callback solo quando il consenso all'uso dei cookie viene ritirato (attraverso click su apposito pulsante) dopo essere stato precedentemente dato.|
| **bootstrap**  | *BOOL* | *true / false*  | Attiva il markup e le funzioni javascript (accordion nella cookie policy) di Bootstrap.|
| **debug**  | *BOOL* | *true / false*  | Questo parametro serve ad attivare/disattivare il debug in console|