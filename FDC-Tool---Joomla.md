Al momento non esiste una versione nativa del plugin per Joomla.<br> 
&Egrave; possibile però integrare il pacchetto in modo manuale. L'operazione è molto semplice ma richiede alcuni passaggi necessari che devono essere eseguiti alla lettera. Prima di tutto sarà necessario scaricare il tool ed uplodare via ftp la cartella fdc-tool all'interno del vostro sito. 
Ai fini di questa guida utilizzeremo la directory *"media"* come contenitore del tool. 
Avremo quindi il tool in *"http://www.example.org/media/fdc-tool/"*.

Come secondo passo si dovrà poi procedere con l'integrazione del tool nel template.

### Intervento su Template
Aprite con un editor di testo il file **index.php** del template joomla che state utilizzando.
Come prima cosa integreremo il file javascript e il css nel head di joomla:
```php
$doc = JFactory::getDocument();
$doc->addStyleSheet($this->baseurl . '/media/fdc-tool/css/fdCookieLaw.css');
$doc->addScript($this->baseurl . '/media/fdc-tool/js/jquery.fdCookieLaw.js');
```

Sempre nel template inseriremo poi le seguenti righe per inizializzare il plugin su ogni pagina del sito:

```html
<script>
jQuery(document).on('ready',function() {
    jQuery('body').fdCookieLaw({
        config: "/media/fdc-tool/config.json",
        docs: "/media/fdc-tool/docs/docs.complete.json"
    });
}); 
</script>
```

### Joomla Backend
Eseguita la modifica al template, sarà possibile iniziare gli ultimi interventi dal backend di joomla.
La cosa da fare sarà creare un primo articolo che potrete chiamare come volete. Ai fini dell'esempio chiameremo il primo **cookie-policy** e il secondo **privacy-policy**. Ovviamente sarà necessario associare agli articoli una voce di uno dei menu del sito.

Aprite quindi il primo articolo *cookie-policy* (utilizzando magari l'editor CodeMirror per comodità) e inserite nel contenuto il seguente codice:

```html
<div id="cookiePolicy"></div>

<script>
jQuery(document).on('ready',function() {
    jQuery('#cookiePolicy').fdCookieLaw({
        page: 'cookie',
        config: "/media/fdc-tool/config.json",
        docs: "/media/fdc-tool/docs/docs.complete.json"
    });
}); 
</script>

```

La stessa operazione va ripetuta anche per il secondo articolo *privacy-policy* :

```html
<div id="privacyPolicy"></div>

<script>
jQuery(document).on('ready',function() {
    jQuery('#privacyPolicy').fdCookieLaw({
        page: 'privacy',
        config: "/media/fdc-tool/config.json",
        docs: "/media/fdc-tool/docs/docs.complete.json"
    });
}); 
</script>

```

### config.json
Come ultimo step, aprite con un editor il file di configurazione *media/fdc-tool/config.json* ed editatelo secondo le vostre esigenze. 