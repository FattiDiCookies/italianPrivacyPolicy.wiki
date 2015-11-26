FDC CookieLaw Tool non è pensato per eseguire dei blocchi preventivi automatici.<br>
In alternativa è possibile provvedere manualmente al blocco, avvalendosi dell'opzione **callbackOnAccepted** per lanciare una funzione (attraverso la quale eseguire tutto il codice javascript che rilascia cookie) soltanto se effettivamente la cookie policy è stata accettata dall'utente.

```javascript
$(document).on('ready',function() {
    $('body').fdCookieLaw({
        callbackOnAccepted: function() {
            alert('callbackOnAccepted: Cookie Policy Accepted!');
        }
    });
}); 
```

### Rifiuto del consenso
Come prescrive la legge, è necessario gestire anche il rifiuto del consenso con la conseguente necessità di disabilitare, al momento del click di rifiuto, ogni servizio che rilascia cookie, nonché cancellare i cookie già rilasciati. Per questa ragione, è stato inserito nell'informativa estesa, un pulsante di rifiuto, visibile solo dopo aver accettato la policy. Al click su questo pulsante viene eseguita una funzione di callback che è possibile utilizzare per le operazioni descritte.

La funzione di callback al rifiuto può essere gestita con l'opzione **callbackOnRejected** del plugin, come mostrato nell'esempio di seguito:

```javascript
$(document).on('ready',function() {
    $('body').fdCookieLaw({
        callbackOnRejected: function() {
            alert('callbackOnRejected: Cookie Policy Rejected!');
        }
    });
}); 
```