#FDC CookieLaw Tool
Plugin jQuery per la generazione delle pagine cookie policy e privacy policy, nonché del banner di informativa breve.

## Documentazione
Documentazione sull'uso del plugin

**Questo tool è ancora in versione Alpha quindi le API potrebbero cambiare in qualsiasi momento.**

### Installazione

Il tool richiede l'inclusione del file css, della libreria [jQuery](http://jquery.com) e del plugin **jquery.fdCookieLaw.js**

```html
<link href="fdc-tool/css/fdCookieLaw.css">
<script src="http://code.jquery.com/jquery-1.11.3.min.js"></script>
<script src="fdc-tool/js/jquery.fdCookieLaw.js"></script>
```

***

### Uso del plugin
Il plugin permette di generare:

* Banner di Informativa Breve
* Informativa estesa sull'uso dei cookie
* Privacy Policy

### Cookie: Banner (informativa breve)
Per attivare il banner è sufficiente inizializzare il plugin sull'elemento **body**

```javascript
$('body').fdCookieLaw();
```
I testi e la posizione del banner possono essere gestiti dal file di configurazione. Vedi il paragrafo *"Configurazione"*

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