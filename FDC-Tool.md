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

### Uso del plugin
Il plugin permette di generare:

* Banner di Informativa Breve
* Informativa estesa sull'uso dei cookie
* Privacy Policy

### Banner (informativa breve)
Per attivare il banner è sufficiente inizializzare il plugin sull'elemento **body**

```javascript
$('body').fdCookieLaw();
```