Una parte fondamentale della CookieLaw consiste nella gestione del consenso da parte dell'utente. Come sappiamo ci sono alcuni cookie che non possono essere installati senza che prima ci sia stato un esplicito consenso da parte dell'utente. Il testo di legge obbliga anche a gestire il consenso (ovviamente solo per i cookie di profilazione) in maniera specifica, permettendo all'utente di gestire il suo consenso per ogni singolo cookie o quantomeno per ogni famiglia di cookie proveniente dallo stesso servizio (esempio: YouTube). 

Questo articolo illustra tutte le possibilità offerte dal plugin *fdCookieLaw* in merito alla gestione del consenso.

## Callbacks

Il plugin *fdCookieLaw* offre tre diverse funzioni di callback associate alla cookie policy. Grazie alle funzioni di callback è possibile eseguire anche i blocchi preventivi per alcuni servizi ([vedi come](https://github.com/FattiDiCookies/italianPrivacyPolicy/wiki/FDC-Tool---Blocco-Preventivo)).

#### callbackOnAccepted
Questa callback viene lanciata ogni volta che il plugin viene inizializzato, ma solo nel caso in cui la policy sia stata precedentemente accetta. La stessa funzione viene lanciata anche al momento del click su uno dei pulsanti di accettazione della policy.

#### callbackOnNotAccepted 
Questa callback viene lanciata ogni volta che il plugin viene inizializzato, ma solo nel caso in cui la policy NON sia stata precedentemente accetta. Questa funzione NON viene lanciata al momento del click su uno dei pulsanti di rifiuto della policy.

#### callbackOnRejected
Questa funzione viene lanciata solo al momento del click su uno dei pulsanti di rifiuto della policy.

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
    }
});
```
