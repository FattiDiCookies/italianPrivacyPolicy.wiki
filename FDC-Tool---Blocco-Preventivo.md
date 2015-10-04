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