Una parte fondamentale della CookieLaw consiste nella gestione del consenso da parte dell'utente. Come sappiamo ci sono alcuni cookie che non possono essere installati senza che prima ci sia stato un esplicito consenso da parte dell'utente. Il testo di legge obbliga anche a gestire il consenso (ovviamente solo per i cookie di profilazione) in maniera specifica, permettendo all'utente di gestire il suo consenso per ogni singolo cookie o quantomeno per ogni famiglia di cookie proveniente dallo stesso servizio (esempio: YouTube). 

Questo articolo illustra tutte le possibilità offerte dal plugin *fdCookieLaw* in merito alla gestione del consenso.

## Come funziona

Per gestire al meglio le scelte dell'utente in merito all'installazione sul suo dispositivo di cookie di profilazione, questo plugin utilizza (ironia della sorte) due cookie di tipo tecnico: **fdCookieLaw** e **fdCookieLaw_services**. <br>
Il primo cookie **fdCookieLaw** gestisce il consenso globale, mentre il secondo **fdCookieLaw_services** contiene un elenco (array) dei nomi corrispondendi ai servizi abilitati e per i quali l'utente ha concesso il permesso all'uso dei relativi cookie di profilazione. 

Al momento del primo avvio (prima volta che un utente attera su una pagina in cui è presente jquery.fdCookieLaw.js) il plugin noterà che nessuno dei due cookie è presente nel browser dell'utente, cosa che verrà ovviamente interpretata come "assenza totale di consenso" e di conseguenza mostrerà il banner di informativa breve e, nella pagina della cookie policy generata dal plugin, saranno mostrati (per ogni servizio attivo) dei pulsanti di abilitazione/disabilitazione del singolo servizio. Nel caso di assenza di consenso, il plugin imposterà ogni servizio come NON abilitato. <br>
Assieme al banner, il plugin lancerà una funzione di callback relativa alla mancanza di consenso: *callbackOnNotAccepted()* (vedi sotto). Questa callback può essere usata per operare dei blocchi preventivi all'installazione di cookie di profilazione. 

*jquery.fdCookieLaw.js* prevede però due livelli di accettazione della policy: totale e limitata. L'accettazione totale, corrisponde all'accettazione di tutta la policy, senza alcuna restrizione. Questo livello si ottiene cliccando su uno dei pulsanti di accettazione relativo a tutta la policy (pulsante OK sul banner o pulsante in calce alla cookie policy). Cliccando quindi su uno dei pulsanti di accettazione globale, il plugin imposterà la policy come accettata e lo stesso farà anche per tutti servizi. 

Avendo però il plugin la possibilità di gestire il consenso anche per ogni singolo servizio (pulsanti di abilitazione/disabilitazione del singolo servizio) al momento del click su uno dei pulsanti di accettazione del singolo servizio, il plugin nasconderà immediatamente il banner (se ancora non è stata accettata la policy come totale) e installerà i due cookie tecnici *fdCookieLaw* e *fdCookieLaw_services* assegnando al primo il valore *"accepted"* mentre al secondo darà come valore un array contenente i nomi dei servizi abilitati. Entrambi i cookie avranno la validità di 365 giorni. 


## Callbacks

Il plugin *fdCookieLaw* offre tre diverse funzioni di callback associate alla cookie policy. Grazie alle funzioni di callback è possibile eseguire anche i blocchi preventivi per alcuni servizi ([vedi come](https://github.com/FattiDiCookies/italianPrivacyPolicy/wiki/FDC-Tool---Blocco-Preventivo)).

#### callbackOnAccepted()
Questa callback viene lanciata ogni volta che il plugin viene inizializzato, ma solo nel caso in cui la policy sia stata precedentemente accetta. La stessa funzione viene lanciata anche al momento del click su uno dei pulsanti di accettazione della policy.

#### callbackOnNotAccepted() 
Questa callback viene lanciata ogni volta che il plugin viene inizializzato, ma solo nel caso in cui la policy NON sia stata precedentemente accetta. Questa funzione NON viene lanciata al momento del click su uno dei pulsanti di rifiuto della policy.

#### callbackOnRejected()
Questa funzione viene lanciata solo al momento del click su uno dei pulsanti di rifiuto della policy.

#### callbackOnChoiseChange(data)
Questa funzione (aggiunta dalla versione 1.3.0 del plugin) viene lanciata ogni volta che un utente aggiorna le sue preferenze sui singoli cookie dalla pagina della policy. A questa funzione di callback il plugin restituisce un oggetto con all'interno alcune utili informazioni. Ecco un esempio dell'oggetto:
```javascript
data: {
    action: "remove",
    changed: "youtube",
    allowed_services: [nomeservizio,nomeservizio,ecc...]
}
``` 

## Esempio di uso delle callbacks

```javascript
$('body').fdCookieLaw({
    callbackOnAccepted: function() {
        alert('onAccepted');
    },
    callbackOnNotAccepted: function() {
        alert('onNotAccepted');
    },
    callbackOnRejected: function() {
        alert('onRejected');
    },
    callbackOnChoiseChange: function(data) {
        console.log('choiseChanged -> action: ' + data.action);
        console.log('choiseChanged -> changed: ' + data.changed);
        console.log('choiseChanged -> allowed: ' + data.allowed_services);
    }
});
```

## I cookie per la gestione del consenso
I cookie generati dal plugin (tutti ovviamente di tipo tecnico e quindi esenti dalla Cookie Law) sono un ottimo strumento che può essere utilizzato per qualsiasi funzione personalizzata relativa alla gestione del consenso dell'utente.

I cookie generati dal plugin sono due:<br>
**fdCookieLaw** e **fdCookieLaw_services**

## Controllo del consenso per i singoli servizi

*disponibile dalla versione 1.3.4*

Se si ha la necessità di conoscere lo stato di accettazione di un singolo servizio è disponibile un metodo pubblico **searchService()** in grado di restituire un valore boolean (true/false) e lanciare due diverse funzioni callback a seconda dello stato del servizio.

```javascript
var plugin = $('body').data('plugin_fdCookieLaw'),
    callbackOnTrue = function() {
        console.log('service accpeted');
    },
    callbackOnFalse = function() {
        console.log('service not accpeted');
    };
    
plugin.searchService('google-analytics', callbackOnTrue, callbackOnFalse);

```

## Singoli Cookie

Per la gestione selettiva del consenso, **fdCookieLaw** mette a disposizione dei singoli cookie, ognuno dedicato ad un singolo servizio.<br>
Il nome di questi cookie è formato dal nome globale scelto nel file di configurazione (default *fdCookieLaw*) più un underscore seguito dal nome del servizio (come riportato nel file di configurazione).
ES.: *fdCookieLaw_google-analytics*

Il valore di questi cookie è un boolean *true/false* associato allo stato dell'accettazione del servizio da parte dell'utente.